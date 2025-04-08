# Compress
```
find path/to/root_dir -type f -name "*.pcap" -exec gzip --fast {} \;
```
Can be used in wireshark

# Decompress
```
find path/to/root_dir -type f -name "*.pcap.gz" -exec gunzip {} \;
```