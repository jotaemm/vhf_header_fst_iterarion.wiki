Wildfires are a seasonal problem typically faced during summer. Whether natural or man-made, forest fires have dramatic consequences, not only because of the loss of vegetation, but also due to the economic and social impact on the population living in the affected areas. During a wildfire, those involved in extinguishing the flames need real-time information about the status and evolution of the fire.

In order to contribute to solve this issue, the Communications Engineering Group at IDeTIC-ULPGC developed a lightweigh surveillance system to monitor and gather useful information about the wildfire. This project aimed to develop an alternative communication system to this monitoring system based on the SX1272 LoRa module. This module operates at 868 MHz, a frequency that is severely affected by vegetation and rugged orography. Therefore, the idea of the project was to lower the operating frequency to the VHF band, as lower frequencies are less affected by such environments.

The positive aspects that LoRa offer are:
- Long-distance communications under free space conditions.
- Low power consumption.
- Robustness.

By combining these characteristics with propagation conditions of VHF, which are better compared to 868 MHz at rural environments, the communication system is expected to be improved drastically. A basic block diagram of the system as a whole is shown below:
<img width="3143" height="1271" alt="basic_block_diagram" src="https://github.com/user-attachments/assets/d1b7f306-e97f-481a-b9d0-1321fad8e898" />
Three elements are shown in the picture above:
- Antenna: device used to transmit and receive electromagnetic waves.
- VHF Header: electronic circuit that transforms the signals it receives.
- SX1271 module: communication circuit that generates the signals to be transmitted, and recover the information from the signal received.


