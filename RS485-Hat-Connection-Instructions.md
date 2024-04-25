# Installing Raspbian OS

1. Download Raspberry Pi Imager
First, you need to download the Raspberry Pi Imager. You can download it from the official Raspberry Pi website.

2. Install Raspberry Pi Imager
After downloading, install the Raspberry Pi Imager on your computer. The installation process is straightforward and similar to other software.

3. Insert Micro SD Card
Insert your micro SD card into your computer. Make sure your computer recognizes it.

4. Launch Raspberry Pi Imager
Open the Raspberry Pi Imager application.

5. Choose OS
Click on the ‘CHOOSE OS’ button. A list of available operating systems will appear. Select ‘Raspberry Pi OS (other)’, then select ‘Raspberry Pi OS Full (32-bit)’.

6. Choose SD Card
Next, click on the ‘CHOOSE SD CARD’ button. A list of available drives will appear. Select your micro SD card from the list.

7. Write
After selecting the OS and SD card, click on the ‘WRITE’ button. The imager will then write the Raspberry Pi OS onto the SD card. This process may take a while.

8. Eject SD Card
Once the writing process is complete, eject the micro SD card from your computer.

9. Insert SD Card into Raspberry Pi
Finally, insert the micro SD card into your Raspberry Pi. You can now boot up your Raspberry Pi with the newly installed Raspberry Pi OS.

Please note that all data on the micro SD card will be erased during this process. Make sure to back up any important data before proceeding.



# CAN Hat Setup with the LGPIO Library

To set up lgpio on your Raspberry Pi, follow these steps:

1. Open the Raspberry Pi terminal and run the following command:
    ```
    wget https://github.com/joan2937/lg/archive/master.zip
    unzip master.zip
    cd lg-master
    sudo make install
    ```

2. For more information, refer to the [official Waveshare website](https://github.com/gpiozero/lg).

## Python Setup

To use lgpio with Python, follow these steps:

sudo apt-get update
sudo apt-get install python-serial
sudo pip install python-can

## CAN Usage

This demo requires a Raspberry Pi 3 and an RS485 CAN HAT.

### Preparation

1. Insert the module into the Raspberry Pi and modify the startup script "config.txt":
    ```
    sudo nano /boot/config.txt
    ```

2. Add the following content to the file: 
    ```
    dtparam=spi=on
    dtoverlay=mcp2515-can0,oscillator=12000000,interrupt=25,spimaxfrequency=2000000
    ```
**Note: Change the oscillator value to match the ocillator found on your device. usually either am 8 or 12MHz clock, you need to change the value to "8000000" for 8MHz or "12000000" for 12MHz Etc.***


3. Save and exit, then restart the Raspberry Pi:
    ```
    sudo reboot
    ```

4. After rebooting, run the command to check if the initialization was successful:
    ```
    dmesg | grep -i '\(can\|spi\)'
    ```

![image](https://github.com/T20A026/Capstone/assets/70958837/128be3af-52c9-48d4-868b-fb264926275f)

The "Successfully initialized" output indicates success.
 

5. Make sure both sides of the Raspberry Pi are handled this way and connect the H's and L's of the two modules correspondingly. If using another CAN device, ensure that the lines H-H and L-L are connected.

### Open CAN

To open CAN, run the following commands:

```bash
sudo ip link set can0 up type can bitrate 1000000
sudo ifconfig can0 txqueuelen 65536
```

### Loopback Mode Testing

To perform loopback mode testing, first install can-utils. This package is important as it contains the tools the system needs to use a can network interface. 

```bash
sudo apt-get install can-utils
```

Then, open can0 and enable loopback mode with the following commands one at a time. Note the current bitrate is just for testing, and will have to be changed to match the bitrate that the CAN network we will be capturing from will be running. There can be many different speeds used in modern cars.

```bash
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 1000000 loopback on
sudo ip link set can0 up type can bitrate 1000000
```

Open two terminal windows and test can0 self-loopback, by running each of the two following commands, one in each window, in the following order, to start connecting, and the send a test message. If everything is configured correctly, then you should see the message from the sent side get listed on the dump side. 

```bash
candump can0
cansend can0  000#11.22.33.44
```

### Software Requirements for the packet capture.

Please run the following commands to install some tools we will need

```sudo apt-get update```

```sudo apt-get install tshark```

This Updates the system packages, and installs our command line network traffic sniffer, tshark.


### Set Can interface up, set bit-rate, and set to listen only:

Make sure you have the bit-rate set to the proper speed or you will experience issues with capturing. It is important to use listen only as this will prevent the can hat from trying to send reply messages to the vehicle, which can cause it to have troubles if the header ID of the hat is the same as a module in the car. In my case with the Saab 9-3, it caused the ABS module to shut off, and separate from the network presumably due to it sharing a header ID.

```sudo ip link set can0 up type can bitrate 10500 listen-only on```

### Capture from can interface with tshark and write out to file

Now running the following command, will start tshark, as we installed earlier. This sets it to the can interface and writes the outputs of the collected messages, to a .pcap file, which can be viewed in Wireshark a much easier tool to navigate on a desktop computer. 

```sudo tshark -i can0 -w /opt/captures/capture.pcap```

Now that this file has been generated, you can make more captures if you would like. When ready to read the files simply power down the pi, and remove the micro SD card. Now you can connect the SD card to a PC, and copy the file off. This file can be read using a tool called Wireshark. Wireshark is a free tool used to capture and analyze network traffic, and functions much like the tool we used above called tshark. Simple install Wireshark, and then use file > open, to view the .pcap file, and analyze the results. Here you can see the headers and content of the messages running on the system, and is your starting point for breaking down, and comparing the headers to their respective parent modules. 

These messages will vary between the CAN bus, Make, Module, Year, of the vehicle, and depending in this there could already be someone who has decoded a portion of the messages. From here you can run wild. Knowing what the car is running, and what data it is passing on the network. Weather you are diagnosing issues, or you are creating custom functions. 


