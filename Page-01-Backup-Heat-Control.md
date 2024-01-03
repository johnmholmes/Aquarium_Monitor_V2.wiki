## Last Edit 3/1/2024

### Overview 

- This unit is a first line of defence in case my DD temperature controller or the heaters attached to it failed. The two heaters both have built in thermostats and I replace them every 3 years. They are set to keep the tank around 25 to 26 degrees Celsius.  

- The backup will be set to come on if the temperature drops to below 24 degrees C and will turn off again at 25 degrees C, It will also send out 2 mqtt messages over WIFI to the Raspberry Pi, 1 will be the display tank temperature, and the other will be whether the backup heater is on or off.

## Current Version

### The current version is backup_heater_v1.

- I have decided to simplify the sketch from the previous ones shown is the early videos.

- I have improved the void loop so that it checks the WIFI and MQTT connections and reconnects if required.

- I have removed the millis() timer function as I had concerns over possible failure to reboot.

- I have also removed the manual over ride as I felt this was not needed or the eeprom section of code.

- I have added the dreaded delay(60000) function to control the timing of the void loop()

## Testing

### Start 1/1/2024

- I will be running this as a test program for the next few months unless any bugs show up in the sketch. These will be documented here if anything happens.

