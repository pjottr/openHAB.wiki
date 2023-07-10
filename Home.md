Mein openHAB!

Alles was hier beschrieben wird, dient ausschließlich zu meiner Dokumentation!!!
Dies ist keine öffentliche Anleitung zum Aufsetzen diverser Tools/Software/WhatEver.

Verbesserungsvorschläge sind jederzeit willkommen.

Setup:
# Installing Ubuntu
Minimal Installation at 100GB disk. <br> 
Activate/install SSH: <br> 
`sudo apt install openssh-server` <br> 
`sudo systemctl status ssh` <br> 
`sudo systemctl enable ssh` <br> 
`sudo systemctl start ssh` <br> 
`sudo apt autoremove` <br> 
`sudo apt install snapd` <br> 
`sudo apt install net-tools` <br> 

# Upgrade Ubuntu
`sudo apt list --upgradable` <br> 
`sudo apt update && sudo apt upgrade -y` <br> 
`sudo reboot` <br> 
`sudo ufw allow 1022/tcp` <br> 
`sudo do-release-upgrade -d` <br> 


# Installation openHAB
`sudo snap install openhab` <br> 

# Install grafana
https://grafana.com/docs/grafana/latest/setup-grafana/installation/debian/

# Install the Mosquitto Server
`sudo apt install -y mosquitto` <br> 
`sudo systemctl status mosquitto` <br> 

    