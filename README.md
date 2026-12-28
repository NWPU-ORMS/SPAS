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

**Instance availability.** The repository currently contains 62 of the 64 benchmark instances. The **2-day overstay** versions of `L-M-60` and `L-M-70` are temporarily unavailable. We will add them once we recover and verify the original files. Both 1-day versions are available.

The benchmark design covers 1-day and 2-day overstays across eight families, each with four nominal demand-to-supply ratio (DSR) levels.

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

The `M-L` instances are in `static version/example/overstay_1day/Uset1000/` and `static version/example/overstay_2days/Uset1000/`. In legacy `Uset*` folders, `N1`, `N2`, `N3`, and `N4` correspond to nominal DSR levels of 40%, 50%, 60%, and 70%, respectively. The realized DSR may differ from the nominal level. It appears as the percentage on the `Total occupancy` line in each instance's `profile.txt`.

## Errata for Supplementary Material

For the 12 instances from `M-L-40` through `L-M-70`, we inadvertently interchanged the SAA-SV objective values in **Tables 13 and 14** while preparing the supplementary tables.

For $W^{OP} = 100$, use the SAA-SV objective values in **Table 16** for the 1-day case and **Table 17** for the 2-day case. For example, the corresponding values for `M-L-40` are `106,557.4` and `230,314.4`, respectively.

## Reproducibility Note

In `instance generator/ins_gen.py`, the condition `rg != 'All' or rg != 'SG'` is always true. As a result, the generator adds a gender penalty of 50 per patient per night to the assignment cost for every room with the `SG` or `All` policy, regardless of the patient's gender.

We retain the original cost calculation and the corresponding `C_pr.txt` files to support replication of the reported experiments. For new instances, the intended condition is `rg not in ('All', 'SG')`. Using this correction changes the cost matrices.

## Requirements

The models were implemented and solved using Gurobi Optimizer 11.0.0 with its default parameter settings.
