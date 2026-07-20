# Home Wireless Router

## LAN Configuration

IP Address: 192.168.0.1

Subnet Mask:255.255.255.0

DHCP Pool: from 192.168.0.100 to 192.168.0.149

## Wireless Configuration

1- SSID:IotChaz4G

Security: WPA2

Encryption:AES

2- SSID:IotChaz5G1

Security: WPA2

Encryption: AES

3- SSID:IotChaz5G2

Security: WPA2

Encryption: AES

 
Guest Networks

1- SSID:ChazGuest4G

Security: WPA2

Encryption:AES

2- SSID:ChazGuest5G1

Security: WPA2

Encryption:AES

---

# ISP Router

Configure Interface G0/0

CLI Commands: 
en / 
config terminal/ 
int gigabitethernet 0/0 
ip address 10.1.1.1 255.255.255.0 /
no shutdown
exit


Configure Interface G0/1

CLI Commands: en / 
config terminal
int gigabitethernet 0/1
ip address 10.1.2.1 255.255.255.0
no shutdown
exit


---

Registration Server

Then

IoT Server

Then

IoT Devices