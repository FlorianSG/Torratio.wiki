Setting up **Torratio** on your system is easy!

You just need a supported version of **Python 3**, along with **pip**, on any operating system (**Windows**, **macOS**, **Linux**, **BSDs**...).


# Just keep it simple

## Installing Python 3

If you don't have **Python 3**, go to <https://wiki.python.org/moin/BeginnersGuide/Download> and follow the instructions for your operating system. If you are on **Linux**, chances are you already have it! Otherwise, refer to your distribution's documentation to install or update **Python 3** and **pip**.


## Installing Torratio

Open a terminal:
- On **Windows**, both *Command Prompt*, *PowerShell* and *Terminal* are fine. You must run it with privileges (right-click > *Run as Administrator*).
- On **macOS**, search for "Terminal" in the *Launchpad*.

On the terminal, type:
- On **Windows**: `py -m pip install https://github.com/FlorianSG/Torratio/archive/refs/heads/main.tar.gz`.
- On **macOS** or **Linux**: `sudo python3 -m pip install https://github.com/FlorianSG/Torratio/archive/refs/heads/main.tar.gz`.

You're done here!
Go check the configuration of your BitTorrent client in [wiki/Setting-Up][1].


# For the Nerds

## Running as a Daemon/Service

### On Linux

#### Setup

Enter the following commands:

```sh
sudo useradd -r -M -d /nonexistent -s /sbin/nologin torratio
sudo touch /var/log/torratio.log
sudo chown torratio /var/log/torratio.log
sudo nano /etc/systemd/system/torratio.service
```

Copy-paste the following service unit definition:

```
[Unit]
Description=Torratio Torrent Tracker Ratio Proxy Daemon
After=network.target

[Service]
User=torratio
Type=simple
ExecStart=torratio --log-filename /var/log/torratio.log
ExecStop=kill -s INT $MAINPID
Restart=on-failure
TimeoutStopSec=10

[Install]
WantedBy=multi-user.target
```

Save (`ctrl-o`) and exit (`ctrl-x`).

Then:

```sh
sudo systemctl enable torratio.service
sudo systemctl start torratio.service
```

Done!


#### Cleanup

Enter the following commands:

```sh
sudo systemctl stop torratio.service
sudo systemctl disable torratio.service
sudo rm -f /etc/systemd/system/torratio.service
sudo rm -f /var/log/torratio.log
sudo userdel -r torratio
```

Done!

[1]: https://github.com/FlorianSG/Torratio/wiki/Setting-Up