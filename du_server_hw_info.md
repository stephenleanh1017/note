# System summary — hardware, CPU, process, interrupt

Ubuntu 22.04.5 LTS, kernel `5.15.0-1104-realtime` (PREEMPT_RT).
Host: 2× Intel Xeon Gold 6530, 64 CPU, hyper-threading off.

NUMA:

| Node | CPUs |
|---|---|
| 0 (DU / FHI socket) | 0–15, 32–47 |
| 1 (OS + UPF) | 16–31, 48–63 |

CPU roles currently in effect:

| Role | CPUs | NUMA |
|---|---|---|
| OS housekeeping and default IRQ | 0–1, 16–23, 48–63 | 0–1 on socket 0; the rest on socket 1 |
| Isolated (normal scheduler does not place tasks here) | 2–15, 24–47 | most of socket 0, plus 24–31 |
| Timing realtime | 2 and 3 | socket 0 |
| gNB `ocudu-gnb-ofh` | 4–15, 32–45 | socket 0 |
| Open5GS UPF | 24–31 | socket 1, inside the isolated set |

## Hardware

Measured on this host. DIMM part numbers are not listed: `dmidecode` returned no memory records for this user.

### Platform

| Item | Value |
|---|---|
| Vendor / product | HPE ProLiant DL360 Gen11 |
| BIOS | HPE 2.82, 2026-03-05 |
| Board | ProLiant DL360 Gen11 |
| Chassis type | 23 (rack mount) |

### CPU

| Item | Value |
|---|---|
| Model | Intel Xeon Gold 6530, family 6, model 207, stepping 2 |
| Sockets / cores | 2 sockets × 32 cores, 1 thread per core (HT off), 64 CPUs online |
| NUMA | node 0: CPUs 0–15, 32–47, 31940 MB. node 1: CPUs 16–31, 48–63, 32193 MB. Distance 10 / 20. |
| Cache | L1d 3 MiB (64 × 48 KiB), L1i 2 MiB (64 × 32 KiB), L2 128 MiB (2 MiB/core), L3 320 MiB (160 MiB/socket) |
| Frequency reported by `/proc/cpuinfo` | 2100 MHz on every CPU. `cpufreq` sysfs is not present, so there is no governor to read. |
| Virtualization | VT-x |
| Address sizes | 46-bit physical, 57-bit virtual (LA57) |
| Idle | `intel_idle.max_cstate=0`, `processor.max_cstate=1` |

### Memory

| Item | Value |
|---|---|
| Online | 64 GB (`lsmem`: 2 GB + 62 GB). `MemTotal` 65673788 kB (~62.6 GiB after firmware reservation). |
| Per NUMA node | ~31.2 GiB node 0, ~31.4 GiB node 1 |
| Swap | 8 GiB, almost unused |
| Huge pages | 10240 × 2 MiB = 20 GiB, all on NUMA node 0. 2048 pages free (16 GiB in use). Node 1 has 0. 1 GiB pages: 0. |

### Ethernet — Intel E810-XXV (timing / FHI)

One adapter, four 25 GbE SFP ports, NUMA node 0. Subsystem `8086:000f` (Ethernet 25G 4P E810-XXV-stg). Driver `ice` 2.5.4 from `/lib/modules/5.15.0-1104-realtime/updates`. Firmware `4.20 0x80017846 22.0.9`. Each PF supports 64 VFs.

| Port | PCI | MAC | MTU | Link | SR-IOV | Queues | Coalesce |
|---|---|---|---|---|---|---|---|
| ice0 | `0000:11:00.0` | `50:7c:6f:21:b5:7c` | 1500 | down, no carrier, promisc | 0 VF | combined 4 | rx-usecs 50, tx-usecs 50 |
| ice1 | `0000:11:00.1` | `50:7c:6f:21:b5:7d` | 9000 | down, no carrier, promisc | 1 VF | combined 4 | rx-usecs 50, tx-usecs 50 |
| ice2 | `0000:11:00.2` | `50:7c:6f:21:b5:7e` | 1500 | down, no carrier, promisc | 0 VF | combined 4 | rx-usecs 50, tx-usecs 50 |
| ice3 | `0000:11:00.3` | `50:7c:6f:21:b5:7f` | 1500 | down | 0 VF | combined 4 | rx-usecs 50, tx-usecs 50 |

ice1–ice3 advertise `10000baseSR/Full`, auto-negotiation off, port FIBRE. ice0 reports no module (`Port: None`). All four links are down.

VF `0000:11:09.0` (`8086:1889`, Ethernet Adaptive Virtual Function) is bound to `vfio-pci`. The in-kernel `iavf` module is not driving it.

GNSS and PHC on this card:

| Device | Source |
|---|---|
| `/dev/gnss0` | `0000:11:00.0` |
| `/dev/ptp4` | `ice-0000:11:00.0-clk` |

### Ethernet — Broadcom BCM5719 (host 1 GbE)

Four copper ports, NUMA node 1. PCI `0000:af:00.0`–`0000:af:00.3`, device `14e4:1657`, subsystem `14e4:1590`. Driver `tg3` (in-tree with the realtime kernel). Firmware `5719-v1.64`, NCSI `v1.5.65.0`.

| Port | PCI | MAC | Link | Address |
|---|---|---|---|---|
| ens15f0 | `0000:af:00.0` | `34:d8:68:60:66:cc` | down | — |
| ens15f1 | `0000:af:00.1` | `34:d8:68:60:66:cd` | down | — |
| ens15f2 | `0000:af:00.2` | `34:d8:68:60:66:ce` | up, 1000 Mb/s full, autoneg on | `192.168.1.142/28` |
| ens15f3 | `0000:af:00.3` | `34:d8:68:60:66:cf` | up, 1000 Mb/s full, autoneg on | `192.168.142.119/24` |

MTU 1500 on all four. Coalesce on the up ports: rx-usecs 20, tx-usecs 72. PTP clocks `/dev/ptp0`–`/dev/ptp3` are the `tg3` clocks for these four ports.

### Accelerator — Intel ACC100

| Function | PCI | Device ID | Driver | NUMA |
|---|---|---|---|---|
| PF | `0000:23:00.0` | `8086:0d5c` | `vfio-pci` | 0 |
| VF | `0000:24:00.0` | `8086:0d5d` | `vfio-pci` | 0 |

PF `sriov_numvfs=1`. Kernel command line: `vfio_pci.disable_idle_d3=1` (PF stays in D0) and `vfio_pci.enable_sriov=1`.

### Storage

Controller: HPE MR408i-o Gen11, Broadcom MegaRAID 12GSAS/PCIe Secure SAS39xx, PCI `0000:35:00.0` (`1000:10e2`, subsystem `1590:03c8`). Driver `megaraid_sas`. Module parameter `smp_affinity_enable=0`.

| Disk | Size | Media | SCSI | Use |
|---|---|---|---|---|
| sda | 893.8 GB | SSD (`ROTA=0`) | `0:3:110:0` | sda1 1 GB `/boot/efi` (vfat), sda2 2 GB `/boot` (ext4), sda3 890.7 GB LVM. LV `ubuntu-vg/ubuntu-lv` is 500 GB mounted on `/` (ext4). |
| sdb | 14.6 TB | HDD (`ROTA=1`) | `0:3:111:0` | sdb1 mounted on `/data` (ext4) |

### Display

Matrox MGA G200eH3, PCI `0000:01:00.1` (`102b:0538`), HPE iLO5 VGA (`1590:00e4`). Driver `mgag200`.

### IOMMU

`intel_iommu=on iommu=pt`. 323 IOMMU groups are present. The E810 VF and both ACC100 functions are on `vfio-pci`.

## Kernel boot

Set in `/etc/default/grub` and `/etc/default/grub.d/`. These apply to the whole machine.

| Parameter | Value | Effect on Ubuntu |
|---|---|---|
| `isolcpus` | `domain,managed_irq,2-15,24-31,32-47` | Removes these CPUs from scheduler domains and from kernel-managed IRQ balancing. A normal process runs here only when its affinity includes the CPU. Live `isolated`: `2-15,24-47`. |
| `nohz_full` | `2-15,24-31,32-47` | Disables the periodic tick on those CPUs when a single task is running. Live `nohz_full`: `2-15,24-47`. |
| `rcu_nocbs` | `2-15,24-31,32-47` | Moves RCU callbacks off the isolated CPUs. |
| `kthread_cpus` | `0-1,16-23,48-63` | Binds kernel threads to the housekeeping CPUs. |
| `irqaffinity` | `0-1,16-23,48-63` | Default destination for IRQs. `/proc/irq/default_smp_affinity` is `ffff0000,00ff0003`, which is this set. |
| `skew_tick` | `1` | Offsets the timer tick across CPUs. |
| `intel_idle.max_cstate` | `0` | Disables the Intel idle driver. |
| `processor.max_cstate` | `1` | CPUs stop at C1 and do not enter deeper C-states. |
| `GRUB_FLAVOUR_ORDER` | `realtime` | Boots the PREEMPT_RT kernel. |

`irqbalance` is disabled and inactive, so IRQs are not moved every 10 seconds.

Sources:

- `/etc/default/grub` — `GRUB_CMDLINE_LINUX`
- `/etc/default/grub.d/50-p5g-iommu.cfg` — IOMMU (not a CPU/IRQ scheduler parameter)
- `/etc/default/grub.d/60-p5g-cstates.cfg` — C-state limits
- `/etc/default/grub.d/99-realtime.cfg` — realtime kernel flavour

## Scheduler sysctl (applied when the gNB environment runs)

Written by `/opt/oai-gnb/scripts/env/oai_gnb_env.sh` (`apply_kernel_rt_tuning`). These values are live. They are not stored in `/etc/sysctl.d/`.

| Parameter | Live value | Value the script restores | Effect |
|---|---|---|---|
| `kernel.sched_rt_runtime_us` | `-1` | `950000` | `SCHED_FIFO` / `SCHED_RR` tasks may use 100% of a CPU. |
| `kernel.timer_migration` | `0` | `1` | Timers stay on the CPU that armed them. |
| `kernel.nmi_watchdog` | `0` | `1` | NMI watchdog is off. |
| `kernel.watchdog` | `0` | `1` | Kernel watchdog is off. |
| `vm.stat_interval` | `120` | `1` | VM statistics run every 120 seconds. |

`kernel.sched_rt_period_us` is `1000000` (unchanged).

## Process CPU affinity

Housekeeping drop-ins keep SSH and journald off the DU socket. Comment in the units: leaving ssh/journald on CPU 0–1 freezes the host when a 100 MHz 4×4 run starts.

| Unit | Effective CPUs | Notes |
|---|---|---|
| `ssh`, `systemd-journald`, `systemd-logind`, `p5g-tp-api`, `user.slice` | 16–23, 48–63 | User SSH/tmux sessions follow `user.slice`. `journald` has `Nice=-1`. |
| `du-test-center` | 0–13, 16–23, 48–63 | Unit file sets `0-13`; drop-in `50-node1-housekeep.conf` adds `16-23,48-63`. |

Timing daemons. Policy file: `/opt/firmware/timing/configs/systemd/dropins/p5g-timing-cpu` (`CPU_CORE_TIMING=2`, `CPU_CORE_SYNC=3`).

| Unit | CPU | Scheduler | Priority |
|---|---|---|---|
| `ts2phc-master` | 2 | `SCHED_FIFO` | 90 |
| `ptp-master` | 2 | `SCHED_FIFO` | 70 |
| `phc2sys-master` | 3 | `SCHED_FIFO` | 80 |
| `gpsd`, `nmea-bridge`, `synce4l_master` | 3 | normal | — |

`LimitRTPRIO=95` on `ptp-master`, `phc2sys-master`, and `ts2phc-master`.

RAN and core:

| Unit | CPUs | Notes |
|---|---|---|
| `ocudu-gnb-ofh` | 4–15, 32–45 | `LimitSTACK=33554432`. CPUs 46–47 stay isolated and are not in this affinity. |
| `open5gs-amfd`, `open5gs-smfd` | 16–17 | |
| `open5gs-ausfd`, `bsfd`, `nrfd`, `nssfd`, `pcfd`, `scpd`, `seppd`, `sepp2d`, `udmd`, `udrd` | 18–21 | |
| `open5gs-hssd`, `mmed`, `pcrfd`, `sgwcd`, `sgwud`, `webui` | 22–23 | |
| `open5gs-upfd` | 24–31 | These CPUs are also in `isolcpus` / `nohz_full`. |

## Interrupts

| Setting | Live value | Effect |
|---|---|---|
| `irqaffinity` and `default_smp_affinity` | CPUs 0–1, 16–23, 48–63 | An IRQ with no explicit affinity lands on housekeeping CPUs. |
| `isolcpus=...,managed_irq` | 2–15, 24–47 | The kernel does not place managed IRQs on isolated CPUs. |
| `irqbalance` | disabled, inactive | IRQs are not rebalanced. |
| `megaraid_sas smp_affinity_enable` | `0` (module parameter is 0) | MegaRAID does not pin one MSI-X vector to every CPU. Root is on this controller. File: `/etc/modprobe.d/megasas-housekeeping.conf`. |
| ice `0000:11:00.0` `:misc` (IRQ 159, EXTTS / 1PPS) | CPU 2 | Same core as `ts2phc` / `ptp4l`. |
| ice `0000:11:00.1`, `.2`, `.3` `:misc` | CPU 3 | Same core as `phc2sys`. |
| ice TxRx and `ctrl-TxRx` queues | CPUs 0–1 | NIC queues stay on socket-0 housekeeping. |
| `ethtool -L` on ice | `combined 4` | Four TxRx queues per port. |
| `ethtool -C` on ice | measured `rx-usecs 50`, `tx-usecs 50` | `03_irq_affinity.sh` writes `0` when it runs. The live value at the time of this note is 50/50. |

IRQ policy is applied by `/opt/firmware/timing/scripts/03_irq_affinity.sh`:

- `:misc` of the TS2PHC interface → `CPU_CORE_TIMING` (2)
- `:misc` of the other ice PFs → `CPU_CORE_SYNC` (3)
- every TxRx / ctrl queue → `CPU_IRQ_LEFTOVER` (0–1)

Observed pins:

| IRQ | Affinity | Name |
|---|---|---|
| 159 | 2 | `ice-0000:11:00.0:misc` |
| 160–163 | 0–1 | `ice-ice0-TxRx-0` … `TxRx-3` |
| 225 | 0–1 | `ice-0000:11:00.0:ctrl-TxRx-0` |
| 292 | 3 | `ice-0000:11:00.1:misc` |
| 293–296 | 0–1 | `ice-ice1-TxRx-0` … `TxRx-3` |
| 325 | 0–1 | `ice-0000:11:00.1:ctrl-TxRx-0` |
| 425 | 3 | `ice-0000:11:00.2:misc` |
| 426–429 | 0–1 | `ice-ice2-TxRx-0` … `TxRx-3` |
| 458 | 0–1 | `ice-0000:11:00.2:ctrl-TxRx-0` |
| 558 | 3 | `ice-0000:11:00.3:misc` |
| 591 | 0–1 | `ice-0000:11:00.3:ctrl-TxRx-0` |

## What this file does not include

Network buffer sysctl is set and is not a hardware parameter: `net.core.rmem_max=67108864`, `net.core.rmem_default=33554432`, `net.core.wmem_max=67108864`, `net.core.wmem_default=33554432`, `net.core.netdev_max_backlog=10000`, `net.ipv4.ip_forward=1`, `net.ipv6.conf.all.forwarding=1`.
