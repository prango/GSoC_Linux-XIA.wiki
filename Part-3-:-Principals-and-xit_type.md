######NOTE : Under Progress
#Principals and xid_type

In this part i will try to explain what principal mean in this project and how relevant are they to the hashing schemes.
I listed in [Part 1](https://github.com/prango/GSoC_Linux-XIA/wiki/Part-1-:-Understanding-the-code.) that there are about 7 principal till date, more will be added as the XIA project progress's. Each principals  has its uniques id from which they are identified.

|ID     |Principal| Name
|:---:  |:---:    |:---:
| 0x10  | ad      | Autonomous Domain  
| 0x11  | hid     | Host
| 0x16  | u4id    | XIP over UDP
| 0x17  | xdp     | eXpressive Datagram Protocol
| 0x18  | srvcid  | Serval's serviceID
| 0x19  | flowid  | Serval's flowID
| 0x20  | zf      | zFilter (multicast)



I would not try to explain how a principle is made or used in the kernel as its is written very clearly in the [wiki](https://github.com/AltraMayor/XIA-for-Linux/wiki/How-to-write-a-principal) of LINUX XIA. . I would rather explore the fact  of how principal used xid_type.

For this I have looked into Principal type AD Autonomous domain.
