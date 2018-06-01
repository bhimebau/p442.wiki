## Overview

The purpose of this lab is to gain familiarity with communicating using LoRa. You will be utilizing a workstation/labtop to communicate with the LoRa modem board. This will give you experience that will be useful when incorporating this component into the STM32 system in the next lab. 

In this lab you will: 
* Utilize AT commands from screen to control the xDot modem. 
* Create a Python script to read and write LoRa packets using AT commands. 
* Utilize Mosquitto to send and receive data to the MQTT server. 
* Create a test program demonstrating round trip communication through the system. 

## Resources
* [Multitech Dot AT Command Reference](https://www.multitech.com/documents/publications/manuals/s000643.pdf)
* [xDot Developer's Guide](https://www.multitech.com/documents/publications/manuals/s000645.pdf)
* [LoRa specific MQTT topics](http://www.multitech.net/developer/software/lora/lora-network-server/mqtt-messages/)

## 1.0) AT Commands to Connect to the Conduit Gateway 

In this section, you will be manually sending commands to the modem through serial terminal program such as screen.

* Connect your xDot to your workstation 
* On linux, the xDot will provide 2 serial ports. The lower numbered port will be for AT commands. the second port is for diagnostics that are not relevant to this lab. 
* Connect to the serial port using screen. 

```bash
screen /dev/ttyACM0 115200
```
* Send the command "AT" to the modem. You should get the following response: 

```bash
AT

OK
```
A command will terminate with one of two responses from the modem "OK" or "ERROR". 

* To connect to the LoRa access point, you will need to perform the following setup in the modem.  
  * Network ID (name of the access point) = MTCDT-19400691
  * Network Key (security key) = MTCDT-19400691
  * Frequency Sub Band = 1 

```bash 
AT+NI=1,MTCDT-19400691
Set Network Name: MTCDT-19400691

OK
AT+NK=1,MTCDT-19400691
Set Network Passphrase: MTCDT-19400691

OK
AT+FSB=1

OK
```
* The modem is now prepared to join the network using the join command. 

```bash
AT+JOIN
Successfully joined network

OK
```

* You can test your connection by pinging the access point.

```bash
AT+PING
-94,5.5

OK
```

* You can send a message, using the following command. The next section will talk about where this message just went ... 

```bash
AT+SEND="Hi"
```

## 2.0) Sending a message from the xDot

When the xDot sends a LoRa message, it will be received by the LoRa
gateway. The messages are then converted to MQTT messages by mosquitto
and forwarded by the gateway to a server named
**pivot.iuiot.org**. This is a virtual machine running on the Amazon
Lightsail service. Pivot is running a mosquitto broker as well. You
will subscribe to messages from the mosquitto broker on this machine
to see your xDot messages.

The utility **mosquitto_sub**, is used to subscribe to topics on the
server. You can see all of the messages that are flowing through the
server by using the wildcard '+' to match all items in a particular
subtopic.

```bash
mosquitto_sub -h pivot.iuiot.org -v -t lora/+/+
lora/00-80-00-00-04-00-56-d1/packet_recv {"chan":7,"codr":"4/5","data":"QAMAAAAAAQABIvEZ2Cx2mFpiUtE=","datr":"SF10BW125","freq":903.70000000000005,"lsnr":8.8000000000000007,"modu":"LORA","rfch":1,"rssi":-34,"size":20,"stat":1,"tmst":3815195628}
lora/00-80-00-00-04-00-56-d1/up {"ack":false,"adr":false,"appeui":"8b-22-bb-9e-a4-bc-b6-ed","chan":7,"cls":0,"codr":"4/5","data":"IkhlbGxvIg==","datr":"SF10BW125","deveui":"00-80-00-00-04-00-56-d1","freq":"903.7","lsnr":"8.8","mhdr":"4003000000000100","modu":"LORA","opts":"","port":1,"rfch":1,"rssi":-34,"seqn":1,"size":12,"timestamp":"2018-03-22T19:34:07.279730Z","tmst":3815195628}
```

The first part of each line is the topic. For example,
**lora/00-80-00-00-04-00-56-d1/packet_recv** is the topic for the
first message. The message data is
**{"chan":7,"codr":"4/5","data":"QAMAAAAAAQABIvEZ2Cx2mFpiUtE=","datr":"SF10BW125","freq":903.70000000000005,"lsnr":8.8000000000000007,"modu":"LORA","rfch":1,"rssi":-34,"size":20,"stat":1,"tmst":3815195628}**.

You are likely seeing traffic other devices along with your device. To
get just the data from your device, you need to know it's address. To
obtain your xDot's address you can use the following AT command.

```bash
AT+DI
00-80-00-00-04-00-56-d1

OK
```

Now that you know the address for your device, this can be used to
refine the topic that is used by mosquitto_sub.

```bash 
mosquitto_sub -h pivot.iuiot.org -v -t lora/00-80-00-00-04-00-56-d1/up
lora/00-80-00-00-04-00-56-d1/up {"ack":false,"adr":false,"appeui":"8b-22-bb-9e-a4-bc-b6-ed","chan":4,"cls":0,"codr":"4/5","data":"IkhpIg==","datr":"SF10BW125","deveui":"00-80-00-00-04-00-56-d1","freq":"903.1","lsnr":"12.8","mhdr":"4003000000000300","modu":"LORA","opts":"","port":1,"rfch":1,"rssi":-35,"seqn":3,"size":8,"timestamp":"2018-03-22T19:56:34.341886Z","tmst":867298588}
```

Notice that you now only get the "up" messages from your particular
xDot.

The data that you sent is in the **"data"** field. The value is
**"IkhpIg=="** for this message. The data for a LoRa packet is encoded
in base64 format. This format enables binary data to be sent as text
characters. You can use an
[online base 64 decoder](https://www.base64decode.org/) to confirm
that the message is "Hi". Later you will be using the base64 package
in python to decode packets programmatically.

## 3.0) Receiving a message on the xDot

The xDot is configured as a class A LoRa device. This means that it
will only listen for a packet after it sends a packet. As an aside,
this is why sending packets on the xDot seem to take a long time. Most
of the time is spent waiting in receive mode for a packet from the
gateway. To send a packet to your device, you will **publish** a
message to it's **down** topic. The data for the message will need to
be base64 encoded.

```bash
mosquitto_pub -h pivot.iuiot.org -t lora/00-80-00-00-04-00-56-d1/down -m "{\"data\":\"TWVzc2FnZQ0K\",\"deveui\":\"00-80-00-00-04-00-56-d1\"}"
```

The gateway's MQTT server is very particular on the formatting of the
message. If you find that your messages are not getting through, take
a look at all of the messages related to your device using:

```bash
mosquitto_sub -h pivot.iuiot.org -v -t lora/00-80-00-00-04-00-56-d1/+
```

This command will show every message related to device
00-80-00-00-04-00-56-d1. Notice that a '+' is used to specify any
topic. Compare the formatting of the messages from the xDot and make
sure that it is the same as the formatting of your down message.

To read your message on the xDot, you will need to send a packet to the server. 

```bash
AT+SEND="Hi"
4d6573736167650d0a

OK
```

Notice that the message is returned as part of the send command. You
will notice that the message (which is "Message") is displayed as hex
encoded ascii (the 0x0d and the 0x0a are clues \n\r). You can decode
this using this
[website](http://www.convertstring.com/EncodeDecode/HexDecode). Later,
you will do this programmatically using the bytearray.fromhex package
in python.

## 4.0) Python Script 

You are going to create a single python script that counts to 10 by
passing a value between the xDot and the pivot server. You will need
the following components as part of your program.

* xDot class: This class will send AT commands over the serial port to
  the xDot. You should use the
  [pyserial module](https://pythonhosted.org/pyserial)
    * Join
    * Send/Receive

* [paho.mqtt.client](https://www.eclipse.org/paho/clients/python/docs/):
  package to enable sending and receiving data from an MQTT server
  like pivot.

You program should generate the following output by passing and
incrementing a counter between the xDot and the server.

```bash
xDot: Send=0
pivot: Up=0
pivot: Down=1 
xDot: Receive=1
xDot: Send=2
pivot: Up=2
pivot: Down=3
...
Lines ommitted for brevity. 
...
pivot: Up=10
Finished
```

## Scoring 

* Python Script [100]
    * xDot AT Commands to join and send [50]
    * mqtt client [20]
    * Counting application [30]

*  **TOTAL [100]:**

