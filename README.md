# plc-based-elevator-control-system
PLC-Based Elevator Control System with an Interactive HMI developed using Mitsubishi GX Works2 and GT Designer3.

# PLC-Based Elevator Control System with Interactive HMI

## Project Overview

This project involves the development and simulation of a PLC-based elevator control system with an interactive Human-Machine Interface (HMI). It was developed as an individual laboratory project using Mitsubishi GX Works2 for PLC ladder logic programming and GT Designer3 for HMI development.

The system simulates a 10-floor elevator operation, incorporating floor selection, elevator movement, door control, directional indicators, and alarm functions. An interactive HMI was designed to provide a visual representation of the elevator's operation and allow users to interact with its different control features.

## Project Objectives

- Develop PLC ladder logic for a simulated 10-floor elevator control system.
- Design an interactive HMI using GT Designer3.
- Implement floor selection, movement control, and door operation.
- Integrate visual indicators and alarm functions into the HMI.
- Simulate and evaluate the coordination between PLC logic and the HMI.

## My Contributions

As an individual laboratory project, I was responsible for the overall development of the system, including:

- Developing the PLC ladder logic using Mitsubishi GX Works2.
- Designing and configuring the interactive HMI using GT Designer3.
- Creating elevator movement animations, floor indicators, and directional displays.
- Implementing interactive controls for floor selection, door operation, and alarm functions.
- Developing the HMI screens to visualize elevator movement and system status.
- Simulating and testing the PLC program and HMI on a computer.

## Technologies Used

- **PLC Programming:** Mitsubishi GX Works2, Ladder Logic
- **HMI Development:** GT Designer3
- **Control System:** PLC-Based Elevator Control
- **Development Environment:** Computer-Based Simulation

## System Operation

The elevator system is designed from an interior perspective, simulating the viewpoint of an operator or attendant inside the elevator cab. The HMI consists of a persistent Base Screen and two navigable windows: the First Window Screen (Control Panel) and the Second Window Screen (Elevator Status Monitor).

### 1. Base Screen

The Base Screen serves as the primary visual interface inside the elevator cab. It remains visible as the main display and includes the following elements:

- **Window Navigation:** Two buttons allow the user to switch between the First Window Screen and Second Window Screen.
- **Floor Position Display:** A numeric indicator above the elevator doors displays the current floor and updates while the elevator is moving.
- **Direction Indicators:** Up and down arrows indicate the elevator's direction of travel relative to its departure floor.
- **Door View:** Displays the area outside the elevator doors, with a different visual design for each floor.
- **Passenger Animation:** Two animated passengers are displayed inside the elevator cab for visual representation.

### 2. First Window Screen – Control Panel

The First Window Screen serves as the main operating interface, providing the controls and functions needed to operate the simulated elevator.

- **System Activation:** The Start button enables the control panel, while the Stop button halts the elevator operation.
- **Manual Door Control:** Open and Close buttons operate the elevator doors. Their horizontal movement is implemented using the Parts Movement function in GT Designer3.
- **Floor Selection:** Ten buttons represent the Ground Floor through the 9th Floor. Once a destination is selected, the remaining floor selection buttons are locked until the elevator reaches the selected floor.
- **Direction Indicators:** Up and down arrows display the elevator's current direction while traveling.
- **Numeric Value Display:** A digital numeric display presents the value associated with reaching the selected floor.
- **Alarm Function:** An alarm button activates an audible warning to alert operators of an emergency inside the elevator.
- **Fire Alarm Simulation:** A fire alarm sensor on the HMI triggers a simulated fire incident. When activated, the passengers display panic animations, a fire graphic appears on the elevator cab floor, and a corresponding fire sound effect plays. Pressing the alarm button clears the simulated fire and turns off the alarm, returning the system to normal operation.
- **Background Audio:** A toggle button enables or disables background music inside the elevator.

### 3. Second Window Screen – Elevator Status Monitor

The Second Window Screen provides a visual representation of the elevator's current position and movement.

- **Elevator Position:** A graphical representation of the elevator moves vertically according to the selected destination floor.
- **Floor Indicator Lights:** Ten indicator lights represent the Ground Floor through the 9th Floor. These indicators show the elevator's current position as it travels between floors.

### 4. Simulation and HMI Interaction

The PLC ladder logic was developed using Mitsubishi GX Works2, while the HMI was designed using GT Designer3. The project was developed and simulated on a computer to demonstrate the coordination between the PLC control program and the interactive HMI. The elevator movement, door operation, floor selection, visual indicators, animations, and emergency features are presented through the simulated interface.

## PLC Program

The elevator control logic was developed using Mitsubishi GX Works2 through ladder logic programming. Data registers, internal relays, timers, and arithmetic instructions were used to simulate elevator movement and manage floor positioning.

### Floor Positioning Logic

The system uses two primary data registers:

- **D0 – Current Floor Position:** Stores the elevator's current position. Its value is updated using the `INC` and `DEC` instructions to represent upward and downward movement.
- **D2 – Target Floor Position:** Stores the destination value corresponding to the floor selected by the user.

The PLC compares the current position (D0) with the target position (D2) to determine the elevator's direction of travel. If the target value is higher, the elevator moves upward through increment operations. If the target value is lower, it moves downward through decrement operations.

Timers regulate the intervals between position updates, while internal relays coordinate the movement sequence. The elevator continues moving until the current position matches the selected destination.

### Main PLC Programming Elements

- **Data Registers:** Used to store the current and target floor positions.
- **INC and DEC Instructions:** Update the elevator's position according to its direction of travel.
- **Timers:** Control the timing of simulated elevator movement.
- **Internal Relays:** Manage and coordinate different operating conditions.
- **Comparison Instructions:** Determine the relationship between the current and target floor positions.

## HMI Design and Features

The Human-Machine Interface (HMI) was developed using GT Designer3 to provide an interactive and visual representation of the elevator system. It consists of a persistent Base Screen and two navigable windows designed for elevator operation and status monitoring.

### 1. Base Screen

The Base Screen represents the interior view of the elevator cab and remains the primary visual display.

- **Window Navigation:** Buttons for switching between the First Window Screen and Second Window Screen.
- **Floor Position Display:** A numeric indicator showing the elevator's current floor.
- **Direction Indicators:** Up and down arrows representing the elevator's direction of travel.
- **Door View:** Different exterior-area designs corresponding to each floor.
- **Passenger Animation:** Two animated passengers displayed inside the elevator cab.

### 2. First Window Screen – Control Panel

The Control Panel provides interactive controls for operating and monitoring the simulated elevator.

- **Start and Stop Controls:** Enable or halt elevator operation.
- **Manual Door Controls:** Open and Close buttons with horizontally animated door movement using the Parts Movement function.
- **Floor Selection:** Ten buttons representing the Ground Floor through the 9th Floor. Other floor buttons become locked after a destination is selected until the elevator reaches it.
- **Direction Indicators:** Display the elevator's current travel direction.
- **Numeric Value Display:** Shows the numerical value associated with the selected destination.
- **Alarm Button:** Activates an audible alarm and can be used to clear the simulated fire incident.
- **Fire Alarm Simulation:** Activating the fire alarm sensor triggers a simulated fire regardless of the elevator's current floor or movement. This includes passenger panic animations, a fire graphic on the cab floor, and a corresponding fire sound effect. Pressing the Alarm button turns off the alarm and clears the simulated fire.
- **Background Music Control:** Allows the operator to turn background music on or off through the BG MUSIC (ON/OFF) controls.

### 3. Second Window Screen – Elevator Status Monitor

This screen provides a visual representation of the elevator's current location and movement.

- **Elevator Position Animation:** The elevator graphic moves vertically according to the selected destination.
- **Floor Position Indicators:** A row of ten indicator lights represents the Ground Floor through the 9th Floor, showing the elevator's current position.

### 4. Audio Management

The HMI includes background music, alarm sounds, and a fire sound effect to improve the simulation experience. However, the GT Designer3 sound function used in the project handles only one sound at a time.

To manage sound playback, the operator must turn off the background music using the BG MUSIC (OFF) button before another sound can be played. This allows the alarm and fire sound effects to be used without competing with the background music.

## PLC and HMI Implementation

This section presents selected screenshots from the PLC ladder logic program developed in Mitsubishi GX Works2 and the interactive HMI designed using GT Designer3.

### 1. PLC Ladder Logic – Mitsubishi GX Works2

This section presents the complete PLC ladder logic program developed using Mitsubishi GX Works2 for the elevator control system. The screenshots document the programmed instructions, data register operations, floor selection, movement control, timers, internal relays, and other supporting control functions.

The ladder logic was designed to manage the elevator's simulated operation, including destination selection, floor positioning, upward and downward movement, and coordination with the HMI.

The following screenshots provide a visual reference of the PLC program and its implementation.

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180140.png
)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180205.png)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180225.png)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180259.png)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180324.png
)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180346.png)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180414.png)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180440.png)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180459.png)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180524.png)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180547.png)

![Elevator PLC Ladder](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/f55356d897d1bc73997617e5c2d907137e1087a0/images/PLC%20Ladder%20Logic%20Screenshots/Screenshot%202026-11-07%20180609.png)

### 2. HMI Design – GT Designer3

The following screenshots showcase the HMI screens and interactive features developed using GT Designer3.

<!-- Insert your GT Designer3 HMI screenshots below -->

![Elevator Base Screen](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/0ba2667b456bef0bce9138285b6b36d780b14826/images/HMI%20Screenshots/Elevator%20Base%20Screen.png)

*Figure 4. Base Screen showing the elevator interior, floor display, and passenger animations.*

![Elevator Control Panel](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/187c5febfcf4af8ab7dc15de35ce0b92b22fd8be/images/HMI%20Screenshots/Elevator%20Control%20Panel.png)

*Figure 5. First Window Screen featuring floor selection, door controls, and alarm functions.*

![Elevator Status Monitor](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/666e5b0cd1f755623152ef93147d88f5968aba3a/images/HMI%20Screenshots/Elevator%20Status%20Monitor.png)

*Figure 6. Second Window Screen displaying elevator position and floor indicators.*

![Fire Alarm Simulation](https://github.com/earljasperendaya/plc-based-elevator-control-system/blob/745a1bec3283f007fb9da25eef8a81114174e99e/images/HMI%20Screenshots/Fire%20Alarm%20Simulation.png)

*Figure 7. Simulated fire incident with passenger animations and sound effects.*

## Testing and Results

The elevator control system was developed and evaluated through computer-based simulation using Mitsubishi GX Works2 and GT Designer3. Testing focused on the functionality of the PLC ladder logic, HMI controls, elevator movement simulation, and interaction between the two software environments.

### Testing Procedures

The following functions were evaluated during development:

- **System Activation:** Checked the Start and Stop controls for enabling and halting elevator operation.
- **Floor Selection:** Tested the ten floor selection buttons and verified that other floor buttons remained locked until the selected destination was reached.
- **Elevator Movement:** Evaluated the use of data registers D0 and D2, together with INC and DEC instructions, to simulate upward and downward movement.
- **Floor Position Display:** Checked the numeric floor display, directional arrows, and floor indicators during simulated movement.
- **Door Operation:** Tested the manual Open and Close controls and their corresponding animations.
- **Status Monitoring:** Checked the elevator's graphical movement and position indicators on the Second Window Screen.
- **Fire Alarm Simulation:** Evaluated the fire alarm activation, passenger panic animations, fire graphic, and alarm response.
- **Audio Functions:** Tested the background music, alarm sounds, and fire sound effect, including the required sound switching procedure.

### Results and Observations

The simulation demonstrated the intended coordination between the PLC ladder logic and the interactive HMI. The elevator's simulated position was controlled through data registers and movement instructions, while the HMI provided visual feedback through floor displays, directional indicators, and graphical animations.

The project also demonstrated the use of interactive HMI features, including manual door controls, passenger animations, fire alarm simulation, and audio effects. Overall, the activity provided practical experience in developing and simulating a PLC-based control system with an interactive HMI.

## Conclusion and Learning Experience

This laboratory project provided an opportunity to strengthen my knowledge of PLC programming and HMI development, particularly using Mitsubishi GX Works2 and GT Designer3. The experience gained from the previous laboratory activity, which focused on PLC instructions, data registers, and mathematical operations, helped me develop the elevator control logic required for this project.

Although the project involved PLC programming, much of the development focused on exploring the creative capabilities of GT Designer3. I learned how to use different HMI functions, import customized images, create animations, and incorporate sound effects to make the interface more interactive and visually engaging. This project also encouraged me to experiment with different design ideas and improve my work beyond the basic requirements of the activity.

Overall, this experience strengthened my interest in industrial automation and HMI development. The knowledge and skills I gained will be useful in future PLC-related projects, including our capstone project, and in my future career in the engineering industry.

## Future Improvements

Although the project demonstrates the basic operation of a simulated elevator control system, several improvements could be considered for future development:

- **Automated Door Operation:** Implement automatic door opening and closing upon reaching the selected floor, with appropriate door timing and safety conditions.
- **Advanced Elevator Scheduling:** Introduce a more advanced floor request system that can manage multiple destination requests and optimize elevator movement.
- **Safety Monitoring:** Incorporate simulated door obstruction detection, overload monitoring, and additional emergency conditions.
- **Improved Emergency Handling:** Enhance the fire alarm response by introducing dedicated emergency operating sequences and clearer system status indications.
- **Enhanced HMI Design:** Further improve the interface through additional animations, clearer status displays, and more detailed monitoring features.
- **Physical Hardware Implementation:** Extend the project by connecting the PLC program to a physical trainer or elevator model to evaluate its operation using actual inputs and outputs.
