# Format
UDP Packets, max length of 17 bytes


|Index|Description|
|---|---|
|0|Checksum - Sum of the rest of the packet % 255|
|1-8|Continuous Z Angle, expressed as an 8-byte double|
|9-16|Z Rate, expressed as an 8-byte double|
