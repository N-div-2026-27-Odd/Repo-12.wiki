# ED4-PA: Physical Architecture & Subsystem Interactions[span_1](start_span)[span_1](end_span)

## 1. Activity 2.2: Subsystem List[span_2](start_span)[span_2](end_span)

| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Paint Storage & Feeding Subsystem[span_3](start_span)[span_3](end_span) |
| 2 | Roller (Applicator) Subsystem[span_4](start_span)[span_4](end_span) |
| 3 | Lifting & Mobility Subsystem[span_5](start_span)[span_5](end_span) |

---

## 2. Activity 3: Interaction Details[span_6](start_span)[span_6](end_span)

### Subsystem 1: Paint Storage & Feeding Subsystem[span_7](start_span)[span_7](end_span)

| Interaction Mapping | Subsystem 2 | Subsystem 3 |
| :--- | :--- | :--- |
| *Spatial*[span_8](start_span)[span_8](end_span) | Paint hose connection[span_9](start_span)[span_9](end_span) | Wall surface alignment[span_10](start_span)[span_10](end_span) |
| *Data*[span_11](start_span)[span_11](end_span) | Paint flow signal[span_12](start_span)[span_12](end_span) | Wall distance signal[span_13](start_span)[span_13](end_span) |
| *Material*[span_14](start_span)[span_14](end_span) | Paint supply[span_15](start_span)[span_15](end_span) | Wall surface[span_16](start_span)[span_16](end_span) |

*Interaction Details:*[span_17](start_span)[span_17](end_span)
* Subsystem 1 $\rightarrow$ Subsystem 2: Supplies paint through a hose[span_18](start_span)[span_18](end_span).
* Subsystem 1 $\rightarrow$ Subsystem 3: Sends paint-flow information[span_19](start_span)[span_19](end_span).

---

### Subsystem 2: Roller (Applicator) Subsystem[span_20](start_span)[span_20](end_span)

| Interaction Mapping | Subsystem 1 | Subsystem 3 |
| :--- | :--- | :--- |
| *Spatial*[span_21](start_span)[span_21](end_span) | Connected paint hose[span_22](start_span)[span_22](end_span) | Spray nozzle position[span_23](start_span)[span_23](end_span) |
| *Data*[span_24](start_span)[span_24](end_span) | Paint flow command[span_25](start_span)[span_25](end_span) | Spraying control signal[span_26](start_span)[span_26](end_span) |
| *Material*[span_27](start_span)[span_27](end_span) | Paint received[span_28](start_span)[span_28](end_span) | Paint sprayed[span_29](start_span)[span_29](end_span) |

*Interaction Details:*[span_30](start_span)[span_30](end_span)
* Subsystem 2 $\rightarrow$ Subsystem 1: Receives paint supply[span_31](start_span)[span_31](end_span).
* Subsystem 2 $\rightarrow$ Subsystem 3: Delivers paint to the spray nozzle[span_32](start_span)[span_32](end_span).

---

### Subsystem 3: Lifting & Mobility Subsystem[span_33](start_span)[span_33](end_span)

| Interaction Mapping | Subsystem 1 | Subsystem 2 |
| :--- | :--- | :--- |
| *Spatial*[span_34](start_span)[span_34](end_span) | Wall distance[span_35](start_span)[span_35](end_span) | Nozzle alignment[span_36](start_span)[span_36](end_span) |
| *Data*[span_37](start_span)[span_37](end_span) | Distance feedback[span_38](start_span)[span_38](end_span) | Spray control signal[span_39](start_span)[span_39](end_span) |
| *Material*[span_40](start_span)[span_40](end_span) | Wall surface[span_41](start_span)[span_41](end_span) | Paint received[span_42](start_span)[span_42](end_span) |

*Interaction Details:*[span_43](start_span)[span_43](end_span)
* Subsystem 3 $\rightarrow$ Subsystem 1: Sends wall-distance feedback[span_44](start_span)[span_44](end_span).
* Subsystem 3 $\rightarrow$ Subsystem 2: Receives paint for spraying[span_45](start_span)[span_45](end_span).