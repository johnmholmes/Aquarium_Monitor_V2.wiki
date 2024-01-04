## Last Edited 4/1/2024

### Node Red

Node Red is a powerful tool and is freely available for the Raspberry Pi it makes programming it easier and I will cover this in this repository.

Once the Raspberry Pi for is setup for the first time we can use the following lines of code to get the latest version of Node Red.

You need to open the command line and copy and paste the following.

    bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)

Follow the on screen prompts I answered yes.

You then need to copy and paste the following to start Node Red on Boot Up of the Raspberry Pi 4.

    sudo systemctl enable nodered.service

More details can be seen in this video I made https://youtu.be/31TqqJM__X4

-----