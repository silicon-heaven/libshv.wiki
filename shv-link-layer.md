# SHV link layer

- [SHV link layer](#shv-link-layer)
  * [TCP/IP](#tcp-ip)
  * [CAN-FD](#can-fd)
    + [CAN ID structure](#can-id-structure)
    + [Frames](#frames)
      - [NTF](#ntf)
    + [MSG_START](#msg-start)
    + [MSG_PART](#msg-part)
    + [MSG_END](#msg-end)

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
+------------------+----------------+---------------------------+
| 2 bit frame type | 1 bit reserved | 8 bit dest device address |
+------------------+----------------+---------------------------+
```
Destination device address is `0xFF` for NTF ???
### Frames
#### NTF
Every notification must fit into one frame (64B)
```
+---+---+---+---------------------------+
| 0 | 0 | 1 | 8 bit dest device address |
+---+---+---+---------------------------+
+--------------------------+
| 8 bit src device address |
+--------------------------+
+----------------------+
| 0 - 63 bytes payload |
+----------------------+
```

### MSG_START
```
+---+---+---+---------------------------+
| 0 | 1 | 1 | 8 bit dest device address |
+---+---+---+---------------------------+
+--------------------------+
| 8 bit src device address |
+--------------------------+
+----------------------+
| 0 - 63 bytes payload |
+----------------------+
```

### MSG_PART
```
+---+---+---+---------------------------+
| 1 | 1 | 1 | 8 bit dest device address |
+---+---+---+---------------------------+
+--------------------------+
| 8 bit src device address |
+--------------------------+
+----------------------+
| 0 - 63 bytes payload |
+----------------------+
```

### MSG_END
```
+---+---+---+---------------------------+
| 1 | 0 | 1 | 8 bit dest device address |
+---+---+---+---------------------------+
+--------------------------+
| 8 bit src device address |
+--------------------------+
+------------+
| 16 bit CRC |
+------------+
```
## USB HID
HID profile supports Control and Interrupt messages only. The message ones are used.
### Frames
#### NTF
Every notification must fit into one frame (up to 1024B for full speed USB2)
```
+---+---+----------------+ +------------------------+
| 0 | 0 | 6 bit reserved | | 0 - 1023 bytes payload |
+---+---+----------------+ +------------------------+
```
#### MSG_START
```
+---+---+----------------+ +------------------------+
| 0 | 1 | 6 bit reserved | | 0 - 1023 bytes payload |
+---+---+----------------+ +------------------------+
```
#### MSG_PART
```
+---+---+----------------+ +------------------------+
| 1 | 1 | 6 bit reserved | | 0 - 1023 bytes payload |
+---+---+----------------+ +------------------------+
```
#### MSG_END
```
+---+---+----------------+ +---------------+
| 1 | 0 | 6 bit reserved | | 2 bytes CRC32 |
+---+---+----------------+ +---------------+
```
## RS485 Fatek
![image](https://user-images.githubusercontent.com/4949019/194261360-5d0834ba-09c8-4a62-a309-42be3bb6756a.png)
