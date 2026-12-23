---
categories:
- linux
excerpt: Suspend-to-RAM (STR) on ARM64 Linux - overview, suspend entry and resume return call stacks, IRQ masking, and the PSCI/EL3 hand-off.
header:
  teaser: /assets/images/posts/thumbnails/note.jpg
layout: single
tags:
- linux
- kernel
- suspend
- resume
- arm64
- psci
- gic
title: '[Linux] Suspend-to-RAM (STR): Suspend Entry and Resume Return Flow'
toc: true
redirect_from:
- /documents/linux/suspend-to-ram/
- /legacy/suspend-to-ram/
- /documents/linux/suspend-to-ram
- /legacy/suspend-to-ram
---
## Introduction

**Suspend-to-RAM (STR)** is the deep sleep state of Linux power management: execution halts with DRAM preserved in self-refresh, and a wakeup source later resumes the system exactly where it left off. This post walks the whole path on ARM64 - what STR does at a macroscopic level, the suspend entry call stack, the resume return call stack, and how the two sides mirror each other end to end.

### Environment
- **Kernel:** Linux 6.12 (ARM64)
- **Chip:** Telechips tcc807x (GICv3) / tcc805x (GICv2)
- **State:** `PM_SUSPEND_MEM` (deep), triggered by `echo mem > /sys/power/state`

## STR Overview

### 1. What STR Is

A low-power state that halts execution while **preserving DRAM contents via self-refresh**, powers down the CPU and most IPs, then wakes on a wakeup-source signal and **resumes execution exactly where it left off**.

- User trigger: `echo mem > /sys/power/state`
- Kernel state: `PM_SUSPEND_MEM` (deep)
- Actual power-down: handled by **PSCI SMC → EL3 (TF-A)**. The kernel only prepares a "clean, quiesced" state and hands off.
- Resume: since RAM is preserved, execution continues after context restore (not a cold boot).

---

### 2. Layered Architecture (who does what)

```txt
┌─────────────────────────────────────────────────────────────┐
│ Userspace     echo mem > /sys/power/state                     │
├─────────────────────────────────────────────────────────────┤
│ PM core       freeze processes, orchestrate whole sequence    │  kernel/power/
│               (enter_state → suspend_devices_and_enter)         │
├─────────────────────────────────────────────────────────────┤
│ Device PM     invoke driver .suspend/.resume callbacks in     │  drivers/base/power/
│               phases; mask / unmask IRQs                        │  kernel/irq/
├─────────────────────────────────────────────────────────────┤
│ Architecture  disable local IRQs, save/restore CPU context,   │  arch/arm64/kernel/
│               syscore (timers etc.), secondary CPU on/off       │
├─────────────────────────────────────────────────────────────┤
│ Firmware(EL3) PSCI: actual power-down, final wakeup check,    │  (trusted-firmware-a)
│               GIC save → SoC power controller / DRAM self-ref   │
└─────────────────────────────────────────────────────────────┘
```

Key point: **the kernel does not "cut power."** It quiesces and saves everything safely, hands off to EL3 via the PSCI SMC, and the actual power control is done by firmware/SoC.

---

### 3. Suspend — Macroscopic Phases

| # | Phase | What happens | Owner |
| --- | --- | --- | --- |
| 1 | **Freeze processes** | stop user/kernel tasks | `freeze_processes` |
| 2 | **Suspend devices** | driver `.prepare`→`.suspend`→`.suspend_late` | DPM |
| 3 | **Device noirq + IRQ mask** | `.suspend_noirq`, arm wakeup IRQs, mask the rest at GIC | DPM + irq/pm |
| 4 | **Secondary CPUs off** | CPU 1..N hotplug offline (per-CPU teardown) | cpuhp |
| 5 | **Disable local IRQs** | boot CPU `PSTATE.I=1` | `arch_suspend_disable_irqs` |
| 6 | **syscore suspend** | stop timers (arch timer), save timekeeping | `syscore_suspend` |
| 7 | **Final wakeup check (kernel)** | `pm_wakeup_pending()` | PM core |
| 8 | **Hand off to EL3** | PSCI SMC → save context → power down | `suspend_ops->enter` |
| 9 | **Final wakeup check (firmware)** | `read_isr_el1()`, save GIC state, DRAM self-refresh | TF-A (EL3) |

> Phases 3–6 quiesce the system so no interrupt can spuriously wake it, and so active sources (timers, etc.) are stopped.

---

### 4. Resume — Exact Reverse of Suspend

| # | Phase | What happens |
| --- | --- | --- |
| 1 | **CPU warm boot** | `cpu_resume` → MMU on → restore context (`__cpu_suspend_exit`) |
| 2 | **syscore resume** | reprogram timers, restore timekeeping |
| 3 | **Enable local IRQs** | boot CPU `PSTATE.I=0` |
| 4 | **Secondary CPUs online** | CPU 1..N hotplug online |
| 5 | **IRQ unmask + device noirq** | GIC unmask, `.resume_noirq` |
| 6 | **Resume devices** | `.resume_early`→`.resume`→`.complete` |
| 7 | **Thaw processes** | resume tasks |

---

### 5. Five Core Concepts

#### 5.1 The two masking levels are different

- **GIC level** (`ICENABLER`): whether the GIC **forwards** an interrupt to the CPU. Masked = never arrives.
- **CPU level** (`PSTATE.I`): whether the CPU **takes** an arriving signal. Even masked, the GIC still forwards it and it shows in `ISR_EL1`.
- STR uses both: device IRQs are masked at the GIC, and the boot CPU sets PSTATE.I=1 last.

#### 5.2 Wakeup sources are not masked

- They must be able to wake the system, so they stay enabled at the GIC and are flagged `IRQD_WAKEUP_ARMED`.
- Only the remaining IRQs are masked, so noise cannot wake a sleeping system.

#### 5.3 `IRQF_NO_SUSPEND` (especially PPIs) is excluded from GIC masking

- per-CPU IRQs (PPIs: arch timer, IPI) get `IRQF_NO_SUSPEND` automatically at registration → GIC masking is skipped.
- Instead the **device stops itself via its own enable bit** (arch timer: `CNTx_CTL.ENABLE=0`).

#### 5.4 The arch timer is stopped via clockevents, not the GIC

- Boot CPU: `syscore_suspend → timekeeping_suspend → tick_suspend → clockevents_shutdown` → ENABLE=0.
- Secondary CPUs: stopped by `arch_timer_dying_cpu` during hotplug offline.
- Being level-triggered, clearing the source (ENABLE) also drops the GIC pending.

#### 5.5 Actual power-down and wakeup belong to PSCI/EL3/SoC

- The kernel finishes preparation and hands off via the SMC.
- EL3 (TF-A) checks `ISR_EL1` for a last-moment wakeup; if none, it saves GIC state and requests power-down.
- DRAM stays in self-refresh; a wakeup-source signal wakes the SoC power controller again.

---

### 6. What Is Preserved vs Powered Down

| Target | State during STR |
| --- | --- |
| DRAM | **preserved** (self-refresh) → context intact |
| CPU cores | powered down (context backed up to RAM/save area) |
| GIC | config/pending state saved (firmware or retention), restored on resume |
| arch timer | stopped (ENABLE=0), reprogrammed on resume |
| generic device IRQs | masked at GIC |
| wakeup sources | kept enabled (the wakeup path) |
| user/kernel tasks | frozen (thawed on resume) |

---

## Kernel Suspend (STR) Entry Flow & Call Stack

### 1. Full Suspend Entry Call Stack

```txt
[user] echo mem > /sys/power/state
│
└─ state_store()                                        kernel/power/main.c
   └─ pm_suspend(PM_SUSPEND_MEM)                         kernel/power/suspend.c
      └─ enter_state()
         ├─ suspend_prepare()
         │  └─ suspend_freeze_processes()
         │     └─ freeze_processes()                     kernel/power/process.c
         │
         └─ suspend_devices_and_enter(state)
            ├─ platform_suspend_begin()
            ├─ dpm_suspend_start(PMSG_SUSPEND)           drivers/base/power/main.c
            │  ├─ dpm_prepare()                          → .prepare callback
            │  └─ dpm_suspend()                          → .suspend callback
            │
            └─ suspend_enter(state, &wakeup)             ★ core sequence (§1.1)
```

#### 1.1 Inside `suspend_enter()` (`kernel/power/suspend.c`)

```txt
suspend_enter(state, wakeup)
│
├─ platform_suspend_prepare()
│
├─ dpm_suspend_late(PMSG_SUSPEND)                        → .suspend_late callback
│
├─ platform_suspend_prepare_late()
│
├─ dpm_suspend_noirq(PMSG_SUSPEND)                       → §3 (IRQ masking)
│  └─ (device_wakeup_arm_wake_irqs / suspend_device_irqs / .suspend_noirq)
│
├─ platform_suspend_prepare_noirq()
│
├─ pm_sleep_disable_secondary_cpus()                     → §5 (secondary CPU off)
│
├─ arch_suspend_disable_irqs()
│  └─ local_irq_disable()                                PSTATE.I = 1  (__weak default)
│     BUG_ON(!irqs_disabled())
│
├─ system_state = SYSTEM_SUSPEND
│
├─ syscore_suspend()                                     → §4.2 (stop arch timer)
│  └─ (list_for_each_entry_reverse: ops->suspend())      drivers/base/syscore.c
│
├─ *wakeup = pm_wakeup_pending()                         kernel-level wakeup check
│
└─ suspend_ops->enter(state)                             → §2 (PSCI SMC → EL3)
   (below is the reverse resume path)
   syscore_resume()
   arch_suspend_enable_irqs()                            PSTATE.I = 0
   pm_sleep_enable_secondary_cpus()
```

#### 1.2 Ordering summary

```txt
dpm_suspend_late → dpm_suspend_noirq → (secondary CPU off) →
PSTATE.I=1 → syscore_suspend → pm_wakeup_pending → suspend_ops->enter (SMC)
```

---

### 1.5 Sleep State Types and the s2idle vs deep Fork

#### 1.5.1 /sys/power/state strings and states

| string | state (`include/linux/suspend.h`) | nature |
| --- | --- | --- |
| `freeze` | `PM_SUSPEND_TO_IDLE` | **s2idle** — software only, no platform/firmware power-down |
| `standby` | `PM_SUSPEND_STANDBY` | shallow platform suspend (if supported) |
| `mem` | `PM_SUSPEND_MEM` | **STR** — main subject of this doc |
| `disk` | (hibernation) | suspend-to-disk, separate code `kernel/power/hibernate.c` |

`mem` forks again based on `/sys/power/mem_sleep` (`mem_sleep_labels[]` in `suspend.c`):

```txt
[PM_SUSPEND_TO_IDLE] = "s2idle"    ← mem may behave as s2idle
[PM_SUSPEND_STANDBY] = "shallow"
[PM_SUSPEND_MEM]     = "deep"      ← true STR (PSCI/EL3 power-down)
```

#### 1.5.2 Fork point — inside `suspend_enter()` (`kernel/power/suspend.c`)

`freeze / standby / mem` all run the **same `suspend_devices_and_enter` → `suspend_enter`**, then fork at one spot:

```txt
suspend_enter()
├─ dpm_suspend_late / dpm_suspend_noirq / secondary CPU off  (common)
│
├─ if (state == PM_SUSPEND_TO_IDLE) {               ─────┐
│     s2idle_loop();                                     │ ① s2idle path
│     goto Platform_wake;                                │
│  }                                                ─────┘
│
├─ arch_suspend_disable_irqs()   (PSTATE.I=1)       ─────┐
├─ syscore_suspend()                                     │ ② standby / deep path
└─ suspend_ops->enter(state)                             │   (§2: PSCI → EL3)
                                                    ─────┘
```

#### 1.5.3 Comparison of the two paths

|  | ① s2idle (`freeze`, mem_sleep=s2idle) | ② deep (`mem`=deep) / standby |
| --- | --- | --- |
| entry | `s2idle_loop()` | `suspend_ops->enter()` |
| `arch_suspend_disable_irqs` / `syscore_suspend` | **not taken** | taken |
| PSCI SMC → EL3 (TF-A) | **none** | **yes** (§2) |
| CPU state | idle (WFI) via cpuidle, **wakes on any IRQ** | powered down, wakes only on wakeup source |
| arch timer disarm / `read_isr_el1` etc. | **N/A** | applies (§3, §4 below) |

> **This section (§2–§6) targets path ② deep (`mem`).** s2idle branches off to `s2idle_loop()` in `suspend_enter` and does not run the PSCI/EL3 or arch-timer-disarm logic. Hibernation (`disk`) is an entirely separate code path (`kernel/power/hibernate.c`).

---

### 2. `suspend_ops->enter` → EL3 (TF-A) Call Stack

```txt
suspend_ops->enter(state)                                (PSCI backend)
│
└─ psci_system_suspend_enter()                           drivers/firmware/psci/psci.c
   └─ cpu_suspend(0, psci_system_suspend)                arch/arm64/kernel/suspend.c
      ├─ __cpu_suspend_enter(&state)                     save CPU context (sleep.S)
      └─ fn(arg) = psci_system_suspend()
         └─ __invoke_psci_fn_smc(...)                    → SMC (EL1 → EL3)
                                                          │
════════════════════════ EL3 / TF-A ═══════════════════ ▼
   psci_cpu_suspend_start()                              lib/psci/psci_suspend.c
   ├─ psci_acquire_pwr_domain_locks()
   ├─ read_isr_el1() != 0 → suspend_exit                 final wakeup check
   ├─ psci_plat_pm_ops->pwr_domain_suspend(state)        platform hook
   └─ psci_plat_pm_ops->pwr_domain_pwr_down(state)       actual power-down (WFI)
```

- On resume, the CPU wakes and returns to the `__cpu_suspend_enter` return point (`cpu_resume`, sleep.S), then runs `syscore_resume()` and the following code in §1.1 (retention style). Full-power-down style resumes via a BL31 cold re-entry.

---

### 3. Device IRQ Masking Call Stack (noirq phase)

```txt
suspend_enter() : dpm_suspend_noirq(PMSG_SUSPEND)        drivers/base/power/main.c
│
├─ device_wakeup_arm_wake_irqs()                         arm wakeup IRQs (keep enabled)
│
├─ suspend_device_irqs()                                 kernel/irq/pm.c
│  └─ for_each_irq_desc(irq, desc):
│     └─ suspend_device_irq(desc)                        kernel/irq/pm.c
│        │
│        ├─ if (!desc->action || chained ||
│        │      desc->no_suspend_depth)  return false;   ← skip if NO_SUSPEND
│        │
│        ├─ if (irqd_is_wakeup_set(irqd)):               ← wakeup source:
│        │     irqd_set(IRQD_WAKEUP_ARMED); return true;   not masked
│        │
│        ├─ desc->istate |= IRQS_SUSPENDED;
│        ├─ __disable_irq(desc);                          kernel/irq/manage.c
│        │  └─ if (!desc->depth++) irq_disable(desc)      (acts only on first disable)
│        │     └─ irq_disable(desc)                       kernel/irq/chip.c
│        │        └─ __irq_disable(desc, mask)
│        │           ├─ if (chip->irq_disable) ...        (GIC has none)
│        │           └─ else if (mask) mask_irq(desc)     (lazy: HW mask only if mask==true)
│        │
│        └─ if (chipflags & IRQCHIP_MASK_ON_SUSPEND):    ← GIC has this flag
│              mask_irq(desc)                            kernel/irq/chip.c
│              └─ chip->irq_mask(&desc->irq_data)
│                 = gic_mask_irq                         → §3.1
│
└─ dpm_noirq_suspend_devices(state)                      → .suspend_noirq callback
```

#### 3.1 GIC HW masking call stack

**GICv3** (`drivers/irqchip/irq-gic-v3.c`):

```txt
mask_irq() → chip->irq_mask = gic_mask_irq(d)
             └─ gic_poke_irq(d, GICD_ICENABLER)
                ├─ convert_offset_index(d, ...)          hwirq → index
                ├─ base = gic_irq_in_rdist(d)
                │         ? gic_data_rdist_sgi_base()     (SGI/PPI → redistributor)
                │         : gic_data.dist_base            (SPI     → distributor)
                └─ writel_relaxed(mask, base + offset + (index/32)*4)   ICENABLER write-1-to-clear
             └─ gic_dist/redist_wait_for_rwp()           RWP sync
```

**GICv2** (`drivers/irqchip/irq-gic.c`):

```txt
mask_irq() → chip->irq_mask = gic_mask_irq(d)
             └─ gic_poke_irq(d, GIC_DIST_ENABLE_CLEAR)
                └─ writel_relaxed(mask,
                     gic_dist_base(d) + offset + (hwirq/32)*4)   always distributor
             (no RWP, no redistributor)
```

#### 3.2 chip callback registration

```c
// GICv3  drivers/irqchip/irq-gic-v3.c
static struct irq_chip gic_chip = {
    .irq_mask   = gic_mask_irq,
    .irq_unmask = gic_unmask_irq,
    .flags      = IRQCHIP_SET_TYPE_MASKED |
                  IRQCHIP_SKIP_SET_WAKE |
                  IRQCHIP_MASK_ON_SUSPEND,
};
```

- `.irq_disable` is **absent** → the core falls back to `.irq_mask`.
- `IRQCHIP_MASK_ON_SUSPEND` → on suspend it is **forced HW masking**, not lazy.

---

### 4. PPI Masking / Stop Call Stack

#### 4.1 PPIs are excluded from GIC masking (`IRQF_NO_SUSPEND`)

```txt
request_percpu_irq(...)                                  (driver registers a PPI)
└─ __request_percpu_irq()                                kernel/irq/manage.c
   └─ action->flags = flags | IRQF_PERCPU | IRQF_NO_SUSPEND    forced
      └─ __setup_irq() → irq_pm_install_action()         kernel/irq/pm.c
         └─ if (IRQF_NO_SUSPEND) desc->no_suspend_depth++
                                                          ↑
   suspend_device_irq() checks no_suspend_depth!=0 → skip (§3)
```

- Timers are also NO_SUSPEND via `IRQF_TIMER = __IRQF_TIMER | IRQF_NO_SUSPEND | IRQF_NO_THREAD` (`include/linux/interrupt.h`).

→ Conclusion: **PPIs are not masked at the GIC ICENABLER.** Instead the device stops the signal via its own enable bit (below).

#### 4.2 arch timer stop (boot CPU) — syscore path

```txt
suspend_enter() : syscore_suspend()                      kernel/power/suspend.c
└─ ops->suspend() = timekeeping_suspend()                kernel/time/timekeeping.c
   (registered as timekeeping_syscore_ops.suspend)
   └─ tick_suspend()                                     kernel/time/tick-common.c
      ├─ tick_suspend_local()
      │  └─ clockevents_shutdown(td->evtdev)
      │     └─ clockevents_switch_state(dev, CLOCK_EVT_STATE_SHUTDOWN)   kernel/time/clockevents.c
      │        └─ __clockevents_switch_state()
      │           └─ dev->set_state_shutdown(dev)
      │              = arch_timer_shutdown_phys/virt()   drivers/clocksource/arm_arch_timer.c
      │                └─ arch_timer_shutdown()
      │                   └─ ctrl &= ~ARCH_TIMER_CTRL_ENABLE;   CNTx_CTL.ENABLE=0
      │                      arch_timer_reg_write(..., ctrl)
      │
      └─ tick_suspend_broadcast()                        stop broadcast device
```

#### 4.3 arch timer stop (secondary CPU) — CPU hotplug path

```txt
suspend_enter() : pm_sleep_disable_secondary_cpus()      kernel/power/suspend.c
└─ suspend_disable_secondary_cpus()  → freeze_secondary_cpus()   kernel/cpu.c
   └─ for (cpu in 1..N): _cpu_down(cpu, ..., CPUHP_OFFLINE)
      └─ cpuhp_down_callbacks()                          kernel/cpu.c
         └─ (state reaches CPUHP_TEARDOWN_CPU)
            takedown_cpu()                               kernel/cpu.c
            └─ stop_machine_cpuslocked(take_cpu_down, ...)
               └─ take_cpu_down()                        kernel/cpu.c  (on the dying CPU)
                  ├─ __cpu_disable()
                  └─ cpuhp_invoke_callback_range_nofail(false=teardown, ...)
                     └─ CPUHP_AP_ARM_ARCH_TIMER_STARTING.teardown
                        = arch_timer_dying_cpu()         drivers/clocksource/arm_arch_timer.c
                          └─ arch_timer_stop()
                             ├─ disable_percpu_irq(arch_timer_ppi[...])   disable PPI at GIC
                             └─ clk->set_state_shutdown(clk)              ENABLE=0
```

(registered via `cpuhp_setup_state(CPUHP_AP_ARM_ARCH_TIMER_STARTING, arch_timer_starting_cpu, arch_timer_dying_cpu)`)

#### 4.4 Which PPI the arch timer uses

```txt
arch_timer_select_ppi()                                  drivers/clocksource/arm_arch_timer.c
├─ is_kernel_in_hyp_mode()          → ARCH_TIMER_HYP_PPI            (INTID 26)
├─ !is_hyp_mode_available() && virt → ARCH_TIMER_VIRT_PPI          (INTID 27)
└─ CONFIG_ARM64                     → ARCH_TIMER_PHYS_NONSECURE_PPI (INTID 30)
```

- Default symbol `arch_timer_uses_ppi = ARCH_TIMER_VIRT_PPI`, updated by the logic above.
- If booted at EL2 (hyp available), it selects the **non-secure physical timer (INTID 30)** rather than virtual, even without running KVM guests.
- PPI enable: `arch_timer_starting_cpu()` → `enable_percpu_irq(arch_timer_ppi[arch_timer_uses_ppi])`.

---

### 5. Secondary CPU offline Call Stack (summary)

```txt
pm_sleep_disable_secondary_cpus()                        kernel/power/power.h (static inline)
├─ cpuidle_pause()
└─ suspend_disable_secondary_cpus()  = freeze_secondary_cpus(0)   kernel/cpu.c
   └─ _cpu_down() → cpuhp_down_callbacks() → takedown_cpu()       (same chain as §4.3)
      └─ take_cpu_down() → run teardown callbacks (arch timer, GIC, etc. per-CPU cleanup)
```

---

### 6. DT Interrupt Specifier (reference)

```txt
// tcc805x CPU device tree (GICv2)
timer {
    compatible = "arm,armv8-timer";
    interrupts = <GIC_PPI 13 (GIC_CPU_MASK_SIMPLE(4) | IRQ_TYPE_LEVEL_LOW)>,  // sec-phys
                 <GIC_PPI 14 (GIC_CPU_MASK_SIMPLE(4) | IRQ_TYPE_LEVEL_LOW)>,  // phys(NS)→INTID30
                 <GIC_PPI 11 (GIC_CPU_MASK_SIMPLE(4) | IRQ_TYPE_LEVEL_LOW)>,  // virt   →INTID27
                 <GIC_PPI 10 (GIC_CPU_MASK_SIMPLE(4) | IRQ_TYPE_LEVEL_LOW)>;  // hyp
};
```

- cell3 = `[15:8] PPI CPU target mask` | `[3:0] trigger type`
  - `GIC_CPU_MASK_SIMPLE(4)` = `((1<<4)-1)<<8` = `0xf00` (CPUs 0..3)
  - `IRQ_TYPE_LEVEL_LOW` = `0x8` → level-triggered
- PPI = per-CPU banked → each INTID's enable/disarm is independent per CPU.

---

## Kernel Resume (STR) Return Flow & Call Stack

Only the **deep (`mem`) path** resume. s2idle (`freeze`) wakes inside `s2idle_loop()` on any interrupt and simply returns (a separate path), and hibernation (`disk`) is separate code (`kernel/power/hibernate.c`).

Resume is the **exact reverse** of suspend:

```txt
CPU return → syscore_resume → enable local IRQs → secondary CPU online →
device IRQ unmask → DPM resume (noirq→early→resume→complete) → thaw_processes
```

---

### 1. Full Resume Call Stack

#### 1.1 CPU return (warm boot) — assembly entry

```txt
(CPU brought up by wakeup signal)
│
└─ cpu_resume                                        arch/arm64/kernel/sleep.S
   ├─ init_kernel_el                                 re-establish boot EL
   ├─ __cpu_setup                                    CPU initial setup
   ├─ __enable_mmu                                   MMU on (to reach sleep_save_stash by VA)
   └─ br _cpu_resume
      └─ __cpu_suspend_exit()                        arch/arm64/kernel/suspend.c
         (restore MMU/context/breakpoints/FPSIMD/mte etc.)
      → return to where __cpu_suspend_enter "returns 0" in cpu_suspend()
   → suspend_ops->enter() returns → continue suspend_enter() resume section (1.2)
```

- Retention style: warm-boot return via `cpu_resume`.
- Full-power-down style: after SoC power is restored, resume via a **BL31 cold re-entry** → the kernel re-entry point is still the `suspend_ops->enter` return in `suspend_enter`.

#### 1.2 `suspend_enter()` resume section (`kernel/power/suspend.c`, reverse of suspend)

```txt
suspend_enter()  [after suspend_ops->enter() returns]
│
├─ syscore_resume()                                  → §4 (arch timer restore)
│  └─ (list_for_each_entry: ops->resume())           drivers/base/syscore.c
│
├─ arch_suspend_enable_irqs()                        PSTATE.I = 0  (__weak default)
│  └─ local_irq_enable()
│     BUG_ON(irqs_disabled())
│
├─(Enable_cpus:) pm_sleep_enable_secondary_cpus()    → §5 (secondary CPU online)
│
├─(Platform_wake:) platform_resume_noirq(state)
├─  dpm_resume_noirq(PMSG_RESUME)                    → §3 (IRQ unmask)
├─  platform_resume_early(state)
│
├─(Devices_early_resume:) dpm_resume_early(PMSG_RESUME)
├─  platform_resume_finish(state)
└─ return

parent suspend_devices_and_enter()
├─ dpm_resume_end(PMSG_RESUME)                       → §6 (dpm_resume + dpm_complete)
└─ platform_resume_end(state)

top-level enter_state() → suspend_finish()
  └─ suspend_thaw_processes()
     └─ thaw_processes()                             kernel/power/process.c
```

> The `Enable_cpus:` / `Platform_wake:` / `Devices_early_resume:` labels are also the jump-in points used by the suspend side on error/abort. A normal return runs sequentially from `syscore_resume`.

#### 1.3 Ordering summary

```txt
cpu_resume(warm boot) → syscore_resume → PSTATE.I=0 →
pm_sleep_enable_secondary_cpus → dpm_resume_noirq(IRQ unmask) →
dpm_resume_early → dpm_resume_end(resume+complete) → thaw_processes
```

---

### 2. CPU return detail Call Stack

```txt
cpu_suspend(0, psci_system_suspend)                  arch/arm64/kernel/suspend.c
├─ __cpu_suspend_enter(&state)                       (on first entry, save context)
│  └─ fn(arg) = psci_system_suspend → SMC            (power down, sleeps here)
│
│  ─────────── wakeup ───────────
│
└─ (warm boot) cpu_resume                            arch/arm64/kernel/sleep.S
   └─ _cpu_resume
      └─ __cpu_suspend_exit()                        arch/arm64/kernel/suspend.c
      → returns as if __cpu_suspend_enter returned 0
         (0 return = normal resume)
```

- `SYM_CODE_START(cpu_resume)` (sleep.S): `init_kernel_el` → `__cpu_setup` → `__enable_mmu` → `_cpu_resume`.
- `__cpu_suspend_exit()` (suspend.c): restore CPU/system registers, debug, FPSIMD, MTE, etc.

---

### 3. Device IRQ unmask Call Stack (noirq phase)

```txt
suspend_enter() : dpm_resume_noirq(PMSG_RESUME)      drivers/base/power/main.c
│
├─ resume_device_irqs()
│  └─ resume_irqs(false)                             kernel/irq/pm.c
│     └─ for_each_irq_desc(irq, desc):
│        └─ resume_irq(desc)                          kernel/irq/pm.c
│           ├─ irqd_clear(irqd, IRQD_WAKEUP_ARMED)
│           ├─ if (irqd_is_enabled_on_suspend) __disable_irq(desc)  (revert wakeup enabled on suspend)
│           ├─ desc->istate &= ~IRQS_SUSPENDED
│           └─ __enable_irq(desc)                     kernel/irq/manage.c
│              └─ (depth==1) irq_startup(desc, IRQ_RESEND, IRQ_START_FORCE)   kernel/irq/chip.c
│                 └─ (if already started up) irq_enable(desc)
│                    ├─ irq_state_clr_disabled(desc)
│                    ├─ if (chip->irq_enable) ...     (GIC has none)
│                    └─ else unmask_irq(desc)
│                       └─ chip->irq_unmask(&desc->irq_data)
│                          = gic_unmask_irq           → §3.1
│
└─ device_wakeup_disarm_wake_irqs()
```

#### 3.1 GIC HW unmask call stack

**GICv3** (`drivers/irqchip/irq-gic-v3.c`):

```txt
unmask_irq() → chip->irq_unmask = gic_unmask_irq(d)
             └─ gic_poke_irq(d, GICD_ISENABLER)
                └─ writel_relaxed(mask, base + offset + (index/32)*4)  ISENABLER write-1-to-set
                   base = gic_irq_in_rdist(d) ? redist SGI base : dist_base
```

**GICv2** (`drivers/irqchip/irq-gic.c`):

```txt
unmask_irq() → chip->irq_unmask = gic_unmask_irq(d)
             └─ gic_poke_irq(d, GIC_DIST_ENABLE_SET)
                └─ writel_relaxed(mask, gic_dist_base(d) + offset + (hwirq/32)*4)   always distributor
```

- Symmetric: suspend uses `ICENABLER` (clear), resume uses `ISENABLER` (set).
- `.irq_enable` absent → `.irq_unmask` fallback (mirrors the `.irq_mask` fallback on suspend).

---

### 4. arch timer restore Call Stack

#### 4.1 Boot CPU — syscore path

```txt
suspend_enter() : syscore_resume()                   kernel/power/suspend.c
└─ ops->resume() = timekeeping_resume()              kernel/time/timekeeping.c
   (registered as timekeeping_syscore_ops.resume)
   ├─ clockevents_resume()
   ├─ clocksource_resume()
   ├─ timekeeping_suspended = 0
   ├─ touch_softlockup_watchdog()
   └─ tick_resume()                                  kernel/time/tick-common.c
      └─ tick_resume_local()
         ├─ clockevents_tick_resume(td->evtdev)
         └─ tick_setup_periodic() / tick_resume_oneshot()   reprogram timer (→ ENABLE=1)
```

#### 4.2 Via CPU_PM (restore CNTKCTL)

```txt
(on cpu_pm_exit) arch_timer_cpu_pm_notify(CPU_PM_EXIT)   drivers/clocksource/arm_arch_timer.c
└─ arch_timer_set_cntkctl(saved_cntkctl)              restore CNTKCTL
   (+ re-set evtstrm_available)
```

#### 4.3 Secondary CPU — CPU hotplug path (linked to §5)

```txt
CPUHP_AP_ARM_ARCH_TIMER_STARTING.startup(bringup=true)
= arch_timer_starting_cpu()                          drivers/clocksource/arm_arch_timer.c
  ├─ __arch_timer_setup(ARCH_TIMER_TYPE_CP15, clk)
  ├─ enable_percpu_irq(arch_timer_ppi[arch_timer_uses_ppi], flags)  enable PPI at GIC
  └─ (arch_counter_set_user_access)
```

(registered via `cpuhp_setup_state(CPUHP_AP_ARM_ARCH_TIMER_STARTING, arch_timer_starting_cpu, arch_timer_dying_cpu)`. Suspend uses `.teardown`=`arch_timer_dying_cpu`, resume uses `.startup`=`arch_timer_starting_cpu`.)

---

### 5. Secondary CPU online Call Stack

```txt
suspend_enter() : pm_sleep_enable_secondary_cpus()   kernel/power/power.h (static inline)
├─ suspend_enable_secondary_cpus() = thaw_secondary_cpus()   include/linux/cpu.h
│  └─ thaw_secondary_cpus()                          kernel/cpu.c
│     └─ for_each_cpu(cpu, frozen_cpus):
│        _cpu_up(cpu, 1, CPUHP_ONLINE)
│        └─ ... → bringup_cpu()                      kernel/cpu.c
│           └─ __cpu_up(cpu, idle)                   (bring up secondary CPU)
│              └─ cpuhp startup callbacks (bringup=true):
│                 ├─ CPUHP_AP_ARM_ARCH_TIMER_STARTING.startup
│                 │   = arch_timer_starting_cpu()     (§4.3)
│                 └─ (GIC per-CPU redist/cpuif etc. STARTING-level init for that CPU)
└─ cpuidle_resume()
```

- Suspend's `pm_sleep_disable_secondary_cpus` (hotplug down, teardown direction) ↔ resume's `pm_sleep_enable_secondary_cpus` (hotplug up, startup direction).

---

### 6. DPM resume phases Call Stack

```txt
inside suspend_enter():
  dpm_resume_noirq(PMSG_RESUME)          drivers/base/power/main.c   → .resume_noirq (+ IRQ unmask, §3)
  dpm_resume_early(PMSG_RESUME)          drivers/base/power/main.c   → .resume_early

inside suspend_devices_and_enter():
  dpm_resume_end(PMSG_RESUME)            drivers/base/power/main.c
  ├─ dpm_resume(state)                   drivers/base/power/main.c   → .resume
  └─ dpm_complete(state)                 drivers/base/power/main.c   → .complete
```

Phase order (reverse of suspend):

```txt
suspend:  .prepare → .suspend → .suspend_late → .suspend_noirq
resume :  .resume_noirq → .resume_early → .resume → .complete
```

---

## Kernel Suspend To Resume

### V-Shape Diagram

STR **descends the abstraction layers (suspend) and climbs back up (resume)**, giving the same shape as a V-model. The left downstroke is entry, the bottom vertex is power-down/wakeup (PSCI·EL3·SoC), and the right upstroke is resume. **Each level maps 1:1 across the two sides.**

```txt
 Layer           [ downstroke = SUSPEND ]                    [ upstroke = RESUME ]

 Userspace       freeze_processes ───────────────────────────── thaw_processes
                      │                                                ▲
 Device PM       dpm_suspend (.suspend*) ─────────────────── dpm_resume (.resume*)
                      │                                                ▲
 IRQ             GIC mask (ICENABLER, wakeup kept) ────── GIC unmask (ISENABLER)
                      │                                                ▲
 Secondary CPU   hotplug down (arch_timer_dying_cpu) ──── hotplug up (arch_timer_starting_cpu)
                      │                                                ▲
 Architecture    PSTATE.I=1 / syscore off ──────── PSTATE.I=0 / syscore on
                 (arch timer ENABLE=0)                    (arch timer reprogram)
                      │                                                ▲
 CPU             __cpu_suspend_enter ──────────────────────── cpu_resume / __cpu_suspend_exit
                      │  pm_wakeup_pending (kernel check)               ▲  (warm boot)
                       \                                              /
 Firmware (EL3)        PSCI SMC ──▶  [ power down ]  ──wakeup──▶  return
                                     read_isr_el1 final check
                                     save GIC state
                                     keep DRAM in self-refresh
                                     wait for wakeup source
                                   ══════ bottom vertex of the V ══════
```

#### Left/right correspondence (the V-model level pairs)

| Level | downstroke (suspend) | upstroke (resume) |
| --- | --- | --- |
| Process | `freeze_processes` | `thaw_processes` |
| Device | `.suspend`/`.suspend_late`/`.suspend_noirq` | `.resume_noirq`/`.resume_early`/`.resume`/`.complete` |
| IRQ | `gic_mask_irq` (ICENABLER, write-1-clear) | `gic_unmask_irq` (ISENABLER, write-1-set) |
| Secondary CPU | `arch_timer_dying_cpu` (teardown) | `arch_timer_starting_cpu` (startup) |
| Architecture | `PSTATE.I=1`, `syscore_suspend` (arch timer OFF) | `PSTATE.I=0`, `syscore_resume` (reprogram) |
| CPU | `__cpu_suspend_enter` | `cpu_resume` → `__cpu_suspend_exit` |
| Firmware (vertex) | PSCI SMC → power down | wakeup → return |

### SUSPEND ↔ RESUME Symmetry

| Layer | suspend | resume |
| --- | --- | --- |
| CPU | `cpu_suspend` / `__cpu_suspend_enter` (SMC) | `cpu_resume` → `_cpu_resume` → `__cpu_suspend_exit` |
| Local IRQ | `arch_suspend_disable_irqs` (PSTATE.I=1) | `arch_suspend_enable_irqs` (PSTATE.I=0) |
| syscore | `syscore_suspend` → `timekeeping_suspend` → `tick_suspend` (arch timer OFF) | `syscore_resume` → `timekeeping_resume` → `tick_resume` (reprogram) |
| Secondary CPU | `pm_sleep_disable_secondary_cpus` (hotplug down, `arch_timer_dying_cpu`) | `pm_sleep_enable_secondary_cpus` (hotplug up, `arch_timer_starting_cpu`) |
| Device IRQ | `suspend_device_irqs` → `gic_mask_irq` (ICENABLER, write-1-clear) | `resume_device_irqs` → `gic_unmask_irq` (ISENABLER, write-1-set) |
| DPM | `.prepare`→`.suspend`→`.suspend_late`→`.suspend_noirq` | `.resume_noirq`→`.resume_early`→`.resume`→`.complete` |
| Process | `freeze_processes` | `thaw_processes` |
| wakeup IRQ | `device_wakeup_arm_wake_irqs` | `device_wakeup_disarm_wake_irqs` |

---

## Appendix. Key symbol → file index

| File | symbol |
| --- | --- |
| `kernel/power/main.c` | `state_store` → `pm_suspend` |
| `kernel/power/suspend.c` | `enter_state` / `suspend_enter` (late/noirq/2ndcpu/disable_irqs/syscore/enter) |
| `drivers/base/power/main.c` | `dpm_suspend_noirq` (wake_irqs / suspend_device_irqs / noirq_devices) |
| `kernel/irq/pm.c` | `suspend_device_irqs` / `suspend_device_irq` / `irq_pm_install_action` |
| `kernel/irq/chip.c` | `irq_disable` / `__irq_disable` / `mask_irq` |
| `drivers/irqchip/irq-gic-v3.c` | `gic_chip` / `gic_mask_irq` / `gic_poke_irq` |
| `drivers/irqchip/irq-gic.c` | `gic_mask_irq` / `gic_poke_irq` (GICv2) |
| `kernel/irq/manage.c` | `__disable_irq` / `__request_percpu_irq` (forces NO_SUSPEND) |
| `include/linux/interrupt.h` | `IRQF_TIMER` / `IRQF_NO_SUSPEND` |
| `drivers/clocksource/arm_arch_timer.c` | `arch_timer_shutdown` / `arch_timer_select_ppi` / `arch_timer_starting_cpu` / `arch_timer_dying_cpu` |
| `kernel/time/timekeeping.c` | `timekeeping_suspend` / syscore registration |
| `kernel/time/tick-common.c` | `tick_suspend` / `tick_suspend_local` |
| `kernel/time/clockevents.c` | `clockevents_shutdown` / `__clockevents_switch_state` |
| `kernel/cpu.c` | `freeze_secondary_cpus` / `takedown_cpu` / `take_cpu_down` |
| `arch/arm64/kernel/suspend.c` | `cpu_suspend` (`__cpu_suspend_enter` / `fn`) |
| `arch/arm64/kernel/sleep.S` | `cpu_resume` (→ `_cpu_resume`) |
| `arch/arm64/kernel/suspend.c` | `__cpu_suspend_exit` / cpu_suspend return |
| `kernel/power/suspend.c` | `suspend_enter` resume section (syscore_resume / enable_irqs / 2ndcpu / dpm_resume_\*) |
| `kernel/power/suspend.c` | `suspend_devices_and_enter` (dpm_resume_end / platform_resume_end) / `suspend_finish` |
| `drivers/base/power/main.c` | `dpm_resume_noirq` (resume_device_irqs / disarm) |
| `drivers/base/power/main.c` | `dpm_resume_early` / `dpm_resume` / `dpm_complete` / `dpm_resume_end` |
| `kernel/irq/pm.c` | `resume_device_irqs` / `resume_irqs` / `resume_irq` |
| `kernel/irq/chip.c` | `irq_startup` / `irq_enable` / `unmask_irq` |
| `kernel/irq/manage.c` | `__enable_irq` |
| `drivers/irqchip/irq-gic-v3.c` | `gic_unmask_irq` (ISENABLER) |
| `drivers/irqchip/irq-gic.c` | `gic_unmask_irq` (GIC_DIST_ENABLE_SET, GICv2) |
| `kernel/time/timekeeping.c` | `timekeeping_resume` / syscore registration |
| `kernel/time/tick-common.c` | `tick_resume` / `tick_resume_local` |
| `drivers/clocksource/arm_arch_timer.c` | `arch_timer_cpu_pm_notify` (CPU_PM_EXIT) / `arch_timer_starting_cpu` |
| `kernel/cpu.c` | `thaw_secondary_cpus` / `bringup_cpu` / `_cpu_up` |
| `include/linux/cpu.h` | `suspend_enable_secondary_cpus` |
