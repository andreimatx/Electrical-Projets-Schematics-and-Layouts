**IMPORTANT Notes**:
These projects were carried out during my academic studies, some individually and others in collaboration with a colleague (as mentioned in the respective documentation). 
Teamwork and coordination were an important part of the process, and we placed great emphasis on developing these skills alongside the technical aspects.
**I am fully aware that most of these projects are primarily didactic and would require further refinement or development for real-world applications.** 
However, they represent valuable practice, as several of them were not only virtually designed and simulated but also physically implemented and tested.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Academic Project**:

This project, Adjustable PSU EMC Box, was developed in collaboration with Continental Automotive Romania and Politehnica University of Timișoara. 
The goal was to design and test a laboratory-grade adjustable power supply unit, compliant with EMC requirements. 
The system integrates multiple voltage regulators, Pi filters, battery protection circuits, and inrush current limiters, ensuring reliable and safe operation across different voltage domains. 
The work included schematic design, circuit simulation, PCB layout, thermal analysis, and experimental validation.

**Bachelor Project**:

This project aims to develop a new family of DC-DC converters for renewable energy applications, specifically in a solar energy conversion system. 
The system uses a photovoltaic panel to convert solar energy into electrical energy, with current and voltage measurements taken via a current sensor and voltage divider. 
A microcontroller processes this data through analog-to-digital conversion and controls the DC-DC converter using a PWM signal, influenced by the MPPT algorithm (using P&O). 
The first chapter introduces renewable energy concepts, highlighting the importance of solar energy in emission reduction efforts, with Scandinavian countries as examples of effective renewable energy use. 
It also reviews various MPPT algorithms, such as Perturb and Observe (P&O), and discusses the pros and cons of boost and hybrid SEPIC converters in photovoltaic systems. 
Chapter 2 delves into the MPPT algorithm for optimizing maximum power point tracking. Chapters 3, 4, 6 cover power electronics, detailing the creation of six converters. 
This is followed by the analysis, design, and simulation of the chosen converter. 
After simulations and design checks, the hardware and software implementation is described in chapters 6 and 7, with explanations and process captures. 
Chapter 8 presents experimental results, and chapter 9 concludes with the findings and contributions of the study. 
References and appendices are included at the end.

**Electrical Project**:

This project focused on the design and implementation of a frequency divider/counter system (÷26), built exclusively with HCT/HC digital circuits. 
The system includes a regulated 5V power supply, an oscillator capable of generating both manual and automatic clock signals, a binary counter using cascaded 74HC161 ICs, and a state detector for automatic reset. 
The outputs are displayed on LEDs, allowing the full counting cycle to be observed, including the reset sequence at state 26. 
The project involved schematic design, component simulations (using TINA-TI), PCB design, power dissipation analysis, and experimental validation using an oscilloscope.

**PADS and OrCAD**:

This folder contains several academic works developed with PADS and OrCAD, including schematic designs, PCB layouts, logic diagrams, simulations, and BOMs. 
The projects focus on analog and digital circuits (e.g., BF245A transistor-based amplifiers, pulse circuits with microcontrollers, PIC16F628A-based systems), showcasing complete flows from schematic capture to PCB layout and simulation.

**Zuken**:

This project demonstrates a regulated DC supply designed in Zuken. The circuit converts a 9–13V input into a stable 5V output using an LM7805 linear regulator, protected by a 1N4148 diode and stabilized with filtering capacitors. 
The PCB layout was created and simulated in 2D and 3D, including mounting holes, tracks, and silkscreen labels for input/output terminals. 
The design also integrates an LED indicator with a current-limiting resistor to confirm proper 5V regulation.
