# Stochastic Patient Admission Scheduling

This repository contains the implementation of the following paper:

> Haichao Liu, Yang Wang, Jin-Kao Hao, Abraham P. Punnen. Stochastic patient admission scheduling with an exponential number of scenarios. *IISE Transactions*, 2026, accept.

This repository contains two independent implementations and the instance data used in the paper:

- `static version/`: Static patient admission scheduling with SV and SAA-SV methods.
- `dynamic version/`: Rolling horizon planning for dynamic patient arrivals.
- `instance generator/`: Instance generation program and datasets.

Each solver version has its own source code, instances, README, logs, and results. Run commands from the corresponding version directory.

## Instance generator

Our instance generation program is based on the program of [Ceschia and Schaerf (2012)](https://bitbucket.org/satt/PASU/). The original program generates instances with a fixed overstay length for each patient. We modified the program to give a number of scenarios for each patient, where each scenario represents a possible realization of the overstay length for each patient.

- `instance generator/ins_gen.py`: Instance generation program.
- `instance generator/example/`: Randomly generated instances, grouped by maximum overstay (`1dayOverstay`, `2daysOverstay`), size combination (`S-S`, `S-M`, `S-L`, `M-S`, `M-M`, `L-S`, `L-M`), and occupancy (`DSR40` to `DSR70`).
- `instance generator/real-life instance/`: Real-life hospital instance.

## Instance Organization

The benchmark set covers both **1-day overstay** and **2-day overstay** cases across 8 instance families (`S-S` through `L-M`), each with 4 demand-to-supply ratio (DSR) levels (`DSR40`, `DSR50`, `DSR60`, `DSR70`):

| Family | Rooms | Patients | Planning Horizon (Days) | Legacy Folder Name |
| :--- | :---: | :---: | :---: | :--- |
| `S-S` | 8 | 50 | 14 | `Uset50` |
| `S-M` | 8 | 100 | 28 | `Uset100` |
| `S-L` | 8 | 200 | 56 | `Uset200` |
| `M-S` | 40 | 250 | 14 | `Uset250` |
| `M-M` | 40 | 500 | 28 | `Uset500` |
| `M-L` | 40 | 1,000 | 56 | `Uset1000` |
| `L-S` | 160 | 1,000 | 14 | `Uset1001` |
| `L-M` | 160 | 2,000 | 28 | `Uset2000` |

*Note: In legacy `Uset*` folders (e.g., `static version/example/overstay_1day/Uset1000` and `overstay_2days/Uset1000`), subfolders `N1`–`N4` correspond to `DSR40`–`DSR70`, respectively.*

## Errata for Supplementary Material

- For the 12 large instances (`M-L-40` to `L-M-70`), the `SAA-SV` values in **Table 13 (1-day overstay)** and **Table 14 (2-day overstay)** were inadvertently swapped during typesetting.
- The correct `SAA-SV` values for each case are those reported in **Table 16 (1-day overstay)** and **Table 17 (2-day overstay)** (e.g., for `M-L-40` with $W^{OP} = 100$, the 1-day objective is `106,557.4` and the 2-day objective is `230,314.4`).

## Requirements

The models were implemented and solved using Gurobi Optimizer 11.0.0 with its default parameter settings. 