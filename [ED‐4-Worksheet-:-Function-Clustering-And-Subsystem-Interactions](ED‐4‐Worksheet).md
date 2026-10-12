# ED3ED3-CS: Concept Selection (Pugh Chart)

## Task 1: Assign Weights to the Objectives

| Objectives | Weights |
| :--- | :---: |
| Safety | 9 |
| Ease of use | 8 |
| Portability | 6 |
| Use of standard parts | 5 |
| Cost | 7 |

---

## Task 2: Pugh Chart for Alternative Designs

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| SAFETY | 9 | DATUM | + | - | + |
| EASE OF USE | 8 | DATUM | &nbsp; | + | + |
| PORTABILITY | 6 | DATUM | - | + | &nbsp; |
| USE OF STANDARD PARTS | 5 | DATUM | &nbsp; | &nbsp; | - |
| COST | 7 | DATUM | - | - | - |
| *Score (+)* | &nbsp; | &nbsp; | *17* | *19* | *17* |
| *Score (-)* | &nbsp; | &nbsp; | *13* | *16* | *18* |
| *Total* | &nbsp; | &nbsp; | *4* | *3* | *-1* |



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