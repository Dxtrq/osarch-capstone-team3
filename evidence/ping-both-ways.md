# Do the nodes reach each other?

Date: 13.12.2026. Network: `npg-office`, 10.80.8.0/24.

## From the server to Windows 

Run on `npg-srv01` (10.80.8.10) over SSH. The first lines are the server's routes, which show its own address and the gateway.

```
$ ip route; ping -c 4 10.80.8.21; ping -c 4 ubuntu.com
10.80.8.0/24 dev enp0s3 proto kernel scope link src 10.80.8.10 metric 1024
10.80.8.1 dev enp0s3 proto dhcp scope link src 10.80.8.10 metric 1024
192.168.100.1 via 10.80.8.1 dev enp0s3 proto dhcp src 10.80.8.10 metric 1024
PING 10.80.8.21 (10.80.8.21) 56(84) bytes of data.
64 bytes from 10.80.8.21: icmp_seq=1 ttl=128 time=1.74 ms
64 bytes from 10.80.8.21: icmp_seq=2 ttl=128 time=0.963 ms
64 bytes from 10.80.8.21: icmp_seq=3 ttl=128 time=0.749 ms
64 bytes from 10.80.8.21: icmp_seq=4 ttl=128 time=1.28 ms

--- 10.80.8.21 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3043ms
rtt min/avg/max/mdev = 0.749/1.183/1.742/0.373 ms
PING ubuntu.com (185.125.190.20) 56(84) bytes of data.
64 bytes from website-content-cache-1.ps5.canonical.com (185.125.190.20): icmp_seq=1 ttl=64 time=105 ms
64 bytes from website-content-cache-1.ps5.canonical.com (185.125.190.20): icmp_seq=2 ttl=64 time=106 ms
64 bytes from website-content-cache-1.ps5.canonical.com (185.125.190.20): icmp_seq=3 ttl=64 time=105 ms
64 bytes from website-content-cache-1.ps5.canonical.com (185.125.190.20): icmp_seq=4 ttl=64 time=105 ms

--- ubuntu.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3009ms
rtt min/avg/max/mdev = 105.066/105.195/105.548/0.204 ms
```

What it shows: the request reaches Windows and the answer comes back, so packets travel both ways between the nodes. `ttl=128` is the Windows default, so it really is the Windows node that answers. The server also reaches the internet.

## From Windows to the server

Run on `npg-ws01` (10.80.8.21) in Command Prompt. Screenshot: [screenshots/windows-ping.png](screenshots/windows-ping.png).

```
C:\> (date /t & time /t & hostname & ipconfig & ping -n 4 10.80.8.10 & ping -n 4 ubuntu.com)
Sun 12/13/2026 
11:24 PM
lab02-windows

Windows IP Configuration


Ethernet adapter Ethernet:

   Connection-specific DNS Suffix  . : 
   Link-local IPv6 Address . . . . . : fe80::44ad:f31a:1625:440f%5
   IPv4 Address. . . . . . . . . . . : 10.80.8.21
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Default Gateway . . . . . . . . . : 10.80.8.1

Pinging 10.80.8.10 with 32 bytes of data:
Reply from 10.80.8.10: bytes=32 time=1ms TTL=64
Reply from 10.80.8.10: bytes=32 time<1ms TTL=64
Reply from 10.80.8.10: bytes=32 time<1ms TTL=64
Reply from 10.80.8.10: bytes=32 time=1ms TTL=64

Ping statistics for 10.80.8.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms

Pinging ubuntu.com [185.125.190.29] with 32 bytes of data:
Reply from 185.125.190.29: bytes=32 time=107ms TTL=128
Reply from 185.125.190.29: bytes=32 time=107ms TTL=128
Reply from 185.125.190.29: bytes=32 time=111ms TTL=128
Reply from 185.125.190.29: bytes=32 time=109ms TTL=128

Ping statistics for 185.125.190.29:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 107ms, Maximum = 111ms, Average = 108ms
```

What it shows: Windows got its reserved address 10.80.8.21, and the server answers (`TTL=64` is the Linux default). Windows reaches the internet too. The computer name is still the old `lab02-windows`; we rename it in Milestone 2.

## What went wrong on the way

The Windows account reached the 42-day password limit on the day of the milestone. The sign-in screen asked for a new password and then answered "Access is denied". We set the clock of this virtual machine two days back, so the password was still valid and Windows signed in, and then corrected the clock before taking the output above. VirtualBox kept pulling the clock back to the wrong date, so its time service (`VBoxService`) had to be stopped first.
