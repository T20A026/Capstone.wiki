### Set Can interface up, set bitrate, and set to listen only:

```sudo ip link set can0 up type can bitrate 10500 listen-only on```

### Capture from can itnerface with tshark and write out to file

```sudo tshark -i can0 -w /opt/captures/capture.pcap```



