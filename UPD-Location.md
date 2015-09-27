# UDP Location

## Tekdaqc Location

To get a Tekdaqc to send a response broadcast, send a UDP broadcast to the IP address of the Tekdaqc or across all IP addresses on the network(255.255.255.255) on port 9800.

## Tekdaqc Response

The Tekdaqc will respond to UDP broadcasts with a series of bytes containing the board revision, serial number, IP address, MAC address, firmware version and application title.

###### Byte 0
    TAG_STATUS
###### Byte 1
    Packet Length
###### Byte 2
    CMD_DISCOVER_TARGET
###### Byte 3
    Board Revision
###### Byte 4-35
    Board Serial Number
###### Byte 36-39
    Client IP Address
###### Byte 40-45
    MAC Address
###### Byte 46-49
    Firmware Version
###### Byte 50-113
    Application Title
###### Byte 114
    Checksum