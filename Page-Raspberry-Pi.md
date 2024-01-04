## Last edited 4/1/2024

This page will be used to detail software based on the Raspberry Pi 4 I use.


###  Crontab

- To edit the cron we need to go into a terminal window and type " crontab - e" and press enter and then scroll down to the bottom off the page and add the program we want the the Raspberry Pi to run a at certain times.

- Here is the website I would recomend to work out what the schedule that you require.

[https://crontab.guru/#0_*_*_*_*](https://crontab.guru/#*_*_*_*_*)

- I also show this in video 14 on the Youtube channel.

https://www.youtube.com/watch?v=uB7GCXPVRgE

----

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