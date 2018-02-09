# Format
UDP Packets, max length of 17 bytes. Numbers are packed Big-Endian style (most significant byte first). On port 5800.

TCP Packets, length 1. On port 5801. One byte to specify command.

### 5800:

|Index|Description|
|---|---|
|0|Checksum - Sum of the rest of the packet % 255|
|1-8|Continuous Z Angle, expressed as an 8-byte double|
|9-16|Z Rate, expressed as an 8-byte double|

### 5801:
|Command|Description|
|---|---|
|0x01|Reset - Reset accumulated z-axis angle|
