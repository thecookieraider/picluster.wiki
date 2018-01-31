All three Pi's in the cluster are running the (at the time) latest version of Raspbian Stretch (4.9) with desktop. Realistically the Pi's should be running Raspbian Stretch LITE which comes without a desktop and thereby limits the user to using only the terminal. The reason this is beneficial is because most of the work done in linux should be done through the terminal. It is a good learning experience and you can accomplish far more with less work in the terminal than you ever could using the desktop GUI. Not only that, but our team made no use of the GUI past the initial setup stage of connecting to the internet, which can also be done through the terminal.

You can find the latest version of both Raspbian Stretch LITE and Raspbian Stretch with Desktop [here](https://www.raspberrypi.org/downloads/raspbian/).

Since Raspberry Pi's (at the time) lacks internal storage, it is mandatory that you have an sd card with a compatible OS imaging on it. There are plenty of [guides](https://www.raspberrypi.org/documentation/installation/installing-images/) out there on this, so this wiki will not cover this step.

After imaging our 3 micro sd cards with Raspbian Stretch we simply popped them into our Pi's and moved onto the next step: setting up SSH.

