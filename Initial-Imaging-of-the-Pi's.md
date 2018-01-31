All three Pi's in the cluster are running the (at the time) latest version of Raspbian Stretch (4.9) with desktop. 

If you have easy access to an external computer that is capable of SSHing into the Pi's, then it is highly recommended that you use Raspbian Stretch LITE, which comes without a desktop. This is to encourage use of the terminal and SSH which are fundamental to developing a thorough understanding of Linux. If you do not have easy access to an external computer that is capable of SSHing into the Pi's, then by all means download Raspbian Stretch with desktop, get a keyboard, mouse and monitor and treat your Raspberry Pi as a regular PC. I still urge you however to try and limit your use of the desktop GUI and instead use the terminal almost exclusively. **Most things done in the GUI can usually be done in less time and with less steps in the terminal**



You can find the latest version of both Raspbian Stretch LITE and Raspbian Stretch with Desktop [here](https://www.raspberrypi.org/downloads/raspbian/).

Since Raspberry Pi's (at the time) lacks internal storage, it is mandatory that you have an sd card with a compatible OS imaging on it. There are plenty of [guides](https://www.raspberrypi.org/documentation/installation/installing-images/) out there on this, so this wiki will not cover this step.

After imaging our 3 micro sd cards with Raspbian Stretch we simply popped them into our Pi's and moved onto the next step: setting up SSH.

