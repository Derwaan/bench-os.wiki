# Logs

## March 21st
Received:
- Zolertia RE Mote x1
- Rechargeable Battery for RE-Mote x1
- Raspberry PI 2B x2
- Ethernet cable x2
- Micro-USB alim x2
- Micro SD x2
- Temperature Sensors x2

What we need:
- Wifi dongles x2
- Keyboards x2
- Micro SD - SD Adapters

What we did:
- Tested Raspberry PI's
- Flashed raspbian into raspberry26

## March 22nd
**Warning**: The I2C protocol cannot be used between two Raspberry Pi. One need to act as the master while the other one is the slave. But Raspberry Pi cannot be configured into the slave. The solution is to use Ethernet to communication between the Raspberry Pis.

We have installed on both Raspberry Pi (26 and 31) **Raspbian-Lite**. They are configured to use SPI, I2C and SSH. 
The question is: _How to configure them with a static IP in order to work trough SSH ?_

**Contiki** with the Hello-World example was flashed to the RE-Mote. It was successfull. 

### Next-steps:
- Try the I2C Protocol between the RE-Mote and one of the Raspberry
- Configure the Wi-Fi once the dongle is received

## March 30th
Both raspberry 26 and 31 have now unique hostname (resp. raspberry26 and raspberry31).
The installation of the Realtek Wifi works on the raspberry 26. On the raspberry 31, installing the realtek driver was a bad idea as it corrupt every interface. A complete reset is necessery on the raspberry 31. 

### Next-steps:
- Try the I2C Protocol between the RE-Mote and one of the Raspberry
- Reflash the raspberry 31
- Configure the wifi on raspberry 31

## April 3th
Looks like the raspberry 31 is connected to the Wifi in the end...
Here are the hardware addresses collected for both of the raspberry pis:

| HwAddress | Raspberry 26      | Raspberry 31      |
|---------- | ----------------- | ----------------- |
| wlan0     | 50:3E:AA:34:31:E2 | 50:3E:AA:34:B3:9D |
| eth0      | B8:27:EB:C4:E5:C8 | B8:27:EB:5D:61:56 |

For the I2C, the following packet is required: `i2c-tools` and with it the following tool are available: `i2cdetect`, `i2cget` and `i2cset`. Also, it looks like both of the raspberry are already inside the database of allowed MAC to the DHCP.

Both raspberry pis are upgrade with `Vim` and `i2c-tools`.

### Next-steps:
- Contact with the INGI to get fixed IP
- Test the I2C