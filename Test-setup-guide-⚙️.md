# Test setup
![test_setup](https://github.com/user-attachments/assets/c303ac64-93dd-44a6-8190-ab1f5ed1d01e)

## Logins for Master Thesis - testbed changed - mikrotiks and attenuator at the rrh side
* **attenuator** (webapp)
  - login: `admin`
  - pass: `admin`
  - ip: `10.29.4.194`
* **Mikrotik MNG** (WinBox)
  - login: `admin`
  - pass: `kti`
  - ip: `10.29.4.129`
* **Mikrotik 5G** (WinBox)
  - login: `admin`
  - pass: `kti`
  - ip: `10.29.4.121`
  - packet sniffer 
![image](https://github.com/user-attachments/assets/8d43b382-fbb7-4a98-98db-bd29ea3b400f)

* **Amarisoft Classic** (ssh)
  - login: `root`
  - pass: `toor`
  - ip: `10.29.4.197`
* **Lenovo - lidar consumer** (ssh/ultra vnc)
  - login: `lenovo`
  - pass (ssh): `husarion`
  - pass (vnc): `kti`
  - ip management: `10.29.4.196`

enp92s0 - internal if | 
enx74da38d933e7 - management if |
enx74da38d9318d - mirror if

* **Ouster LIDAR** (webapp)
  - Po włączeniu serwera proxy w przeglądarce na 10.29.4.129 port 8080, można bezpośrednio łączyć się z adresem 10.15.20.10. Przykładowa konfiguracja na Firefoxa: 
![image](https://github.com/user-attachments/assets/f15dff0c-c631-434a-b578-8bdb69a9eef0)


## [OLD] Logins for Master Thesis - the diagram is not fully the same
* **attenuator** (webapp)
  - login: `admin`
  - pass: `admin`
  - ip: `10.29.4.194`
* **Siemens SC** (webapp)
  - login: `kti`
  - pass: `@Dmin1234`
  - ip: `10.29.4.195`
* **Siemens MUM** (webapp)
  - login: `admin`
  - pass: `@Dmin1234`
  - access via rpi
  - ip: `10.15.20.99`
* **Amarisoft Classic** (ssh)
  - login: `root`
  - pass: `toor`
  - ip: `10.29.4.193`
* **Raspberry PI (rPI) - lidar/mum management** (ssh/tiger vnc)
We cannot connect MUM to mikrotik because there would be hazard, unambiguity which route should the traffic go.
  - login: `kti2`
  - pass: `kti`
  - ip: `10.29.4.196`
  - ip: `10.15.20.184`
* **Lenovo - lidar consumer** (ssh/ultra vnc)
  - login: `lenovo`
  - pass: `husarion`
  - ip: `10.29.4.197`
  - ip: `10.15.20.238`
* **Ouster LIDAR** (webapp)
  - ip: `10.15.20.220` (z MUM dhcp)
## [OLD] Logins
* **attenuator** (webapp)
  - login: `admin`
  - pass: `admin`
  - ip: `10.29.4.194`
* **Siemens SC** (webapp)
  - login: `kti`
  - pass: `@Dmin1234`
  - ip: `10.29.4.195`
* **Siemens MUM** (webapp)
  - login: `admin`
  - pass: `@Dmin1234`
* **Amarisoft Classic** (ssh)
  - login: `root`
  - pass: `toor`
  - ip: `10.29.4.193`
* **Raspberry PI (rPI) 1 - iperf client** (ssh/vnc)
  - login: `kti`
  - pass: `kti`
  - ip: `10.29.4.196`
* **Raspberry PI (rPI) 2 - iperf server** (ssh/vnc)
  - login: `kti2`
  - pass: `kti`
  - ip: `10.29.4.197`

## Technical aspects
### Port forwarding
Because of the address translation on Amarisoft Classic there was a need to set port forwarding. Thanks to this Siemens SC can commnicate with the other Siemens (MUM) through sending data to Amarisoft Classic on specific port. The command that makes it possible was executed on Amarisoft Classic and looks like below:

`iptables -t nat -A PREROUTING -d 10.29.4.197/32 -p udp -m udp --dport 4789 -j DNAT --to-destination 192.168.2.2:4789`

## Starting the setup
1. Check if attenuator has good configuration (eg. attenuation: -10 db, frequency: 3950 MHz)
2. Everything is connected to power suply.
3. Power everything up.
4. Ping between rPI 1 and rPI 2 through test network via VxLAN (10.15.20.0/24).

## Troubleshooting
* If there is no ping between rPI 1 and rPI 2 through test network then check if Siemens MUM has got an IP address from Amarisoft (5G net.):
  - login to Siemens MUM webapp,
  - Information -> Mobile,
  - there should be ip address,
  - in Signal recording (or something like that) page there should be graph with signal strength above -110 dB (when connected).

* If there is no assigned address on Siemens MUM:
  - login through ssh to Amarisoft Classic,
  - check 5G service: `systemctl status lte`,
  - when not working restart: `systemctl restart lte`,
  - check if address was assigned (it can take some time).

* If there is no connection MUM - Amari (pings also not working): 
<br>_(I don't know what was the cause and what was the solution. Below I have tried to gather whole informations and hints.)_
  - ensure that enb config has PG metadata,
  - you can sudo stop lte (also you can restart amari),
  - wait until MUM forgets ip (or restart),
  - restart MUM,
  - check if MUM has not ip,
  - (lte service stopped) turn on lte service,
  - ping from rPI and check tcpdump if there is vxlan stream, maybe arp requests,
  - maybe port forwarding has been dropped.
<br><br>One more option is to try remove port forwarding and check the vxlan stream. Then add it again.
<br> Siemens still don't ping themselves so probably looking at it while troubleshooting is meaningless.

## Observe 5G service on Amarisoft Classic
* To observe what is going on in the `lte service` you can go into lte console through `screen -x lte`. When you type `ue` you will see list of UE's.
* To exit `screen` click `CTRL + a + d`.
* To move between tabs in lte console use `CTRL + a + n/p`. "n" like "next" and "p" like previous.
* To check the data going through Amarisoft use `tcpdump -ni [interface] port [port / eg. 4789 (vxlan port)]`.

## Notes
* If we want to change ip addressing we can choose from the range [100;200] BUT we are urged to do it through asking mrs Hoeft to do so. He will change it in Mikrotik's DHCP. We MUST NOT do it by ourselves on devices. 

## VPN connection
* [Setting up VPN on Windows 10/11](https://support.microsoft.com/en-us/windows/connect-to-a-vpn-in-windows-3d29aeb1-f497-f6b7-7633-115722c1009c)
* For Linux you need to find tutorial by yourself.

# Adding VPN
The key options are:
1. server name / ip: `153.19.55.123`,
2. protocol: `sstp`,
3. login and password from the mail.

# Adding certificate
You also need to have special certificate to establish connection. It can be found in `utils/cert_export_cert_ca.crt` in this project. 

On Windows you need to: 
1. run it by clicking it,
2. choose `install certificate` (or something like that),
3. next `local computer`
4. (very important) it needs to be installed in `trusted root certification authorities` store, so you need to pick it from list - not choosing the automatic option,
5. finish installation.

On Linux:
1. (SSTP VPN on Linux)[https://operavps.com/docs/connect-to-sstp-vpn/],
2. you need to go into settings of just created VPN,
3. go to `Identity` tab and click `Advanced` (you may need to expand window size),
4. under `SSL Tunnel` section, in `CA Certificate` add certificate that I mentioned above, 
5. apply all the changes.

# Accessing Internet while connected to VPN
**Windows:**
[Tutorial: How to Access the Internet While Using VPN on Windows](https://www.youtube.com/watch?v=S5XCOS-il3c)

**Linux:**
1. go to VPN settings,
2. `IPv4` tab,
3. check the option `Use this connection only for resources on its network`,
4. in `Routes` add `address`:`10.29.4.0`, `Netmask`:`255.255.255.0`, `Gateway`:`0.0.0.0`.

Now you have to only turn it on and you are ready to go. :)

## Remote Access
We have configured two methods of remote access - SSH and VNC. These methods are only available after connecting to VPN.

### Addresses, logins, and passwords

#### 1. RASBERRY PI ON LIDAR'S SIDE (rPI 1)
- **IP Address in management network (USB NIC):** 10.29.4.196
- **MAC Addres of NIC connected to management network:** 74:DA:38:D9:33:E7
- **IP Address in Siemens local network:** 10.15.20.135
- **Login:** kti
- **Password:** kti

#### 2. RASBERRY PI ON SIEMENS' SIDE (rPI 2)
- **IP Address in management network (USB NIC):** 10.29.4.197
- **MAC Addres of NIC connected to management network:** 74:DA:38:4A:16:7A
- **IP Address in Siemens local network:** 10.15.20.184
- **Login:** kti2
- **Password:** kti

### Methods of remote acces
#### 1. SSH
Command:
**ssh kti@ip_address**
or (for the second Raspberry Pi)
**ssh kti2@ip_address**

#### 2. VNC
VNC (Virtual Network Computing) allows us to access the Raspberry Pi in the form of a remote desktop (with graphics).
Instruction:
https://www.raspberrypi.com/documentation/computers/remote-access.html#connect-to-a-vnc-server

After installing VNC enter the IP Address (management) and give login and password.

## Useful Links
* [Amarisoft Configuration Docs](https://tech-academy.amarisoft.com/ltemme.doc)
* [Amarisoft Latency Cfg](https://tech-academy.amarisoft.com/improve_rtt_latency_in_nr.wiki)
* [VxLAN configuration](https://cache.industry.siemens.com/dl/files/209/109805209/att_1108022/v2/109805209_VXLAN_SCALANCE_MUM_DOC_V10_EN.pdf)
* [Configuration of TDD](https://tech-academy.amarisoft.com/NR_TDD_Pattern.html)

***
To make any change to wiki contact Jan Kornacki.
