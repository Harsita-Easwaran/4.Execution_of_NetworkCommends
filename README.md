# 4.Execution_of_NetworkCommands
## AIM :Use of Network commands in Real Time environment
## Software : Command Prompt And Network Protocol Analyzer
## Procedure: To do this EXPERIMENT- follows these steps:
<BR>
In this EXPERIMENT- students have to understand basic networking commands e.g cpdump, netstat, ifconfig, nslookup ,traceroute and also Capture ping and traceroute PDUs using a network protocol analyzer 
<BR>
All commands related to Network configuration which includes how to switch to privilege mode
<BR>
and normal mode and how to configure router interface and how to save this configuration to
<BR>
flash memory or permanent memory.
<BR>
This commands includes
<BR>
• Configuring the Router commands
<BR>
• General Commands to configure network
<BR>
• Privileged Mode commands of a router 
<BR>
• Router Processes & Statistics
<BR>
• IP Commands
<BR>
• Other IP Commands e.g. show ip route etc.
<BR>

## Output
```
Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

PS C:\Users\Harsita Easwaran> ipconfig

Windows IP Configuration


Unknown adapter McAfee VPN:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Wi-Fi 3:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Wi-Fi 5:

   Media State . . . . . . . . . . . : Media disconnected
   Connection-specific DNS Suffix  . :

Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . :
   IPv6 Address. . . . . . . . . . . : 2401:4900:ccee:3817:5efd:2728:fae1:1cbf
   Temporary IPv6 Address. . . . . . : 2401:4900:ccee:3817:6c16:cee6:6da7:b884
   Link-local IPv6 Address . . . . . : fe80::2595:8eb8:f2cb:20b1%7
   IPv4 Address. . . . . . . . . . . : 172.20.10.5
   Subnet Mask . . . . . . . . . . . : 255.255.255.240
   Default Gateway . . . . . . . . . : fe80::f452:93ff:fe64:7664%7
                                       172.20.10.1
PS C:\Users\Harsita Easwaran> ping google.com

Pinging google.com [2404:6800:4007:831::200e] with 32 bytes of data:
Reply from 2404:6800:4007:831::200e: time=75ms
Reply from 2404:6800:4007:831::200e: time=201ms
Reply from 2404:6800:4007:831::200e: time=41ms
Reply from 2404:6800:4007:831::200e: time=42ms

Ping statistics for 2404:6800:4007:831::200e:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 41ms, Maximum = 201ms, Average = 89ms
PS C:\Users\Harsita Easwaran> tracert google.com

Tracing route to google.com [2404:6800:4007:831::200e]
over a maximum of 30 hops:

  1     7 ms     2 ms     3 ms  2401:4900:ccee:3817:fdbe:e26d:6a78:e13f
  2   163 ms    48 ms    75 ms  2401:4900:1:a8e9::2
  3     *        *        *     Request timed out.
  4   164 ms   203 ms    50 ms  2404:a800:3a00:1::1a5
  5     *      127 ms    72 ms  2404:a800::92
  6    86 ms    66 ms   100 ms  pnmaaa-ba-in-x0e.1e100.net [2404:6800:4007:831::200e]

Trace complete.
PS C:\Users\Harsita Easwaran> nslookup google.com
Server:  UnKnown
Address:  fe80::f452:93ff:fe64:7664

Non-authoritative answer:
Name:    google.com
Addresses:  2404:6800:4007:831::200e
          142.251.221.174

PS C:\Users\Harsita Easwaran> arp -a

Interface: 172.20.10.5 --- 0x7
  Internet Address      Physical Address      Type
  172.20.10.1           f6-52-93-64-76-64     dynamic
  172.20.10.15          ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static
PS C:\Users\Harsita Easwaran> netstat -ano

Active Connections

  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       1936
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:1309           0.0.0.0:0              LISTENING       6336
  TCP    0.0.0.0:5040           0.0.0.0:0              LISTENING       13384
  TCP    0.0.0.0:27036          0.0.0.0:0              LISTENING       23836
  TCP    0.0.0.0:49664          0.0.0.0:0              LISTENING       1880
  TCP    0.0.0.0:49665          0.0.0.0:0              LISTENING       1700
  TCP    0.0.0.0:49668          0.0.0.0:0              LISTENING       3608
  TCP    0.0.0.0:49669          0.0.0.0:0              LISTENING       3988
  TCP    0.0.0.0:49672          0.0.0.0:0              LISTENING       5796
  TCP    0.0.0.0:49696          0.0.0.0:0              LISTENING       1824
  TCP    0.0.0.0:62358          0.0.0.0:0              LISTENING       21444
  TCP    127.0.0.1:27015        0.0.0.0:0              LISTENING       19340
  TCP    127.0.0.1:49673        127.0.0.1:49674        ESTABLISHED     6376
  TCP    127.0.0.1:49674        127.0.0.1:49673        ESTABLISHED     6376
  TCP    127.0.0.1:49677        0.0.0.0:0              LISTENING       6376
  TCP    127.0.0.1:49715        127.0.0.1:49716        ESTABLISHED     3192
  TCP    127.0.0.1:49716        127.0.0.1:49715        ESTABLISHED     3192
  TCP    127.0.0.1:51598        127.0.0.1:51599        ESTABLISHED     3660
  TCP    127.0.0.1:51599        127.0.0.1:51598        ESTABLISHED     3660
  TCP    127.0.0.1:51600        127.0.0.1:51601        ESTABLISHED     6408
  TCP    127.0.0.1:51601        127.0.0.1:51600        ESTABLISHED     6408
  TCP    127.0.0.1:51602        127.0.0.1:51603        ESTABLISHED     6232
  TCP    127.0.0.1:51603        127.0.0.1:51602        ESTABLISHED     6232
  TCP    127.0.0.1:51604        127.0.0.1:51605        ESTABLISHED     6408
  TCP    127.0.0.1:51605        127.0.0.1:51604        ESTABLISHED     6408
  TCP    127.0.0.1:51606        0.0.0.0:0              LISTENING       9128
  TCP    127.0.0.1:55067        0.0.0.0:0              LISTENING       16616
  TCP    127.0.0.1:55067        127.0.0.1:55068        ESTABLISHED     16616
  TCP    127.0.0.1:55067        127.0.0.1:55069        ESTABLISHED     16616
  TCP    127.0.0.1:55068        127.0.0.1:55067        ESTABLISHED     19340
  TCP    127.0.0.1:55069        127.0.0.1:55067        ESTABLISHED     19340
  TCP    127.0.0.1:55972        0.0.0.0:0              LISTENING       43144
  TCP    127.0.0.1:56844        127.0.0.1:61040        ESTABLISHED     11568
  TCP    127.0.0.1:56845        127.0.0.1:61039        ESTABLISHED     11568
  TCP    127.0.0.1:61039        0.0.0.0:0              LISTENING       23836
  TCP    127.0.0.1:61039        127.0.0.1:56845        ESTABLISHED     23836
  TCP    127.0.0.1:61040        0.0.0.0:0              LISTENING       23836
  TCP    127.0.0.1:61040        127.0.0.1:56844        ESTABLISHED     23836
  TCP    172.20.10.5:139        0.0.0.0:0              LISTENING       4
  TCP    172.20.10.5:49666      40.79.141.159:443      ESTABLISHED     20844
  TCP    172.20.10.5:51641      155.133.225.20:27037   ESTABLISHED     23836
  TCP    172.20.10.5:56309      4.213.25.240:443       ESTABLISHED     6432
  TCP    172.20.10.5:58086      172.188.155.25:443     ESTABLISHED     20844
  TCP    172.20.10.5:59516      32.189.143.6:443       ESTABLISHED     33116
  TCP    172.20.10.5:59518      40.126.17.133:443      ESTABLISHED     36908
  TCP    172.20.10.5:59519      40.90.8.102:443        ESTABLISHED     11472
  TCP    172.20.10.5:59520      20.201.200.56:443      ESTABLISHED     22512
  TCP    172.20.10.5:59521      74.151.238.102:443     ESTABLISHED     23632
  TCP    172.20.10.5:63165      13.67.9.5:443          CLOSE_WAIT      40728
  TCP    172.20.10.5:63565      40.126.17.133:443      TIME_WAIT       0
  TCP    172.20.10.5:63566      40.126.17.133:443      TIME_WAIT       0
  TCP    172.20.10.5:63567      40.126.17.133:443      TIME_WAIT       0
  TCP    172.20.10.5:63936      161.69.236.28:443      FIN_WAIT_1      6424
  TCP    172.20.10.5:64402      172.64.148.235:443     ESTABLISHED     20844
  TCP    [::]:135               [::]:0                 LISTENING       1936
  TCP    [::]:445               [::]:0                 LISTENING       4
  TCP    [::]:49664             [::]:0                 LISTENING       1880
  TCP    [::]:49665             [::]:0                 LISTENING       1700
  TCP    [::]:49668             [::]:0                 LISTENING       3608
  TCP    [::]:49669             [::]:0                 LISTENING       3988
  TCP    [::]:49672             [::]:0                 LISTENING       5796
  TCP    [::]:49696             [::]:0                 LISTENING       1824
  TCP    [::1]:42050            [::]:0                 LISTENING       31296
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:51418  [2603:1061:13f0:2c10::365:590]:443  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:51421  [2603:1061:13f0:2c10::365:590]:443  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:51422  [2603:1040:a06:6::1]:443  ESTABLISHED     13372
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:51492  [2606:4700:83b1:d8b7:9afe:a22:ccf5:ac50]:443  ESTABLISHED     20844
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:51865  [2a03:2880:f334:120:face:b00c:0:167]:443  ESTABLISHED     18688
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:54362  [2606:4700:83b1:d8b7:9afe:a22:ccf5:ac50]:443  ESTABLISHED     20844
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:55966  [2600:1901:1:7c5::]:443  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:56255  [2606:4700:83b2:7cbc:c23b:a22:5ff2:75c4]:443  ESTABLISHED     20844
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:56955  [2600:140f:2400:1a3::ae0]:443  ESTABLISHED     18972
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:57166  [2600:140f:2400:1a3::ae0]:443  ESTABLISHED     18972
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:57167  [2603:1046:c06:cc0::2]:443  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:59514  [2600:140f:2400:1a0::57]:443  ESTABLISHED     18972
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:59515  [2600:14e1:18:6d::]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:59986  [2a03:2880:f334:120:face:b00c:0:167]:5222  ESTABLISHED     18688
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:62663  [2600:140f:2400:1a3::ae0]:443  ESTABLISHED     18972
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63339  [2a04:4e42::485]:443   ESTABLISHED     20844
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63342  [2a04:4e42:25::684]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63352  [2a04:4e42:25::684]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63353  [2404:6800:4007:817::2003]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63354  [2600:1417:20:191::21cc]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63355  [2600:1417:20:191::21cc]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63357  [2600:140f:2400::173b:af7a]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63358  [2600:14e1:18:6d::]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63360  [2600:140f:2400::173b:af7a]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63361  [2600:14e1:18:6d::]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63362  [2403:300:a26:f000::144]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63370  [2a04:4e42:25::684]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63371  [2a04:4e42:25::684]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63424  [2600:14e1:18:6d::]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63425  [2600:140f:2400::173b:af80]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63427  [2600:1417:20:183::21cc]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63428  [2404:6800:4007:817::2003]:80  TIME_WAIT       0
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:63561  [2600:1901:0:47fc::]:443  ESTABLISHED     20844
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:65320  [2600:140f:2400:1a3::ae0]:443  ESTABLISHED     18972
  TCP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:65432  [2606:4700:83b2:7cbc:c2fe:a22:5ff2:75c4]:443  ESTABLISHED     20844
  UDP    0.0.0.0:500            *:*                                    6416
  UDP    0.0.0.0:4500           *:*                                    6416
  UDP    0.0.0.0:5050           *:*                                    13384
  UDP    0.0.0.0:5353           *:*                                    20164
  UDP    0.0.0.0:5353           *:*                                    13940
  UDP    0.0.0.0:5353           *:*                                    13940
  UDP    0.0.0.0:5353           *:*                                    12648
  UDP    0.0.0.0:5353           *:*                                    20844
  UDP    0.0.0.0:5353           *:*                                    20844
  UDP    0.0.0.0:5353           *:*                                    20164
  UDP    0.0.0.0:5353           *:*                                    12648
  UDP    0.0.0.0:5353           *:*                                    2424
  UDP    0.0.0.0:5355           *:*                                    2424
  UDP    0.0.0.0:27036          *:*                                    23836
  UDP    0.0.0.0:54120          *:*                                    16616
  UDP    0.0.0.0:64487          *:*                                    2424
  UDP    127.0.0.1:1900         *:*                                    21120
  UDP    127.0.0.1:49664        127.0.0.1:49664                        6320
  UDP    127.0.0.1:55128        127.0.0.1:55129                        19340
  UDP    127.0.0.1:55129        127.0.0.1:55128                        19340
  UDP    127.0.0.1:61321        *:*                                    21120
  UDP    172.20.10.5:137        *:*                                    4
  UDP    172.20.10.5:138        *:*                                    4
  UDP    172.20.10.5:1900       *:*                                    21120
  UDP    172.20.10.5:2177       *:*                                    8184
  UDP    172.20.10.5:5353       *:*                                    16616
  UDP    172.20.10.5:27036      *:*                                    23836
  UDP    172.20.10.5:50947      *:*                                    20844
  UDP    172.20.10.5:63637      *:*                                    21120
  UDP    [::]:500               *:*                                    6416
  UDP    [::]:4500              *:*                                    6416
  UDP    [::]:5353              *:*                                    20844
  UDP    [::]:5353              *:*                                    2424
  UDP    [::]:5353              *:*                                    12648
  UDP    [::]:5353              *:*                                    20164
  UDP    [::]:5353              *:*                                    13940
  UDP    [::]:5355              *:*                                    2424
  UDP    [::]:27036             *:*                                    23836
  UDP    [::]:54121             *:*                                    16616
  UDP    [::]:64487             *:*                                    2424
  UDP    [::1]:1900             *:*                                    21120
  UDP    [::1]:63636            *:*                                    21120
  UDP    [2401:4900:ccee:3817:5efd:2728:fae1:1cbf]:2177  *:*                        8184
  UDP    [2401:4900:ccee:3817:5efd:2728:fae1:1cbf]:50949  *:*                         20844
  UDP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:2177  *:*                        8184
  UDP    [2401:4900:ccee:3817:6c16:cee6:6da7:b884]:50948  *:*                         20844
  UDP    [fe80::2595:8eb8:f2cb:20b1%7]:1900  *:*            21120
  UDP    [fe80::2595:8eb8:f2cb:20b1%7]:2177  *:*            8184
  UDP    [fe80::2595:8eb8:f2cb:20b1%7]:63635  *:*             21120
PS C:\Users\Harsita Easwaran> route print
===========================================================================
Interface List
 12...00 ff b7 83 14 5b ......TAP-Windows Adapter V9
  9...12 5f ad c6 c0 f0 ......Intel(R) Wi-Fi 7 BE200 320MHz #3
  3...10 5f ad c6 c0 f1 ......Intel(R) Wi-Fi 7 BE200 320MHz #5
  7...10 5f ad c6 c0 f0 ......Intel(R) Wi-Fi 7 BE200 320MHz
  1...........................Software Loopback Interface 1
===========================================================================

IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0      172.20.10.1      172.20.10.5 45
        127.0.0.0        255.0.0.0         On-link         127.0.0.1331
        127.0.0.1  255.255.255.255         On-link         127.0.0.1331
  127.255.255.255  255.255.255.255         On-link         127.0.0.1331
      172.20.10.0  255.255.255.240         On-link       172.20.10.5301
      172.20.10.5  255.255.255.255         On-link       172.20.10.5301
     172.20.10.15  255.255.255.255         On-link       172.20.10.5301
        224.0.0.0        240.0.0.0         On-link         127.0.0.1331
        224.0.0.0        240.0.0.0         On-link       172.20.10.5301
  255.255.255.255  255.255.255.255         On-link         127.0.0.1331
  255.255.255.255  255.255.255.255         On-link       172.20.10.5301
===========================================================================
Persistent Routes:
  None

IPv6 Route Table
===========================================================================
Active Routes:
 If Metric Network Destination      Gateway
  7    301 ::/0                     fe80::f452:93ff:fe64:7664
  1    331 ::1/128                  On-link
  7    301 2401:4900:ccee:3817::/64 On-link
  7    301 2401:4900:ccee:3817:5efd:2728:fae1:1cbf/128
                                    On-link
  7    301 2401:4900:ccee:3817:6c16:cee6:6da7:b884/128
                                    On-link
  7    301 fe80::/64                On-link
  7    301 fe80::2595:8eb8:f2cb:20b1/128
                                    On-link
  1    331 ff00::/8                 On-link
  7    301 ff00::/8                 On-link
===========================================================================
Persistent Routes:
  None
PS C:\Users\Harsita Easwaran> getmac

Physical Address    Transport Name
=================== ==========================================================
10-5F-AD-C6-C0-F0   \Device\Tcpip_{38CB9FE7-53E6-4F57-A970-7D1C1F634561}
00-FF-B7-83-14-5B   Media disconnected
PS C:\Users\Harsita Easwaran> hostname
DESKTOP-D7QB3CS
PS C:\Users\Harsita Easwaran> pathping google.com

Tracing route to google.com [2404:6800:4007:830::200e]
over a maximum of 30 hops:
  0  DESKTOP-D7QB3CS [2401:4900:ccee:3817:6c16:cee6:6da7:b884]
  1  2401:4900:ccee:3817:fdbe:e26d:6a78:e13f
  2  2401:4900:1:a8e9::2
  3     *        *        *
Computing statistics for 50 seconds...
            Source to Here   This Node/Link
Hop  RTT    Lost/Sent = Pct  Lost/Sent = Pct  Address
  0                                           DESKTOP-D7QB3CS [2401:4900:ccee:3817:6c16:cee6:6da7:b884]
                                0/ 100 =  0%   |
  1    7ms     0/ 100 =  0%     0/ 100 =  0%  2401:4900:ccee:3817:fdbe:e26d:6a78:e13f
                                0/ 100 =  0%   |
  2   84ms     0/ 100 =  0%     0/ 100 =  0%  2401:4900:1:a8e9::2

Trace complete.
PS C:\Users\Harsita Easwaran
```

## Result
Thus Execution of Network commands Performed 
