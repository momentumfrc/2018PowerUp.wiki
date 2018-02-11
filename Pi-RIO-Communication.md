# Format
UDP Packets, max length of 48 bytes. Numbers are packed Big-Endian style (most significant byte first). On port 5800.

### 5800:

|Index|Description|
|---|---|
|0-7|Continuous Z Angle, expressed as an 8-byte double|
|8-15|Z Rate, expressed as an 8-byte double|
|16-23|Pitch, expressed as an 8-byte double|
|24-32|Roll, expressed as an 8-byte double|
|33-40|X Velocity, expressed as an 8-byte double|
|41-48|Y Velocity, expressed as an 8-byte double|