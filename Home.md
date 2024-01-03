# Basic Overview

###  Aquarium Monitor V2: The Raspberry Pi 4 4GB 

- Next Generation of My Marine Tank Monitor

In this project, I will document my progress in designing and implementing the next generation of my marine tank monitor / controller using the Raspberry Pi 4 with 4GB of RAM. This documentation will serve as a future reference, allowing me to easily revisit and make any necessary changes to the system. Moreover, I am sharing this journey with others, enabling them to embark on similar endeavours.

- Please beware I may well change my approach to this project but will leave the original files here for future reference.

 -----

### Why I Am Making V2

The earlier version of the monitor had all components hardwired into the Raspberry Pi 4, posing challenges for maintenance and implementing design enhancements. Regrettably, during my vacation, a lightning strike occurred, rendering the Raspberry Pi inoperable. Simultaneously, the old PC power supply I was utilizing also malfunctioned, resulting in a loss of external connectivity. Consequently, I made the decision to develop a new and improved iteration (V2) that would possess enhanced durability and ease of maintenance, thereby ensuring the continuous functionality of the monitor in the future.

 ------

### Controller Requirements

- The primary objective of this project is to establish worldwide accessibility for monitoring selected items.

- The system's design will encompass the monitoring of temperatures in the display tank, sump tank, and room. This data will be presented through a Node Red GUI.

- To achieve heightened monitoring and safety protocols, an additional microcontroller (ESP32) will be employed. This microcontroller will oversee the display tank and activate an emergency heater set to a lower temperature (e.g., 24 degrees Celsius) than the standard tank temperature of 25 degrees Celsius.

- Furthermore, the project will feature an auto top-off (ATO) system for the sump. This system will integrate optical infrared sensors and a Tunzi pump situated within a 25-liter barrel adjacent to the sump. An ESP32 will oversee both the sump and ATO barrel, relaying the collected data to the Raspberry Pi via MQTT, which will then be displayed on a Node Red Dashboard. The pump will be programmed to operate for a specific duration, necessitating only one sensor in the sump.

- Additionally, the system will incorporate water level monitoring for the display tank to prevent overflow incidents. This functionality will empower the system to temporarily halt one of the return pumps, ensuring the water level remains within safe parameters. Control of this function will be assigned to an ESP32, equipped with a single optical infrared sensor.

- Lastly, the project will involve the monitoring of the skimmer overflow container, automatically ceasing the supply to the skimmer when required.

- Subsequent components will be incorporated as the project progresses.

-----

### ESP32

- When working with ESP32 please be wear they are 3.3 volt logic devise so you must ensure you do not try to input 5 volts into the input pins. and also you will need 3 volt logic relays for these projects. the common 5 volt ones will not trigger with the 3.3 volts I have found.

-----