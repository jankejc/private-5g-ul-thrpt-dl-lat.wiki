```
find path/to/root_dir -type f -name "*.pcap" -exec gzip --fast {} \;
```
Can be used in wireshark