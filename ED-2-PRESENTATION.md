# TEAM Number - 12: Automated Wall Painting Machine

This repository contains the comprehensive engineering design documentation, problem definitions, functional analyses, concept variants, and system architecture for the *Automated Wall Painting Machine* project by Team 12.

---

## 1. Problem Definition (ED1-PD)

The table below outlines the core problem identification, operational objectives, and functional requirements for the wall painting machine[span_0](start_span)[span_0](end_span).

| Q# | Question | Answer | Objective | Function |
|:--:|---|---|---|---|
| 1 | What problem is identified? | Painting a wall by hand takes time and can produce uneven coverage over large areas[span_1](start_span)[span_1](end_span). | Save time[span_2](start_span)[span_2](end_span) | Paint wall surface[span_3](start_span)[span_3](end_span) |
| 2 | Why is the problem important? | Manual painting requires repeated effort and careful coordination to maintain a consistent finish[span_4](start_span)[span_4](end_span). | Improve efficiency[span_5](start_span)[span_5](end_span) | Move paint applicator evenly[span_6](start_span)[span_6](end_span) |
| 3 | What is the proposed solution? | A machine that moves a paint roller or brush across a wall using a guided mechanism[span_7](start_span)[span_7](end_span). | Automation[span_8](start_span)[span_8](end_span) | Move applicator across wall[span_9](start_span)[span_9](end_span) |
| 4 | Who may use it? | Painters, maintenance workers, contractors, and people painting large indoor wall areas[span_10](start_span)[span_10](end_span). | Usability[span_11](start_span)[span_11](end_span) | Allow user to start and guide operation[span_12](start_span)[span_12](end_span) |
| 5 | What is the input? | A prepared wall, paint loaded into the system, and power or manual control input[span_13](start_span)[span_13](end_span). | Convenience[span_14](start_span)[span_14](end_span) | Receive paint and control input[span_15](start_span)[span_15](end_span) |
| 6 | What is the output? | A painted wall section with consistent coverage[span_16](start_span)[span_16](end_span). | Quality[span_17](start_span)[span_17](end_span) | Apply paint to wall[span_18](start_span)[span_18](end_span) |
| 7 | How does it move vertically? | A guide rail, lead screw, belt drive, or lifting mechanism moves the applicator up and down[span_19](start_span)[span_19](end_span). | Coverage[span_20](start_span)[span_20](end_span) | Raise and lower applicator[span_21](start_span)[span_21](end_span) |
| 8 | How does it move horizontally? | A wheeled base, sliding carriage, or repositionable frame moves the system sideways[span_22](start_span)[span_22](end_span). | Coverage[span_23](start_span)[span_23](end_span) | Position machine along wall[span_24](start_span)[span_24](end_span) |
| 9 | How is paint applied? | A roller or brush contacts the wall, supplied by a small reservoir[span_25](start_span)[span_25](end_span). | Uniformity[span_26](start_span)[span_26](end_span) | Transfer paint and control flow[span_27](start_span)[span_27](end_span) |
| 10 | What provides motion? | A geared DC motor or suitable actuator drives the selected mechanism[span_28](start_span)[span_28](end_span). | Automation[span_29](start_span)[span_29](end_span) | Drive the moving parts[span_30](start_span)[span_30](end_span) |
| 11 | How is it controlled? | A switch, controller, or limit switches start, stop, and limit travel[span_31](start_span)[span_31](end_span). | Control[span_32](start_span)[span_32](end_span) | Control movement and stopping[span_33](start_span)[span_33](end_span) |
| 12 | How is safety improved? | Using guards, stable supports, cable management, and travel limits[span_34](start_span)[span_34](end_span). | Safety[span_35](start_span)[span_35](end_span) | Keep moving parts controlled[span_36](start_span)[span_36](end_span) |
| 13 | How is maintenance handled? | Making the roller, paint container, and moving parts accessible for cleaning[span_37](start_span)[span_37](end_span). | Maintainability[span_38](start_span)[span_38](end_span) | Allow cleaning and replacement[span_39](start_span)[span_39](end_span) |
| 14 | What is the main advantage? | It reduces repetitive manual effort and helps produce consistent wall coverage[span_40](start_span)[span_40](end_span). | Reduce effort[span_41](start_span)[span_41](end_span) | Repeat controlled strokes[span_42](start_span)[span_42](end_span) |
| 15 | What is the expected result? | A prototype demonstrating controlled movement and paint application on a test wall[span_43](start_span)[span_43](end_span). | Demonstration[span_44](start_span)[span_44](end_span) | Paint a test area[span_45](start_span)[span_45](end_span) |
| 16 | How does the user load paint? | By using an accessible paint container and loading point provided by the design[span_46](start_span)[span_46](end_span). | Ease of use[span_47](start_span)[span_47](end_span) | Load paint and prepare machine[span_48](start_span)[span_48](end_span) |
| 17 | How is the machine positioned? | By placing a stable frame or base against the wall[span_49](start_span)[span_49](end_span). | Safety[span_50](start_span)[span_50](end_span) | Place machine near the wall[span_51](start_span)[span_51](end_span) |
| 18 | How does it stop at travel end? | Using limit switches, end stops, or manual stop controls[span_52](start_span)[span_52](end_span). | Control[span_53](start_span)[span_53](end_span) | Stop at end of travel[span_54](start_span)[span_54](end_span) |
| 19 | How is cleanup handled? | By making roller and paint-contact parts removable[span_55](start_span)[span_55](end_span). | Maintenance/cleaning[span_56](start_span)[span_56](end_span) | Clean after use[span_57](start_span)[span_57](end_span) |
| 20 | How are alternative concepts judged? | By scoring them using a Pugh chart based on weighted objectives[span_58](start_span)[span_58](end_span). | Concept selection[span_59](start_span)[span_59](end_span) | Compare designs objectively[span_60](start_span)[span_60](end_span) |

---

## 2. Activity 1: Functions Mapping (ED2-CD)

Comparison of functions analyzed from both the user perspective and the designer perspective[span_61](start_span)[span_61](end_span).

| No. | Functions from User Perspective | Functions from Designer Perspective |
|:--:|---|---|
| 1 | Load paint and prepare the machine[span_62](start_span)[span_62](end_span) | Provide an accessible paint container and loading point[span_63](start_span)[span_63](end_span) |
| 2 | Place machine near the wall[span_64](start_span)[span_64](end_span) | Provide a stable frame or base[span_65](start_span)[span_65](end_span) |
| 3 | Position the roller at the wall[span_66](start_span)[span_66](end_span) | Provide an adjustable roller holder or carriage[span_67](start_span)[span_67](end_span) |
| 4 | Start painting[span_68](start_span)[span_68](end_span) | Provide a clear switch or control interface[span_69](start_span)[span_69](end_span) |
| 5 | Move applicator vertically[span_70](start_span)[span_70](end_span) | Use a guide rail, belt drive or lead-screw mechanism[span_71](start_span)[span_71](end_span) |
| 6 | Cover the next wall strip[span_72](start_span)[span_72](end_span) | Allow safe repositioning or horizontal travel[span_73](start_span)[span_73](end_span) |
| 7 | Apply paint evenly[span_74](start_span)[span_74](end_span) | Select suitable roller width and controlled contact pressure[span_75](start_span)[span_75](end_span) |
| 8 | Control paint quantity[span_76](start_span)[span_76](end_span) | Use a roller reservoir or controlled paint-feed arrangement[span_77](start_span)[span_77](end_span) |
| 9 | Stop at the end of travel[span_78](start_span)[span_78](end_span) | Use limit switches, end stops or manual stop control[span_79](start_span)[span_79](end_span) |
| 10 | Prevent tipping or slipping[span_80](start_span)[span_80](end_span) | Use a wide base, supports or suitable clamps[span_81](start_span)[span_81](end_span) |
| 11 | Avoid contact with moving parts[span_82](start_span)[span_82](end_span) | Add guards and keep pinch points covered[span_83](start_span)[span_83](end_span) |
| 12 | Clean after use[span_84](start_span)[span_84](end_span) | Make roller and paint-contact parts removable[span_85](start_span)[span_85](end_span) |
| 13 | Move or store the machine[span_86](start_span)[span_86](end_span) | Use a compact, manageable frame[span_87](start_span)[span_87](end_span) |
| 14 | Inspect and repair components[span_88](start_span)[span_88](end_span) | Use accessible fasteners and replaceable parts[span_89](start_span)[span_89](end_span) |
| 15 | Use the machine repeatedly[span_90](start_span)[span_90](end_span) | Choose components suited to repeated operation[span_91](start_span)[span_91](end_span) |
| 16 | Operate safely[span_92](start_span)[span_92](end_span) | Provide insulated and protected electrical components[span_93](start_span)[span_93](end_span) |
| 17 | Assemble the machine easily[span_94](start_span)[span_94](end_span) | Toolless assembly and simple, user-friendly parts[span_95](start_span)[span_95](end_span) |
| 18 | Operate safely in emergency[span_96](start_span)[span_96](end_span) | Emergency stop, safety interlocks and roller shielding[span_97](start_span)[span_97](end_span) |
| 19 | Reduce power consumption[span_98](start_span)[span_98](end_span) | Use an energy-efficient motor and rechargeable battery[span_99](start_span)[span_99](end_span) |

---

## 3. Subfunctions & Component Selection Options

Hardware implementation options for each subfunction category of the system[span_100](start_span)[span_100](end_span).

| Category | Subfunction / Task | Option 1 | Option 2 | Option 3 | Option 4 |
|:--:|---|---|---|---|---|
| *1* | Hold / store the paint[span_101](start_span)[span_101](end_span) | Open paint tray[span_102](start_span)[span_102](end_span) | Closed paint tank[span_103](start_span)[span_103](end_span) | Bucket with clamp[span_104](start_span)[span_104](end_span) | Cartridge / bottle[span_105](start_span)[span_105](end_span) |
| *2* | Feed paint to application[span_106](start_span)[span_106](end_span) | Gravity feed[span_107](start_span)[span_107](end_span) | Electric pump[span_108](start_span)[span_108](end_span) | Hand pump[span_109](start_span)[span_109](end_span) | Squeeze / piston feed[span_110](start_span)[span_110](end_span) |
| *3* | Apply paint on wall[span_111](start_span)[span_111](end_span) | Paint roller[span_112](start_span)[span_112](end_span) | Spray nozzle[span_113](start_span)[span_113](end_span) | Flat brush pad[span_114](start_span)[span_114](end_span) | Foam applicator[span_115](start_span)[span_115](end_span) |
| *4* | Provide power[span_116](start_span)[span_116](end_span) | Electric motor[span_117](start_span)[span_117](end_span) | Hand crank[span_118](start_span)[span_118](end_span) | Battery DC motor[span_119](start_span)[span_119](end_span) | Pedal mechanism[span_120](start_span)[span_120](end_span) |
| *5* | Move up / down the wall[span_121](start_span)[span_121](end_span) | Telescopic pole[span_122](start_span)[span_122](end_span) | Lead screw mast[span_123](start_span)[span_123](end_span) | Rope and pulley[span_124](start_span)[span_124](end_span) | Scissor lift[span_125](start_span)[span_125](end_span) |
| *6* | Ensure safety[span_126](start_span)[span_126](end_span) | Roller guard[span_127](start_span)[span_127](end_span) | Emergency stop[span_128](start_span)[span_128](end_span) | Safety lock / Interlock[span_129](start_span)[span_129](end_span) | Insulated cover[span_130](start_span)[span_130](end_span) |
| *7* | Clean and maintain[span_131](start_span)[span_131](end_span) | Removable roller[span_132](start_span)[span_132](end_span) | Detachable tank[span_133](start_span)[span_133](end_span) | Washable tray[span_134](start_span)[span_134](end_span) | Quick-release parts[span_135](start_span)[span_135](end_span) |

---

## 4. Concept Design Matrix

Evaluation of different architectural configurations across four alternative design concepts[span_136](start_span)[span_136](end_span).

| Serial No. | Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4 |
|:--:|---|---|---|---|---|
| *1* | Provide a stable frame or base[span_137](start_span)[span_137](end_span) | Metal frame[span_138](start_span)[span_138](end_span) | Aluminium frame[span_139](start_span)[span_139](end_span) | Plastic frame[span_140](start_span)[span_140](end_span) | Wooden frame[span_141](start_span)[span_141](end_span) |
| *2* | Move the machine[span_142](start_span)[span_142](end_span) | Wheels[span_143](start_span)[span_143](end_span) | Tracks[span_144](start_span)[span_144](end_span) | Sliding rails[span_145](start_span)[span_145](end_span) | Manual movement[span_146](start_span)[span_146](end_span) |
| *3* | Store paint[span_147](start_span)[span_147](end_span) | Paint tank[span_148](start_span)[span_148](end_span) | Paint bucket[span_149](start_span)[span_149](end_span) | Paint cartridge[span_150](start_span)[span_150](end_span) | External container[span_151](start_span)[span_151](end_span) |
| *4* | Pump the paint[span_152](start_span)[span_152](end_span) | Electric pump[span_153](start_span)[span_153](end_span) | Manual pump[span_154](start_span)[span_154](end_span) | Air-pressure pump[span_155](start_span)[span_155](end_span) | Gravity feed[span_156](start_span)[span_156](end_span) |
| *5* | Apply paint to the wall[span_157](start_span)[span_157](end_span) | Roller[span_158](start_span)[span_158](end_span) | Spray gun[span_159](start_span)[span_159](end_span) | Brush[span_160](start_span)[span_160](end_span) | Paint pad[span_161](start_span)[span_161](end_span) |
| *6* | Control vertical movement[span_162](start_span)[span_162](end_span) | Motorized lift[span_163](start_span)[span_163](end_span) | Manual lift[span_164](start_span)[span_164](end_span) | Screw mechanism[span_165](start_span)[span_165](end_span) | Sliding mechanism[span_166](start_span)[span_166](end_span) |
| *7* | Control operation[span_167](start_span)[span_167](end_span) | Switches[span_168](start_span)[span_168](end_span) | Remote control[span_169](start_span)[span_169](end_span) | Mobile app[span_170](start_span)[span_170](end_span) | Automatic sensor[span_171](start_span)[span_171](end_span) |

---

## 5. Activity 2: Function Tree Hierarchy

The structured functional breakdown and sub-system organization of the wall painting machine[span_172](start_span)[span_172](end_span).

### *Overall Goal*
> To provide a safe, fast, and efficient way to paint walls, reducing time and effort for the user[span_173](start_span)[span_173](end_span).

### *Main System Branches*

1. *Input Function* (What goes into the system)[span_174](start_span)[span_174](end_span)
   * *Paint:* Water-based wall paint[span_175](start_span)[span_175](end_span)
   * *Power Supply:* Battery / DC supply[span_176](start_span)[span_176](end_span)
   * *User Input:* ON/OFF switch, speed knob[span_177](start_span)[span_177](end_span)
   * *Raw Material:* Food-safe / non-corrosive materials[span_178](start_span)[span_178](end_span)

2. *Process Function* (What the system does)[span_179](start_span)[span_179](end_span)
   * *Motor Drives Roller:* Rotates the paint roller[span_180](start_span)[span_180](end_span)
   * *Pump Feeds Paint:* Moves paint from tank to roller[span_181](start_span)[span_181](end_span)
   * *Control Circuit:* Regulates power and speed[span_182](start_span)[span_182](end_span)
   * *Safety Mechanism:* Prevents accidental contact[span_183](start_span)[span_183](end_span)
   * *Cleaning Mechanism:* Removable parts for cleaning[span_184](start_span)[span_184](end_span)

3. *Output Function* (What comes out)[span_185](start_span)[span_185](end_span)
   * *Painted Wall:* Uniform coat[span_186](start_span)[span_186](end_span)
   * *Waste Reduction:* Less paint wastage[span_187](start_span)[span_187](end_span)
   * *Time Saving:* Faster painting[span_188](start_span)[span_188](end_span)
   * *Ready to Use:* Wall ready for drying / finishing[span_189](start_span)[span_189](end_span)

4. *Control Function* (How it is operated / controlled)[span_190](start_span)[span_190](end_span)
   * *ON/OFF Switch:* Start/stop operation[span_191](start_span)[span_191](end_span)
   * *Speed Control:* Adjust roller speed and paint flow[span_192](start_span)[span_192](end_span)
   * *Safety Lock:* Works only when mast is locked[span_193](start_span)[span_193](end_span)
   * *Indicator:* Power / status indication[span_194](start_span)[span_194](end_span)

5. *Support Function* (What helps the system)[span_195](start_span)[span_195](end_span)
   * *Frame / Housing:* Holds all components[span_196](start_span)[span_196](end_span)
   * *Paint Roller:* Applies paint on wall[span_197](start_span)[span_197](end_span)
   * *Paint Tank:* Stores paint[span_198](start_span)[span_198](end_span)
   * *Motor:* Provides rotation[span_199](start_span)[span_199](end_span)
   * *Battery / Power Module:* Supplies electricity[span_200](start_span)[span_200](end_span)
   * *Wiring & Switches:* Connects components[span_201](start_span)[span_201](end_span)
   * *Wheels & Base:* Moves and stabilises[span_202](start_span)[span_202](end_span)
   * *Fasteners:* Assemble parts[span_203](start_span)[span_203](end_span)