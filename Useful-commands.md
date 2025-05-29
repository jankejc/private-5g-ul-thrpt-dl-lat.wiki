# Mikrotik API to turn on/off interface in python
```
import request
# turn off mikrotik interface
requests.patch('[http://10.29.4.129/rest/interface/ethernet?name=ether23'](http://10.29.16.33/rest/interface/ethernet?name=ether23%27), auth=('login', 'pass'), json={"disabled": "yes"})
print(a.text)
 
# turn on mikrotik interface
requests.patch('[http://10.29.4.129/rest/interface/ethernet?name=ether23'](http://10.29.16.33/rest/interface/ethernet?name=ether23%27), auth=('login', 'pass'), json={"disabled": "no"})
```

#  Chrony NTP synchronization
**LENOVO**
```
sudo nano /etc/chrony/chrony.conf
pool ntp.task.gda.pl               iburst prefer
sudo systemctl restart chronyd
```

**Amarisoft**
```
sudo nano /etc/chrony.conf
pool ntp.task.gda.pl               iburst
sudo systemctl restart chronyd
```

# Copy only pings, not pcaps
```
rsync -av --include='*/' --include='*ping*.log' --exclude='*' lenovo@10.29.4.196:path path
```

# Compression of the directory (not for pcaps)
## Compression
```
tar -I zstd -cvf archive.tar.zst directory
```
## Decompression
```
unzstd -c archive.tar.zst > archive.tar
tar -xvf archive.tar
```

# Compression of pcaps
```
find dir_name/ -type f -name "*.pcap" -exec gzip --fast {} \;
```

# Redirect traffic
```
/root/mme/lte_init.sh enp0s31f6 enp0s20f0u9
```
![image](https://github.com/user-attachments/assets/6d091270-9077-4b5e-8133-7709b40b7ba2)


# PCAPs for one-way delay
```
sudo tcpdump -ni any src host 192.168.123.1 or 192.168.123.2 or 192.168.124.2 -w file.pcap
```
