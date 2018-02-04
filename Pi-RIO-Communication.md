# Format
UDP Byte packet, maximum of 16 bytes

|Position|Description|
|---|---|
|0|Checksum: The sum of all the following bytes, modulus 255|
|1|Command: What this packet is doing|
|2-15|Packet data: varies by command|

# Commands


### 0x01 - Move
Rio tells the Pi how many meters to move

Packet data:

|Position|Description|
|---|---|
|2-5|A 4-byte float representing the number of meters to move|

### 0x02 - Turn
Rio tells the Pi how many degrees to turn

Packet data:

|Position|Description|
|---|---|
|2-5|A 4-byte float representing the number of degrees to turn|

### 0x03 - Move and Turn rate
Rio tells the Pi to move and turn at a specified rate

Packet Data:

|Position|Description|
|---|---|
|2-5|A 4-byte float representing the requested positional velocity, in m/s|
|6-9|A 4-byte float representing the requested angular velocity, in deg/s|

### 0x04 - ArcadeDrive
Pi tells the Rio power to set the motors

Packet Data:

|Position|Description|
|---|---|
|2-5|A 4-byte float representing the requested move power|
|6-9|A 4-byte float representing t
he requested turn power|

# Reference
- https://wiki.python.org/moin/UdpCommunication
- https://docs.python.org/2/library/socket.html
- https://docs.oracle.com/javase/tutorial/networking/datagrams/clientServer.html
- https://docs.oracle.com/javase/7/docs/api/java/net/DatagramSocket.html