Wildfires are a seasonal problem typically faced during summer. Whether natural or man-made, forest fires have dramatic consequences, not only because of the loss of vegetation, but also due to the economic and social impact on the population living in the affected areas. During a wildfire, those involved in extinguishing the flames need real-time information about the status and evolution of the fire.

In order to contribute to solving this issue, the Communications Engineering Group at IDeTIC-ULPGC developed a lightweight surveillance system to monitor and gather useful information about wildfires. This project aimed to develop an alternative communication system for this monitoring platform based on the SX1272 LoRa module. This module operates at 868 MHz, a frequency that is severely affected by vegetation and rugged orography. Therefore, the idea of the project was to lower the operating frequency to the VHF band, as lower frequencies are less affected by such environments.

The positive aspects that LoRa offers are:
- Long-distance communications under free space conditions.
- Low power consumption.
- Robustness.

By combining these characteristics with propagation conditions of VHF, which are better compared to 868 MHz in rural environments, the communication system is expected to be improved drastically.

A basic block diagram of the system as a whole is shown below:

![basic_blockdiagram](https://github.com/user-attachments/assets/c2b7e08a-9ee1-41c9-83a7-e5f49294c3df)

*Figure 1. Basic block diagram of the VHF-based wildfire communication 

system.*

Three elements are shown in the picture above:
- **Antenna**: device used to transmit and receive electromagnetic waves.  
- **VHF Header**: electronic circuit that transforms the signals it receives.  
- **SX1271 module**: communication circuit that generates the signals to be transmitted, and recovers the information from the signal received.


