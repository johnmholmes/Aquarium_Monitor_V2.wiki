## Last edited 4/1/2024

This page will be used to detail software based on the Raspberry Pi 4 I used in the videos. Some items I have stopped using but have left them here in case someone is interested in possibly using them.

### Node Red

- Node Red is a powerful tool and is freely available for the Raspberry Pi it makes programming it easier and I will cover this in this repository.

Once the Raspberry Pi for is setup for the first time we can use the following lines of code to get the latest version of Node Red.

You need to open the command line and copy and paste the following.

    bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)

Follow the on screen prompts I answered yes.

- You then need to copy and paste the following to start Node Red on Boot Up of the Raspberry Pi 4.

    sudo systemctl enable nodered.service

- More details can be seen in this video I made https://youtu.be/31TqqJM__X4

-----


###  Crontab

This method is no longer used.

- To edit the cron we need to go into a terminal window and type " crontab - e" and press enter and then scroll down to the bottom off the page and add the program we want the the Raspberry Pi to run a at certain times.

- Here is the website I would recomend to work out what the schedule that you require.

[https://crontab.guru/#0_*_*_*_*](https://crontab.guru/#*_*_*_*_*)

- I also show this in video 14 on the Youtube channel.

https://www.youtube.com/watch?v=uB7GCXPVRgE

----

### 1 Wire

This method is no longer used.

- This was planned to be used for the DS18B20 temperature sensors and requires to be configure from within the Raspberry Pi preferences.

After that the Pi will require a restart for this to work with the sensors be connected to GPIO 4 Pin 7

- For the ESP32 side of thing See https://github.com/PaulStoffregen/OneWire for more details on OneWire.h

- Issues found with this setup after some trials I have decided to not go down this path this is explained in video number 16 after advise from other members on the Node Red forum.

https://discourse.nodered.org/t/ds18b20-80deg-readings-can-it-be-filter-out-in-node-red/80429

----

