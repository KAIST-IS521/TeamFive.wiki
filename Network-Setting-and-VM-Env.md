# VM
* 8 NIC
* Quad Core CPU
* 4GB RAM
* 16GB Disk

# Network
Each team have it's own private network.
* Team1 : 10.0.1.0/24
* Team2 : 10.0.2.0/24
* Team3 : 10.0.3.0/24
* Team4 : 10.0.4.0/24
* Team5 : 10.0.5.0/24

## Network Router Address
* Team1 : 10.0.1.1
* Team2 : 10.0.2.1
* Team3 : 10.0.3.1
* Team4 : 10.0.4.1
* Team5 : 10.0.5.1

## Local DNS Address
* Team1 : 10.0.1.42
* Team2 : 10.0.2.42
* Team3 : 10.0.3.42
* Team4 : 10.0.4.42
* Team5 : 10.0.5.42

## Service Address
10.0.TeamNumber.100+ServiceID

# SSH
* 143.248.37.212
* Port Number
  * Team1 : 10000
  * Team2 : 20000
  * Team3 : 30000
  * Team4 : 40000
  * Team5 : 50000

## You should not change settings for eth0.

# Docker
Install all the sevices to the server using docker. Attach single eth card to single docker container(recommended)
Each ethernet card already have IP.

# Sudo
You'll not get sudo access during CTF. You get sudo access during setup phase.