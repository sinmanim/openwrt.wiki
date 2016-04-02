target openwrt setting

- down vmdk : https://downloads.openwrt.org/backfire/10.03.1/x86_generic/openwrt-x86-generic-combined-ext2.vmdk

- open vmdk on vmware

- setup hard ware : memory 32M, hard 52M(**IDE**)

- start

- set password : passwd 

- set network config : 
```markdown
# Copyright (C) 2006 OpenWrt.org

config interface loopback
        option ifname    lo
        option proto     static
        option ipaddr    127.0.0.1
        option netmask   255.0.0.0

config interface lan
        option ifname    eth0
        option type      bridge
        option proto     static
        option ipaddr    192.168.1.3
        option netmask   255.255.255.0
        option gateway   192.168.1.1
        option dns       192.168.1.1
```
- opkg config : /etc/opkg.conf

- opkg update : opkg update