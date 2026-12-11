# My LAN in Cisco Packet Tracer

Can two PCs communicate when the link to their router is down?
I tested this in the New York branch of my Packet Tracer lab.

## What I built

I connected PC1 and PC2 to the same Cisco 2960 switch and assigned
their IPv4 addresses manually.

| Device | IPv4 address | Subnet mask |
|---|---|---|
| PC1 | 192.168.1.10 | 255.255.255.0 |
| PC2 | 192.168.1.20 | 255.255.255.0 |

I left the default gateway unset on both PCs.

## How I tested it

1. From PC1, I ran `ping 192.168.1.20` and received 4 out of 4 replies.
2. On PC1, I ran `arp -a` and saw a dynamic entry for PC2.
   It showed the MAC address PC1 had learned for `192.168.1.20`.
3. From PC2, I ran `ping 192.168.1.10` and also received 4 out of 4 replies.

![PC1 pinging PC2 and displaying its ARP entry](ping-and-arp.png)

![PC2 successfully pinging PC1](reverse-ping.png)

## What I learned

Both PCs were on the same subnet. PC1 used ARP to learn PC2’s MAC address
and sent the traffic through the switch. That explains why the ping worked
even with the router link down.

## Try the lab

Download `first-lan.pkt` and open it in Cisco Packet Tracer.
On PC1, open Desktop → Command Prompt and run `ping 192.168.1.20`.
