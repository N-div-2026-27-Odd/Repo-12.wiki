# 3. PROBLEM DEFINITION

## 3.1 Problem Statement
Manual interior wall painting is labor-intensive, time-consuming, inconsistent in coat thickness, and poses significant safety hazards when working at elevated heights using ladders or scaffolding. There is a need for a compact, low-cost, semi-automated **Wall Painting Machine** capable of delivering uniform paint coverage across vertical wall surfaces safely and efficiently with minimal human intervention.

---

## 3.2 Background & Need
* **Safety Risks:** Painting upper wall sections requires ladders or scaffolding, increasing the risk of falls and operator fatigue.
* **Inconsistent Finish:** Manual brushing and rolling often produce uneven coat thickness, visible roller marks, drips, and paint wastage.
* **High Labor & Time Cost:** Conventional painting requires skilled labor and repetitive vertical passes, slowing down residential and commercial projects.
* **Lack of Affordable Automation:** Existing industrial painting robots are bulky, expensive, and unsuitable for standard indoor rooms.

---

## 3.3 Project Objectives
1. **Automate Vertical Painting:** Design a scissor-lift-based vertical actuation system (NEMA 17 stepper + T8 lead screw) to paint wall heights up to **2.0 m** without ladders.
2. **Ensure Uniform Paint Delivery:** Integrate a **1.5 L** onboard paint reservoir and a **12V DC geared pump** (~0.5 L/min flow rate) for continuous, drip-free paint supply.
3. **Maintain Consistent Wall Contact & Distance:** Use an **HC-SR04 ultrasonic sensor** and **servo-actuated end-effector** (roller/nozzle articulation) to maintain accurate surface alignment.
4. **Embedded Control & Safety:** Implement automated vertical stroke cycles, pump relay switching, and level monitoring using an **ESP32 microcontroller**.
5. **Portability & Cost-Effectiveness:** Keep the frame lightweight (Aluminum 6061, total lifted load ~4 kg) and powerable via standard **12V–3A** and **5V–2A** DC supplies.

---

## 3.4 Engineering Specifications & Constraints

| *Parameter* | *Target Specification / Constraint* |
| :--- | :--- |
| **Maximum Vertical Reach** | Up to 2.0 m (scissor lift elevation) |
| **Lifted Payload Capacity** | ~4.0 kg (scissor arms, applicator head, sensors, wet tubing) |
| **Paint Reservoir Capacity** | 1.5 L (water-based interior wall paint) |
| **Target Flow Rate** | 0.3 – 0.6 L/min |
| **Wall Sensing Range** | 2 cm – 400 cm (HC-SR04 ultrasonic feedback) |
| **Power Supply** | Dual rail: 12V DC (3A) for motors/pump, 5V DC (2A) for logic/servos |
| **Operating Environment** | Flat, vertical indoor walls |

---

## 3.5 Scope of the Project
* **In Scope:** Mechanical scissor-lift structure, automated vertical stroke motion, controlled paint pumping, end-effector angle articulation, ultrasonic wall-distance sensing, and ESP32 control firmware.
* **Out of Scope:** Autonomous room-to-room navigation, ceiling painting, surface putty/sanding preparation, and multi-color switching.