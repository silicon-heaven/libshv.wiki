# SHV serial link layer (DRAFT)

- [TCP/IP](#tcp-ip)
- [CAN-FD](#can-fd)
  * [CAN ID structure](#can-id-structure)
  * [Frames](#frames)
- [USB HID](#usb-hid)
- [RS485 Fatek](#rs485-fatek)
- [RS232](#rs232)
- [UDP](#udp)

## TCP/IP
RPC communication is checked by TCP protocol. The socket is closed in the case of an error on client or server side and whole communication is reestablished again.

## CAN-FD
Every message is split to N frames. There are 4 types of frame

Frame type | Value | Note
----|----|----
NTF | 0 | Notify
MSG_START | 1 | First frame of message
MSG_PART | 3 | Next frame(s) of message
MSG_END | 2 | Last frame of message containing checksum

### CAN ID structure
```
+----------------+------------------+---------------------------+
| 1 bit priority | 2 bit frame type | 8 bit dest device address |
+----------------+------------------+---------------------------+
```
* priority
  * 0 high
  * 1 low priority frame
* frame type
  * SFM - Not fragmented single frame message
  * MFM - Multi frame message
* dest device address - address of destination device. Destination device address of broadcast is `0x00`.

### Frames
```
SFM
Every notification must fit into one frame (64B)
+---+---+---+---------------------------+
| P | 0 | 0 | 8 bit dest device address |
+---+---+---+---------------------------+
+--------------------------+
| 8 bit src device address |
+--------------------------+
+----------------------+
| 0 - 63 bytes payload |
+----------------------+

MFM_START
+---+---+---+---------------------------+
| P | 0 | 1 | 8 bit dest device address |
+---+---+---+---------------------------+
+--------------------------+
| 8 bit src device address |
+--------------------------+
+---------------------+
| 63 bytes payload |
+---------------------+

MFM_PART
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

Payload of `MFM_PART` might be 62 bytes in case when `MFM_END` contains just CRC32, which must not be split btween frames.


## USB HID
HID profile supports Control and Interrupt messages only. The message ones are used.
```
NTF
Every notification must fit into one frame (up to 1024B for full speed USB2)
+---+---+----------------+ +------------------------+
| 0 | 0 | 6 bit reserved | | 0 - 1023 bytes payload |
+---+---+----------------+ +------------------------+

MSG_START
+---+---+----------------+ +------------------------+
| 0 | 1 | 6 bit reserved | | 0 - 1023 bytes payload |
+---+---+----------------+ +------------------------+

MSG_PART
+---+---+----------------+ +------------------------+
| 1 | 1 | 6 bit reserved | | 0 - 1023 bytes payload |
+---+---+----------------+ +------------------------+

MSG_END
+---+---+----------------+ +---------------+
| 1 | 0 | 6 bit reserved | | 2 bytes CRC32 |
+---+---+----------------+ +---------------+
```

## RS485 Fatek
![image](https://user-images.githubusercontent.com/4949019/194261360-5d0834ba-09c8-4a62-a309-42be3bb6756a.png)

* `NTF` is not supported as the RS485 is single-master
* `MSG` frames have the same structure as for USB HID
* Command code `47`(Write to continuous registers) will be used for `MSG` frames transfer
* `MSG` frames will be coded as HEX
* Max payload length is 127B

## RS232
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
* length - number of (not escaped?) data bytes
* data - escaped message data (RPC message coded in chainpack)

## UDP
```
First frame
+--------+----------+------+
| MSG_ID |    1     | data |
+--------+----------+------+
N-th frame
+--------+----------+------+
| MSG_ID |    N     | data |
+--------+----------+------+
Last frame
+--------+----------+------+--------+
| MSG_ID |    0     | data | CRC32? |
+--------+----------+------+--------+
```
* `MSG_ID` - Every message will be identified by 32b `MSG_ID` random number generated before the message is sent
* `N` - position of frame in message
  * `0` - last frame
  * `1` - first frame
  * `2` - second frame