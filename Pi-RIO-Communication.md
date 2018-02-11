# Format
UDP Packets, max length of 32 bytes. Numbers are packed Big-Endian style (most significant byte first). On port 5800.

### 5800:

|Index|Description|
|---|---|
|0-7|Continuous Z Angle, expressed as an 8-byte double|
|8-15|Z Rate, expressed as an 8-byte double|
|16-23|X Velocity, expressed as an 8-byte double|
|24-32|Y Velocity, expressed as an 8-byte double|