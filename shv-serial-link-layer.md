# SHV serial link layer (DRAFT)

- [TCP/IP](#tcp-ip)
- [CAN-FD](#can-fd)
  * [CAN ID structure](#can-id-structure)
  * [Frames](#frames)
- [USB HID](#usb-hid)
- [RS485 Fatek](#rs485-fatek)
- [Bare bones RS232](#bare-bones-rs232)
- [UDP](#udp)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## TCP/IP
RPC communication is checked by TCP protocol. The socket is closed in the case of an error on client or server side and whole communication is reestablished again.

## CAN-FD
Every message is split to N frames. There are 4 types of frame

Frame type | Value | Priority | Note
----|----|----|----
SFM | 0 | 1 | Single frame message
MFM_START | 2 | 3 | First frame of multi frame message
MFM_CONT | 3 | 3 | Next frame(s) of multi frame message
MFM_END | 1 | 2 | Last frame of multi frame message with CRC32

### CAN ID structure
```
+---------------+----------------+---------------------------+
| 1 bit channel | 2 bit priority | 8 bit src device address  |
+---------------+----------------+---------------------------+
```
* priority
* src device address - address of sender device.

### Frames
* frame type
  * SFM - Single frame message. SFM does not need CRC, since it is part of CAN frame already
  * MFM - Multi frame message, consisting of `MFM_START` + `MFM_CONT`* + `MFM_END` 

```
SFM
+---------------------------+------------------------+----------------------+ 
| 8 bit dest device address | 8 bit frame type (SFM) | 8 bit payload length |
+---------------------------+------------------------+----------------------+ 
+----------------------+
| 0 - 61 bytes payload |
+----------------------+

MFM_START
+---------------------------+------------------------------+
| 8 bit dest device address | 8 bit frame type (MFM_START) |
+---------------------------+------------------------------+
+------------------+
| 62 bytes payload |
+------------------+

MFM_CONT
+---------------------------+-----------------------------+----------------------+ 
| 8 bit dest device address | 8 bit frame type (MFM_CONT) | 8 bit payload length |
+---------------------------+-----------------------------+----------------------+ 
+-----------------------+
| 58 - 61 bytes payload |
+-----------------------+

MFM_END
+---------------------------+----------------------------+----------------------+ 
| 8 bit dest device address | 8 bit frame type (MFM_END) | 8 bit payload length |
+---------------------------+----------------------------+----------------------+ 
+----------------------+
| 4 - 61 bytes payload |
+----------------------+
+------------+
| 32 bit CRC |
+------------+
```

CRC32 must not be split between frames.


## USB HID
HID profile supports Control and Interrupt messages only. The Interrupt ones are used.
```
SFM
+---+---+----------+------------------------+
| 8 bit frame type | 0 - 1023 bytes payload |
+---+---+----------+------------------------+

MFM_START
+---+---+----------+--------------------+
| 8 bit frame type | 1024 bytes payload |
+---+---+----------+--------------------+

MFM_CONT
+---+---+----------+-------------------------+
| 8 bit frame type | 1023-1024 bytes payload |
+---+---+----------+-------------------------+

MFM_END
+---+---+----------+----------------------+---------------+
| 8 bit frame type | 0-1022 bytes payload | 4 bytes CRC32 |
+---+---+----------+----------------------+---------------+
```

## RS485 Fatek
![image](https://user-images.githubusercontent.com/4949019/194261360-5d0834ba-09c8-4a62-a309-42be3bb6756a.png)

* Slave notifications are not supported as the RS485 is single-master and slave cannot initiate communication. We can implement it in future, when the bus master will periodically poll clients with `PING` command code `TODO`. If the slave will have data to send, then it reply with data containing notification data
* Frames have the same structure as for USB HID
* Command code `47`(Write to continuous registers) will be used for frames transfer
* Frames data will be coded as HEX
* Max payload length is 127B
* If the message sent to slave is RPC request then the response data must be send in immediate Fatek response to this message. If the slave cannot create the response as quickly, then it must be polled using `PING` command.   

## Bare bones RS232
RS232 without control signal wires (just Tx/Rx)
```
+-----+--------+------+-------+
| STX | length | data | CRC32 |
+-----+--------+------+-------+
```
* `STX` start of message `0xFF` ?
* `ESTX` escapd STX code `0xFD` ?
* `ESC` escape `0xFE` ?
  * `STX` in data will be coded as `ESC``ESTX`
  * `ESC` in data will be coded as `ESC``ESC`
* length - ChainPack UInt number of **not escaped** data bytes, note that `length` itself might be escaped. 
* data - escaped message data (RPC message coded in chainpack)

## UDP
```
MFM_START
+--------+----------+-----------+------+
| MSG_ID |    0     | FRAME_CNT | data |
+--------+----------+-----------+------+
MFM_CONT
+--------+-------------------+------+
| MSG_ID | 1 - (FRAME_CNT-1) | data |
+--------+-------------------+------+
```
* `MSG_ID` - Every message will be identified by 32b `MSG_ID` serial number generated by sender, can be 0 for `SFM`. `SFM` is communicated as `MFM_START` where `FRAME_CNT == 1`
* `FRAME_CNT` - 32b number of frames necessary to receive whole message
