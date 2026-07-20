# IP Addressing Plan

| Device | Interface | IP Address | Type |
|---------|-----------|------------|------|
| ISP Router | G0/0 | 10.1.1.1 | Static |
| ISP Router | G0/1 | 10.1.2.1 | Static |
| Home Router WAN | Internet | 10.1.1.2 | Static |
| Home Router LAN | LAN | 192.168.0.1 | Static |
| Registration Server | NIC | 10.1.2.2 | Static |
| IoT Server | NIC | 10.1.2.3 | Static |

## DHCP Scope

Network:
192.168.0.0/24

Start Address:
192.168.0.100

End Address:
192.168.0.149

Maximum Users:
50