Mein openHAB!

Alles was hier beschrieben wird, dient ausschließlich zu meiner Dokumentation!!!
Dies ist keine öffentliche Anleitung zum Aufsetzen diverser Tools/Software/WhatEver.

Verbesserungsvorschläge sind jederzeit willkommen.

Setup:
# Installing Ubuntu
Minimal Installation at 100GB disk.
Activate/install SSH: <br> 
`sudo apt install openssh-server` <br> 
`sudo systemctl status ssh`
`sudo systemctl enable ssh`
`sudo systemctl start ssh`
`sudo apt install snapd`
`sudo apt install net-tools`

# Upgrade Ubuntu
`sudo apt list --upgradable`

# Installation openHAB
`sudo snap install openhab`

# Install grafana
https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/

# Install the Mosquitto Server
`sudo apt install -y mosquitto`
`sudo systemctl status mosquitto`

    