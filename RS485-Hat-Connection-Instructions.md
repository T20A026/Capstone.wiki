

# CAN Hat Settup with the lgpio Library

To set up lgpio on your Raspberry Pi, follow these steps:

1. Open the Raspberry Pi terminal and run the following command:
    ```
    wget https://github.com/joan2937/lg/archive/master.zip
    unzip master.zip
    cd lg-master
    sudo make install
    ```

2. For more information, refer to the [official website](https://github.com/gpiozero/lg).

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

### View ifconfig

To view ifconfig, run:

```bash
ifconfig
```

### Loopback Mode Testing

To perform loopback mode testing, first install can-utils:

```bash
sudo apt-get install can-utils
```

Then, open can0 and enable loopback mode:

```bash
sudo ip link set can0 down
sudo ip link set can0 type can bitrate 1000000 loopback on
sudo ip link set can0 up type can bitrate 1000000
```

Open two terminal windows and test can0 self-loopback:

```bash
candump can0
cansend can0  000#11.22.33.44
```

Open Can: https://www.kernel.org/doc/Documentation/networking/can.txt 