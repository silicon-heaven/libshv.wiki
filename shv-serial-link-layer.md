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

Open points:
1. CAN-FD cannot have arbitrary message length, there are following possible solutions:
   1. chainpack message can be padded by zeroes so extra bytes at the message end doesn't hurt.
   1. we can add `LEN` byte after `SRC_ADDR` to `SFM` and `MFM_END` messages
1. Do we need CRC32 or is CRC16 sufficient?

## TCP/IP
RPC communication is checked by TCP protocol. The socket is closed in the case of an error on client or server side and whole communication is reestablished again.

## CAN-FD
Every message is split to N frames. There are 4 types of frame

Frame type | Value | Note
----|----|----
NFM | 0 | Not fragmented messge
MFM_START | 2 | First frame of multi frame message
MFM_CONT | 3 | Next frame(s) of multi frame message
MFM_END | 1 | Last frame of multi frame message with CRC32

### CAN ID structure
We have chosen identifiers not to collide with CANopen FD NMT and USDO. PDO2tx, PDO3tx, PDO3rx, PDO4tx are hijacked.
```
+----------------+---------------------------+
| 3 bit priority | 8 bit src device address  |
+----------------+---------------------------+
```
* priority
  * 011 high
  * 100 low priority frame
* src device address - address of sender device.

### Frames
* frame type
  * SFM - Not fragmented single frame message. SFM does not need CRC, since it is part of CAN frame already
  * MFM - Multi frame message, consisting of `MFM_START` + `MFM_CONT`* + `MFM_END` 

```
SFM
+---------------------------+-----------------------+----------------------+ 
| 8 bit dest device address | 2 bit frame type (00) | 6 bit payload length |
+---------------------------+-----------------------+----------------------+ 
+----------------------+
| 0 - 62 bytes payload |
+----------------------+

MFM_START
+---------------------------+-----------------------+-------------------------+ 
| 8 bit dest device address | 2 bit frame type (01) | 6 bit payload length HI |
+---------------------------+-----------------------+-------------------------+ 
+--------------------------+
| 8 bit src device address |
+--------------------------+
+------------------+
| 63 bytes payload |
+------------------+

MFM_CONT
+---+---+---+---------------------------+
| P | 1 | 1 | 8 bit dest device address |
+---+---+---+---------------------------+
+--------------------------+
| 8 bit src device address |
+--------------------------+
+---------------------+
| 62-63 bytes payload |
+---------------------+

MFM_END
+---+---+---+---------------------------+
| P | 1 | 0 | 8 bit dest device address |
+---+---+---+---------------------------+
+--------------------------+
| 8 bit src device address |
+--------------------------+
+----------------------+
| 0 - 61 bytes payload |
+----------------------+
+------------+
| 16 bit CRC |
+------------+
```

Payload of `MFM_PART` might be 62 bytes in case, when `MFM_END` contains just CRC32, which must not be split between frames.


## USB HID
HID profile supports Control and Interrupt messages only. The Interrupt ones are used.
```
SFM
+---+---+----------------+ +------------------------+
| 0 | 0 | 6 bit reserved | | 0 - 1023 bytes payload |
+---+---+----------------+ +------------------------+

MFM_START
+---+---+----------------+ +--------------------+
| 1 | 0 | 6 bit reserved | | 1024 bytes payload |
+---+---+----------------+ +--------------------+

MFM_CONT
+---+---+----------------+ +-------------------------+
| 1 | 1 | 6 bit reserved | | 1023-1024 bytes payload |
+---+---+----------------+ +-------------------------+

MFM_END
+---+---+----------------+ +----------------------+ +---------------+
| 0 | 1 | 6 bit reserved | | 0-1022 bytes payload | | 2 bytes CRC32 |
+---+---+----------------+ +----------------------+ +---------------+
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
* `FRAME_CNT` - number of frames necessary to receive whole message
