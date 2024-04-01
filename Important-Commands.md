### Set Can interface up, set bit-rate, and set to listen only:

Make sure you have the bit-rate set to the proper speed or you will experience issues with capturing.

```sudo ip link set can0 up type can bitrate 10500 listen-only on```

### Capture from can interface with tshark and write out to file

```sudo tshark -i can0 -w /opt/captures/capture.pcap```



