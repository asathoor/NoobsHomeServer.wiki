# The NoobsHomeServer Wiki

Notes from de development process.

## Apaches does not use index.php

Problem: Apache does not use *index.php* as the starting point.

Solution: 

~~~~

  cd /etc/apache2/mods-available 

  nano dir.conf

  DirectoryIndex index.php

~~~~

## Static IP address

After this I gave the Pi a static IP address, and edited /etc/network/interfaces

~~~~
iface eth0 inet static
address 192.168.xx.xx
netmask 255.255.255.0
network 192.168.0.0
broadcast 192.168.0.255
gateway 192.168.0.1
~~~~

After a restart of apache, ifconfig looked thus:

~~~~
wlan0     Link encap:Ethernet  HWaddr 28:e3:47:ef:e2:49  
          inet addr:192.168.xx.xx  Bcast:192.168.0.255  Mask:255.255.255.0
          inet6 addr: xxxx::xxxx:xxxx:xxxx:xxxx/xx Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:26711 errors:0 dropped:0 overruns:0 frame:0
          TX packets:17894 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:20734753 (20.7 MB)  TX bytes:2708398 (2.7 MB)
~~~~