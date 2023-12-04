Packet Structure

CAN messages have a standard format consisting of a message ID, a data length field, a data frame, a CRC and other control bits. Being a message based protocol, there are no node addresses, instead there is a message ID. Data is associated with an ID as opposed to a device and one node may transmit using several message IDs. This behavior can be very useful. For example, a node can report motor speed, position and acceleration on three different message IDs, allowing for easy identification of parameters by any receiving nodes.

Message IDs should be unique. If two nodes attempt to send a message with the same ID at the same time, it will cause an error. The message ID is also used in the arbitration process to determine which message has priority when two nodes attempt to transmit at the same time.

There are two standard formats for CAN packets, the base format (CAN2.0A) and the extended format (CAN2.0B). The extended format features a 29-bit ID while the base format features an 11-bit ID. The extended format is backwards compatible, allowing for both formats to be used on any CAN network.

![CAN_PacketStructureFrames_1](https://github.com/T20A026/Capstone/assets/70958837/a316a364-9ae2-412e-8c0b-0c6791b67a59)


The Above information is take from SparkFuns overview of the CAN networking Protocol

**Example CAN Bus network**

![101_CAN_1-architecture](https://github.com/T20A026/Capstone/assets/70958837/c82c934f-3802-417b-b0c5-aa62e1ac884a)