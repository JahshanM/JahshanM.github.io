---
title: Portfolio
layout: post
---
# School
## York University 2024 - 2029
<i>"B. Eng. Specialized Honours in Electrical Engineering"</i> | GPA: B+
<br>
Coursework: Programming, Analog Circuits, Control Systems, Computer Architecture, Electronics, 
Signals and Systems, Digital Logic, Embedded Systems
<br>

# Career

## Life Cycle Support Intern
Company: Hitachi Rail <br>
From: September 2026 <br>
To: December 2026 <br>

**Job Description:** <br>
 - **Life Cycle Cost (LCC) & Bid Support:** Assisted in preparing Work Package estimates and traceable cost models for Long-Term Service Support (LTSS) and warranty proposals, aligning spare provisioning and repair strategies with client specifications. <br>
 - **System Life Cycle & Sustainability Analysis:** Conducted component status analyses and sustainability assessments across hardware modules and functional chains to evaluate long-term system availability and flag potential redesign requirements. <br>
 - **Obsolescence & Component Risk Management:** Monitored critical electronic components, hardware, and commercial off-the-shelf (COTS) software across CBTC and interlocking rail systems, identifying obsolescence risks and issuing technical bulletins to mitigate supply chain disruptions. <br>
 
**Lessons Learned:** <br>
- **Project Lifecycle:** Understanding the project lifecycle allowed me to better grasp my place in the projects I was placed in and researched <br>
- **Warranty Management:** By keeping track of obsolete components and system BOMs, I can better upkeep client's warranty contracts with our team <br>


 
# Extra Curricula

## Lead PCB Designer
Company: York University Robotics Society <br>
From: August 2026 <br>
To: _Current_ <br>

Job Description:
 - **Utilized Altium Designer** to design and validate 2 and 4 layer printed circuit boards.
 - **Leveraged Signal Integrity, and Power Analyzer** Altium extensions to ensure boards meet design requirements
 - **Used SPICE software** (LTSpice, PSpice and QSpice) to calibrate regulators and test subsystems to include in designed circuit boards.
 - **Utilized soldering equipment** to add and remove components on boards to test and improve current boards
 - **Used power supplies, digital multi meters, and oscilloscopes** to test, diagnose and fix current and old circuit boards.

---

### Designed:

**Science Module**<br>
Tags: Problem Analysis, Investigation, Design
<div align="center">
   <img src="/Pictures/SciBalls3D.png" style="width: 500px; flex-shrink: 0;">
</div>

**Functionality**
- Collects data from multiple sensors, measuring chemical data from soil<br>
- Controls 7 Servos to move soil and mix with various chemicals<br>
- Controlled using STM32<br>
- Communicates with rover and with external environment using multiple communication protocols: (CAN, UART, DFU, RS485) <br>
- Has chassis mount to remain secure to rover<br>

**Reflection**<br>
*Sciballs*, our rover science module board was the second main-line board I worked on for YURS, but was significantly larger than *Tilted*. Alongside dealing with multiple communication protocols and multiple sensors, power analysis was a massive portion of the board. Where *Tilted* took power directly from another board, *Sciballs* took power from the battery, and had to be adjusted to accommodate all it's components, it also has to handle several high current servos. Additionally, *Sciballs* is four layers, as opposed to the usual two layers, introducing additional complexities in terms of chosen materials, layer spacing, layer pours (if any) and signal integrity. There were multiple issues with the first design: our first and primary issue was the regulators not being their required voltages. The other issue was that I included a split plane on L2, from a signal integrity standpoint, this is risky as we run some delicate lines on L1, including USB-DFU. These things were fixed in the redesign.

**Learned**
- Use power analysis and signal integrity analysis in Altium
- Test switching regulator stability using oscilloscopes and digital multimeters
- SPICE simulation software (LTSpice, PSpice for TI, QSpice)
- Power fail safes: using TVS diodes, fuses and output capacitors to smooth output
- Layer stack management of 4 layer boards

**_Tilted_ Hall Effect Module**<br>
Tags: Use of Engineering Tools, Design

<div align="center">
   <img src="/Pictures/Tilted.png" style="width: 500px; flex-shrink: 0;">
</div>

**Functionality**
- Can be easily modified to accommodate two different communication protocols for ease of use (SPI or PWM)<br>
- Utilizes hall effect sensor to measure rover arm rotation<br>
- Mounts onto chassis to remain next to rover stepper motor<br>

**Reflection**<br>
*Tilted* was the first PCB I helped design for YURS. Initially, I was tasked with creating the schematic, I was told that it was supposed to support both SPI and PWM depending on what components were soldered on. With some research, I created said configuration, as well as a datasheet explaining how to solder the board to each configuration, and how to test the board using a multimeter. After that, I was tasked with routing the PCB, which took a lot longer than expected. I was unfamiliar with routing best practices, and as such, it was very disorganized. Another member ultimately ended up routing it for me in a much cleaner way. After this experience, I decided to get more practice before designing my next board.

**Learned**
- Communication protocols
- Multi-layer routing
- Layer stack management of 2 layer boards
- Signal integrity best practices
