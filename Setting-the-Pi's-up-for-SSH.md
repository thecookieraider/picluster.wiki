# Ensure you Pi is connected to a network

This is a simple, yet easy mistake to make. If you aren't connected via WiFi or Ethernet you obviously aren't going to able to SSH into the Pi. An issue that we ran into on Rockhurst University's network is that you cannot SSH into a Pi if your device is connected via WiFi and the Pi is connected via Ethernet and vice versa. The only solution to this issue that we have found is to simply have the remote device (the Pi) and the client connected via the same protocol.

# Enable SSH on the Pi

As of the November 2016 release of Raspbian the SSH server is disabled by default. You can enable it through the GUI or through the terminal. We will only go over how to do it through the terminal.

* Run `sudo raspi-config` in the terminal (you should see something like [this](https://gyazo.com/10d1a317af6154eb04e3254accb5a41c). It may take some time for this to come up so be patient)
* Select `Interfacing Options`
* Select `SSH`
* Choose `Yes`
* Follow the prompts and finish by closing the config

While you're in the terminal and your fingers are warm, go ahead and type in `ifconfig | grep "inet"` and take note of the very first ip address on the first line returned. This is your Pi's ipv4 address and you need it in order to SSH into the Pi.

You can now SSH into your Pi through the terminal on a Mac/Linux machine or through a program such as PuTTY on Windows. Use the ip address that you just acquired as the host name and make sure you are attempting to SSH over port 22. If all goes well, you should be greeted with prompt asking for a username. Enter `pi` and for the password enter in `raspbian`. `raspbian` is the default admin password for Raspbian and it **most likely will differ if you are using a different Linux distro**.

You should now be at the command prompt, ready to go. 

# Enhance your Pis' SSH Security

Your pi in its default state is extremely vulnerable to hacking attempts from anyone with an internet connection. Leaving your pi with its default password and no extra precautions in place is just asking for trouble.

**Securing your Pi's SSH server does just that: it secures the SSH server. If someone can still get to your Pi physically, these precautions are made mute**

Shortly I will detail two methods to bulletproof your Pi's ssh server, but first we need to change the port that your Pi's SSH server listens on. The default port 22 allows for anyone with the Pi's ip to attempt a brute force hack. While changing the port doesn't provide much extra security, it does cut down the amount of brute force attempts by hackers by quite a bit (if you're curious about how often your Pi experiences a brute force hack, check your /var/log/auth.log after a couple of days and see all the failed attempts at logging into your Pi from computers that aren't even in the same state as you).

To change your Pi's SSH port:

* Run `sudo nano /etc/sshd_config' to bring up the SSH config file in the nano editor
* Navigate down to the line that has `# Port 22` on it
* Change the 22 to any port that you want, as long as it is above 1024 and is not one of the ports listed [here](http://www.iana.org/assignments/port-numbers)

* Save your changes by pressing CTRL+O and exit by pressing CTRL+X
* Restart the SSH server by running `sudo service ssh restart`

And that's it!

There are a couple of things you can do in order to secure your Pi and protect it from unwanted guests. You can do this one of two ways:

* Rely on password based authentication
* Rely on key based authentication

## Relying on password based authentication

If you rely on your password to guard against intruders you'll need to change it from the default password pronto. Simply run `passwd` in the terminal and follow the steps to set your new password. Make it a good one.

After changing your password, install Fail2ban. This is a program that examines your Pi's log files and checks them for suspicious activity. It stops login attempts from suspicious IP addresses and from addresses that have failed to login too many times on one too many occasions.

To install Fail2ban, simply run the following command

`sudo apt-get install fail2ban`

Then you need to copy the newly generated `jail.conf` found in the newly generated `/etc/fail2ban` folder to `jail.local`. You can do this using the following command: `sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`

The default settings for Fail2Ban are reasonable, but if you want to change how many login attempts someone gets before they are banned or how long someone is banned from SSHing after failing the set amount of times, you can take a look at `/etc/fail2ban/jail.local` by doing `sudo nano /etc/fail2ban/jail.local` and scrolling down to the line with only `[ssh]` on it. Below this line are the settings that Fail2Ban has in place for the ssh server. If you want to adjust ban time, add a new line below `maxretry` with `bantime = [ban time in seconds]`. Save the file and exit nano when finished (CTRL+O and then CTRL+X).

## Rely on key based authentication

Relying on the RSA key exchange is many times more secure than password based authentication. Simply put, this key exchange requires that the client has a randomly generated private key and that the remote server (the Pi in this case) has a randomly generated public key that is mathematically tied to the private key. The Pi knows an authorized user if it has a public key that goes with the private key of the user. It is important to realize that the public key is not the important component in this system: the private key is. If the private key is exposed, your Pi's SSH server is exposed. It is actually impossible to reverse engineer a private key from a public key or to guess and check a private key, so the only way that this authentication method is broken is through the private key being made public to malicious individuals.

**If you intend to SSH into the Pi from multiple devices, you will need to perform steps 1, 2, 3, 5 and 7 for every device. This extra work is the main detractor from this method of authentication, but if you're serious about securing  your Pi's SSH server, it is well worth it**

To enable RSA encryption on your Pi, perform the following:

1. Generate a private-public key pair using verified software. For Windows I recommend PuTTYGen.
2. Take the private key and save it someone on your device that you intend to use to SSH into the Pi. Keep it safe
3. Save you public key as well. This isn't as important, so don't worry about keeping it safe.
4. SSH into your pi and run the following command `sudo mkdir $HOME/.ssh && sudo touch $HOME/.ssh/authorized_keys`
5. Run `nano $HOME/.ssh/authorized_keys` and paste your public key into this file. Save and exit the file.
6. Now run `nano /etc/ssh/sshd_config` and find the lines `ChallengeResponseAuthentication`, `PasswordAuthenticaion` and `UsePAM` and set values to `no`
7. Restart the ssh server by performing `sudo service ssh restart`

And you're done! To use your newly enabled RSA exchange on Windows with PuTTY, go to Connection->SSH->Auth and go to `Private key file for authentication`. Hit `Browse...` and find your private key. For MacOS, refer to [this](https://support.rackspace.com/how-to/logging-in-with-an-ssh-private-key-on-linuxmac/)

**For our cluster we chose to go with RSA encryption.**
