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
`sudo apt install locate`<br>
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

# Install the Mosquitto Server
`sudo apt install -y mosquitto` <br> 
`sudo systemctl status mosquitto` <br> 

# Install grafana
`sudo apt-get install -y apt-transport-https` <br> 
`sudo apt-get install -y software-properties-common wget` <br> 
`sudo wget -q -O /usr/share/keyrings/grafana.key https://apt.grafana.com/gpg.key` <br> 
`echo "deb [signed-by=/usr/share/keyrings/grafana.key] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list` <br>
`sudo apt-get update` <br>
`sudo apt-get install grafana-enterprise` <br><br>

`` <br>

`sudo /bin/systemctl daemon-reload` <br>
`sudo /bin/systemctl enable grafana-server` <br>
`sudo /bin/systemctl start grafana-server` <br>
 <br>
`http://<IP-To-Host>:3000  user:admin password:admin` <br>

    
# Install InfluxDB
`sudo apt-get update && sudo apt-get install influxdb`<br>
`sudo service influxdb start`<br>