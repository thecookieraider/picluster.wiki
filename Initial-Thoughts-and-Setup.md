If you have easy access to an external computer that is capable of SSHing into the Pis, then it is highly recommended that you use Raspbian Stretch LITE, which comes without a desktop. This is to encourage use of the terminal and SSH which are fundamental to developing a thorough understanding of Linux. If you do not have easy access to an external computer that is capable of SSHing into the Pis, then by all means download Raspbian Stretch with desktop, get a keyboard, mouse and monitor and treat your Raspberry Pi as a regular PC. I still urge you however to try and limit your use of the desktop GUI and instead use the terminal almost exclusively. **Most things done in the GUI can usually be done in less time and with less steps in the terminal**

**You do initially need a monitor and keyboard to setup SSH since the SSH server is disabled by default. After this point however you don't need any peripherals for your Pi unless you expect there to be network outages thereby not allowing you to SSH into the Pi**

You can find the latest version of both Raspbian Stretch LITE and Raspbian Stretch with Desktop [here](https://www.raspberrypi.org/downloads/raspbian/).

Since Raspberry Pis (at the time) lack internal storage, it is mandatory that you have an sd card with a compatible OS imaging on it. There are plenty of [guides](https://www.raspberrypi.org/documentation/installation/installing-images/) out there on this, so this wiki will not cover this step.

After imaging our 3 micro sd cards with Raspbian Stretch we simply popped them into our Pis, hooked up our peripherals and moved onto the next step: updating the Pi's packages.

To update your Pi's software to the latest versions, simply run the following command in the terminal: `sudo apt-update && sudo apt-upgrade`. If you are prompted for a password, enter in `raspbian`. These updates will take some time, so be patient. After you have finished upgrading, you can move on to the next crucial step: [enabling and securing your SSH server](https://github.com/thecookieraider/picluster/wiki/Setting-the-Pi's-up-for-SSH)
