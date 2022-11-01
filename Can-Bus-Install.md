Set baud and txqueuelen 

`sudo nano /etc/network/interfaces.d/can0`

`auto can0`  
`iface can0 can static`  
    `bitrate 500000`  
    `up ifconfig $IFACE txqueuelen 1024`  
    `pre-up ip link set can0 type can bitrate 500000`  
    `pre-up ip link set can0 txqueuelen 1024`  

CTRL- X then Y to save

`sudo reboot`

1. Add USB power jumper to EBB board
2. Press and hold 
