
<img width="847" height="552" alt="image" src="https://github.com/user-attachments/assets/e1414037-80f7-4b6e-9f2c-bed075fdb261" />


# ED4-PA: Physical Architecture & Subsystem Interactions

## 1. Activity 2.2: Subsystem List

| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Paint Storage & Feeding Subsystem |
| 2 | Roller (Applicator) Subsystem |
| 3 | Lifting & Mobility Subsystem |

---

## 2. Activity 3: Interaction Details

### Subsystem 1: Paint Storage & Feeding Subsystem

| Subsystem 1 | Subsystem 2 | Subsystem 3 |
| :--- | :--- | :--- |
| *Spatial* | Paint hose connection | Wall surface alignment |
| *Data* | Paint flow signal | Wall distance signal |
| *Material* | Paint supply | Wall surface |

*Interaction Details:*
* Subsystem 1 -> Subsystem 2: Supplies paint through a hose.
* Subsystem 1 -> Subsystem 3: Sends paint-flow information.

---

### Subsystem 2: Roller (Applicator) Subsystem

| Subsystem 2 | Subsystem 1 | Subsystem 3 |
| :--- | :--- | :--- |
| *Spatial* | Connected paint hose | Spray nozzle position |
| *Data* | Paint flow command | Spraying control signal |
| *Material* | Paint received | Paint sprayed |

*Interaction Details:*
* Subsystem 2 -> Subsystem 1: Receives paint supply.
* Subsystem 2 -> Subsystem 3: Delivers paint to the spray nozzle.

---

### Subsystem 3: Lifting & Mobility Subsystem

| Subsystem 3 | Subsystem 1 | Subsystem 2 |
| :--- | :--- | :--- |
| *Spatial* | Wall distance | Nozzle alignment |
| *Data* | Distance feedback | Spray control signal |
| *Material* | Wall surface | Paint received |

*Interaction Details:*
* Subsystem 3 -> Subsystem 1: Sends wall-distance feedback.
* Subsystem 3 -> Subsystem 2: Receives paint for spraying.