# Patient-to-Room Assignment with Single-Room Entitlements

A study of integer programming models for assigning hospital patients to rooms, based on the paper by Brandt, Büsing and Engelhardt (*European Journal of Operational Research*, 2025).

## Team

- Baran Mohammadtaghi
- Kimiasadat Foroutan
- Aylin Ayati
- Fatemeh Mohammadzadeh

## The Problem

Every patient in a ward needs a room for each day of their stay.

**Hard constraints**
- Room capacities must be respected.
- Female and male patients cannot share a room.

**Objectives**
- Minimise the number of patient transfers between rooms.
- Maximise the number of days on which patients entitled to a single room are alone in their room.

## Core Model: Minimising Transfers

Decision variables (all binary):

| Variable | Equals 1 if |
|---|---|
| $x_{prt}$ | patient $p$ is in room $r$ in period $t$ |
| $g_{rt}$ | room $r$ is used by female patients in period $t$ |
| $\delta_{prt}$ | patient $p$ leaves room $r$ after period $t$ |

Objective:

```math
\min \sum_{t}\sum_{p \in P(t)}\sum_{r} \delta_{prt} + |F| - \sum_{(r,p) \in F} x_{pr1}
```

Here $P(t)$ is the set of patients present in period $t$, and $F$ is the set of pre-assigned (room, patient) pairs.

Constraints:

```math
\sum_{r} x_{prt} = 1 \qquad \forall t,\; p \in P(t)
```

```math
\sum_{p \in P^{f}(t)} x_{prt} \le c_r\, g_{rt} \qquad \forall t, r
```

```math
\sum_{p \in P^{m}(t)} x_{prt} \le c_r\, (1 - g_{rt}) \qquad \forall t, r
```

```math
x_{prt} - x_{pr(t+1)} \le \delta_{prt} \qquad \forall r, p,\; a_p \le t < d_p - 1
```

where $c_r$ is the capacity of room $r$, and $a_p$ and $d_p$ are the arrival and discharge periods of patient $p$.

## Key Ideas from the Paper

- **Fast feasibility check:** in a ward with only double rooms, period $t$ is feasible if and only if $\lceil F_t/2 \rceil + \lceil M_t/2 \rceil$ does not exceed the number of rooms ($F_t$, $M_t$: female and male patients).
- **Upper bound on single-room requests:** for rooms with one or two beds, the maximum number of requests that can be met in each period has a closed formula.
- **Aggregated constraints:** combining capacity and gender separation reduces solution time.
- **Dynamic planning:** a rolling-horizon heuristic re-plans the ward as new patients register.

## Results Reported by the Authors

- Tested on 62 real-world instances, each covering one year, and 320 artificial instances.
- More than 95% of daily iterations on real data were solved in under one second.
- 44 of the 62 real instances reached the upper bound on single-room requests (5 others had no such requests).

These are the results of the original study, not of this repository.

## Our Work

- Review and presentation of the paper
- Small-scale implementation of the models (in progress)

## Reference

Brandt, T., Büsing, C., & Engelhardt, F. (2025). Patient-to-room assignment with single-rooms entitlements: Combinatorial insights and integer programming formulations. *European Journal of Operational Research*, 325, 20–37. https://doi.org/10.1016/j.ejor.2025.02.018

The authors' code and benchmark instances: `TabeaBrandt/patient-to-room_assignment` on GitHub.
