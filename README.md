# sACN to zigbee

> [!Caution]
> This document is a work in progress, existing to document the setup as best it can and is published even in an incomplete state. Do not rely on this documentation.

## Prologue

When exploring a solution for inexpensive but flexible non-dim solutions at a small theatre I work at, I settled on a solution involving using zigbee outlets for their inexpensive yet 15A ETL-Listed options.

Pros:

- inexpensive
- portable

Cons:

- Wireless

I settled on zigbee over z-wave as I was looking for something that may be able to function a bit more in real-time while also working with the radio frequency in the area. Z-wave *may* be sufficient as well, but it was not tested.

## Contents

- [sACN to zigbee](#sacn-to-zigbee)
  - [Prologue](#prologue)
  - [Contents](#contents)
  - [Requirements](#requirements)
    - [Hardware](#hardware)
    - [Software](#software)
  - [zigbee installation](#zigbee-installation)
    - [Install Mosquitto on the computer](#install-mosquitto-on-the-computer)
    - [Install zigbee2MQTT](#install-zigbee2mqtt)
    - [configure zigbee](#configure-zigbee)
  - [ola installation](#ola-installation)
    - [get ola starting](#get-ola-starting)
  - [Map ola to zigbee](#map-ola-to-zigbee)
  - [Setting up systemd for recovering on reboots](#setting-up-systemd-for-recovering-on-reboots)
    - [unit files tldr](#unit-files-tldr)
    - [Making sure zigbee2mqtt boots with the zigbee controller](#making-sure-zigbee2mqtt-boots-with-the-zigbee-controller)
    - [olad and ola\_trigger](#olad-and-ola_trigger)
  - [Credits](#credits)

## Requirements

### Hardware

- A computer with storage, in this case we used a Raspberry Pi 4 because it was laying around
- A zigbee2mqtt compatiable controller.

> [!Tip]
> Whichever computer is chosen, it must support a strong network signal, either wifi or ethernet. For sACN, ethernet is **heavily preferred**, but as shown later, sACN is not the only requirement, it is simply what this documents.

### Software

- [Open Lighting Architecture](https://www.openlighting.org)
- [Zigbee2MQTT](https://www.zigbee2mqtt.io/)
  - [Mosquitto](https://www.mosquitto.org/download/)

That's it.

## zigbee installation

### Install Mosquitto on the computer

```sh
sudo apt install mosquitto mosquitto-clients
```

see [zigbee2mqtt prerequisites](https://www.zigbee2mqtt.io/guide/getting-started/#prerequisites)

### Install zigbee2MQTT

<https://www.zigbee2mqtt.io/guide/installation/01_linux.html#installing>

```sh
sudo apt-get install -y curl
sudo curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs git make g++ gcc libsystemd-dev
sudo corepack enable

# Verify that the correct Node.js version has been installed
node --version  # Should output V20.x, V22.X
```

```sh
# Create a directory for zigbee2mqtt and set your user as owner of it
sudo mkdir /opt/zigbee2mqtt
sudo chown -R ${USER}: /opt/zigbee2mqtt

# Clone Zigbee2MQTT repository
git clone --depth 1 https://github.com/Koenkk/zigbee2mqtt.git /opt/zigbee2mqtt

# Install dependencies (as user "pi")
cd /opt/zigbee2mqtt
pnpm install --frozen-lockfile

```

Start zigbee once:

```sh
cd /opt/zigbee2mqtt
pnpm start
```

### configure zigbee

All configuration for zigbee2mqtt takes place on the webdashboard, by default at <http://0.0.0.0:8080>.

## ola installation

on raspberry pi ola is packaged with `ola` in the default repositories.

### get ola starting

ola can be configured at <http://0.0.0.0:9090>. You will need to configure at least one universe with at least one input

## Map ola to zigbee

ola has something known as [DMX Triggers](https://www.openlighting.org/ola/advanced-topics/ola-dmx-trigger/) which allow triggering a command line via an input from a DMX signal.

See [ola.conf](./ola.conf) for the example configuration.

This configuration sends a zigbee signal to set specific labeled network members to on or off depending on the sACN signal for their associated address.

## Setting up systemd for recovering on reboots

### unit files tldr

```sh
[Unit]
Description=zigbee2mqtt
After=network.target
Before=olad.service

[Service]
Environment=NODE_ENV=production
Type=notify
ExecStart=/usr/bin/node index.js
WorkingDirectory=/opt/zigbee2mqtt
StandardOutput=inherit
StandardError=inherit
WatchdogSec=10s
Restart=always
RestartSec=10s
User=mpl

[Install]
WantedBy=multi-user.target
```

```sh
# Start Zigbee2MQTT
sudo systemctl start zigbee2mqtt

# Show status
systemctl status zigbee2mqtt.service

# enable the service to run at boot
sudo systemctl enable zigbee2mqtt.service
```

### Making sure zigbee2mqtt boots with the zigbee controller

We planned to leave this raspberry pi at a theatre for an extended period of time. If it doesn't work properly, or cannot properly recover from a reboot, then it wasn't going to work for us. We set up all of the applications to use systemd unit files in order to properly define our dependencies and boot order.

Zigbee2MQTT needs exclusive ownership of the tty device for the zigbee controller. In our testing, OLA loved to open that file and not hand it over to Zigbee2MQTT despite how many times we'd stop OLA or disable all of the OLA plugins aside from sACN. To get around this, we simply added to the unit file for olad: `After=zigbee2mqtt.service`. This solved our issues and now zigbee2MQTT boots successfully every single time.

### olad and ola_trigger

OLA runs with a daemon named `olad`. This daemon needs to be running before we can register our `ola_trigger` to watch.

## Credits

I wouldn't have realised how absolutely absurdly easy this was if not for <https://github.com/gobo-ws/ola-trigger-hue-dmx>.

The main reason for this repo is to serve as recovery documentation for if/when our raspberry pi dies.
