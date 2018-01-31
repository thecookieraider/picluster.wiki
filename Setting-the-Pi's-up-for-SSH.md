# Ensure you Pi is connected to a network

This is a simple, yet easy mistake to make. If you aren't connected via WiFi or Ethernet you obviously aren't going to able to SSH into the Pi. An issue that we ran into on Rockhurst University's network is that you cannot SSH into a Pi if your device is connected via WiFi and the Pi is connected via Ethernet and vice versa. The only solution to this issue that we have found is to simply have the remote device (the Pi) and the client connected via the same protocol.

# Enable SSH on the Pi

As of the November 2016 release of Raspbian the SSH server is disabled by default. You can enable it through the GUI or through the terminal. We will only go over how to do it through the terminal.

* Run `sudo raspi-config` in the terminal (you should see something like [this](https://gyazo.com/10d1a317af6154eb04e3254accb5a41c). It may take some time for this to come up so be patient)
* Select `Interfacing Options`
* Select `SSH`
* Choose `Yes`
* Follow the prompts and finish by closing the config

# Enhance your Pi's security


