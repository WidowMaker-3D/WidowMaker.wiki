# Guide for installing CanBoot on the Octopus Pro (STM32f446).
## Download CanBoot and Install pyserial
```
cd ~
```
```
git clone https://github.com/Arksine/CanBoot
```
```
pip3 install pyserial
```
## Making CanBoot Bootloader
```
cd CanBoot
```

```
make menuconfig
```

![CanBoot_Settings](https://user-images.githubusercontent.com/32583471/185803845-110debf8-680c-4df8-81c3-fcb6c5c86706.png)

Exit using `Q` or `ESC` and confirm changes with `Y`

### Build Firmware
```
make clean
```

```
make
```

## Setting Boot Jumper on Octopus Pro and Connect to PI via USB-C
1. Connect the PI via USB-C
2. Set Boot Jumper (Yellow arrow)
3. Double press Reset button (Blue arrow)

![Octopus_Pro_Boot_Jumper](https://user-images.githubusercontent.com/32583471/185805242-21aed50b-5b48-4373-a910-54ac6d482a21.jpeg)

Verify the device is in DFU mode using

```
lsusb
```
You should see a STMicroelectronics STM Device in DFU mode listed

![dfu_mode](https://user-images.githubusercontent.com/32583471/185806474-16cc8457-87bb-4ab4-b409-d9b5987cd09b.png)


## Flash CanBoot
We can now flash the CanBoot bootloader
```
sudo dfu-util -a 0 -D ~/CanBoot/out/canboot.bin --dfuse-address 0x08000000:force:mass-erase:leave -d 0483:df11
```

## Verify the CanBoot usb bootloader is loaded 
```
lsusb
```
![CanBoot_Verify](https://user-images.githubusercontent.com/32583471/185806561-26e71e22-7566-49c0-bdf5-021b00e6154a.png)

You can now remove the Boot Jumper.

## Make Klipper Firmware
```
cd klipper
```
```
make menuconfig
```
![Klipper_Settings](https://user-images.githubusercontent.com/32583471/185806759-36fcb880-e2a3-481c-b574-20176081f111.png)
> **Note:** You can use the default Can bus speed (500000) but make sure it matches with /etc/network/interfaces.d/can0

Exit using `Q` or `ESC` and confirm changes with `Y`

```
make clean
```
```
make
```

## Flash the new firmware via CanBoot
Run
```
ls /dev/serial/by-id/
```
![ls_dev](https://user-images.githubusercontent.com/32583471/185807107-2da23ce6-30fc-4053-b36f-23af1ba74bb6.png)

Now use the "/dev/serial/by-id/usb-CanBoot_stm32f446xx_" line in the following command to flash your board with the Klipper Firmware.
```
python3 ~/CanBoot/scripts/flash_can.py -d  /dev/serial/by-id/usb-CanBoot_stm32f446xx_<YOUR_NUMBER>-if00
```

![Klipper_Firmware_Flash](https://user-images.githubusercontent.com/32583471/185807358-1d0b5d1c-4a9b-4b9b-a73b-46412d3c815f.png)

## Setting up the CAN0 network
```
sudo nano /etc/network/interfaces.d/can0
```
Make sure to use the same bitrate that you used when building the Klipper Firmware!
```
allow-hotplug can0
iface can0 can static
 bitrate 1000000
 up ifconfig $IFACE txqueuelen 256
 pre-up ip link set can0 type can bitrate 1000000
 pre-up ip link set can0 txqueuelen 256
```

and press `Ctrl`+`X` to save.

Reboot the pi with `sudo reboot`

## Verify the adapter
```
lsusb
```

![Can_interface_verify](https://user-images.githubusercontent.com/32583471/185807663-9387a097-482b-4599-9fce-e11297d73aa3.png)

## Verify the Node is visible
```
~/CanBoot/scripts/flash_can.py -i can0 -q
```
![node_self](https://user-images.githubusercontent.com/32583471/185808060-7843e3da-b879-4882-bd15-8f58db96983d.png)

Now update your Klipper configuration under the [MCU] section with the UUID detected

From
```
[mcu]
serial: /dev/serial/by-id/usb-Klipper_stm32f446xx_2A0031000B50534E4E313120-if00
restart_method: command 
```
To
```
[mcu]
canbus_uuid: <UUID>
```



 

