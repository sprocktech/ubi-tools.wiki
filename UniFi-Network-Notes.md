## FAQs
Do you have questions? Do you feel that they are of the "frequent" variety? If so, then feel free to peruse this list of questions to see if you can find an answer.

**Q: Why am I seeing a wireless network starting with `element-` on my AP?**

> This network is for UniFi element adoption, and shows up if you don't have a wireless network setup on the untagged/default VLAN. Starting in controller version 5.12.46, you can disable this in classic mode settings, under Site, check `Enabled wireless uplink` and uncheck `Enable element adoption` then uncheck `Enabled wireless uplink` and save. Then delete the `element-` wireless network. _([UI-Glenn](https://community.ui.com/questions/UDM-Pro-When-I-enable-Guest-Control-all-non-guest-Wi-fi-clients-dont-have-internet-anymore/c2f742ab-6e7e-407a-993c-ad22f87ff6f3#answer/bf787452-32d9-4aaf-82b5-32dc47bb3768))_

**Q: How do I shutdown my UDM/UDM-Pro?**

> You can manually shutdown your device using [sysreq-trigger](https://oper.io/?p=linux:manual_restart_with_sysrq-trigger). _([Diamenz](https://community.ui.com/questions/UDM-Pro-Feature-Shutdown-not-restart-command/1dd73a5c-43cc-4bb7-93c4-84a8c8d1d13f#answer/18a21be6-30fb-417b-9c66-3c3efdbdd9ab))_
```
echo 1 > /proc/sys/kernel/sysrq 
echo s > /proc/sysrq-trigger
echo o > /proc/sysrq-trigger
```

**Q: My USG won't upgrade to the latest firmware, it says that the `image does not support the device` when I try to upgrade. How do I fix this?**

> There is an issue with the 4.4.36 USG firmware that prevents an upgrade to 4.4.44 due to a compatibility check failure. This check can be bypassed by commenting out the `exit 1` command on line `504` of `/usr/bin/ubnt-upgrade`. _([UI-JSee](https://community.ui.com/questions/USG3-Firmware-wont-upgrade-Stock-4-4-36-5146617-greater-4-4-44-5213844/37c27af4-4db2-4dbe-9d00-80bd647ea74f#answer/480c3a96-813c-4433-b362-8641367a1697))_

**Q: Why isn't the latest stable Controller version available via `apt-get update` after it's been announced on the community forum?**

> One week from the time a release goes stable (on the community forum), it will be pushed to the download site, Debian/Ubuntu/Cloud Key repos, etc. _([UBNT-MikeD](https://community.ubnt.com/t5/UniFi-Wireless/Notes-on-UniFi-releases-Stable-Candidate-Stable-repos-download/m-p/1800676/highlight/true#M203780))_

**Q: Do I have to perform a stepped version upgrade to get the latest version?**

> Nope. You can go direct from most previous versions, going back to 3.1.0, to the latest version. Note, however, that if a new patch version of the 5.6 branch is released, a newer patch version of the latest stable branch will also need to be released before you can upgrade.  _([UBNT-MikeD](https://community.ubnt.com/t5/UniFi-Routing-Switching/UniFi-SDN-Controller-5-6-40-LTS-Stable-has-been-released/m-p/2563704/highlight/true#M117245))_

**Q: Why can't I adopt a UAP-AC Gen1, UAP-AC Outdoor and/or PicoM2 device into my 5.7.x or newer Controller?**

> UniFi Controller 5.6.x will be the LTS release for the UAP-AC and UAP-AC-Outdoor models (and PicoM2). _([UBNT-APieper](https://community.ubnt.com/t5/UniFi-Updates-Blog/UAP-AC-UAP-AC-Outdoor-LTS-Announcement/ba-p/2059058))_

**Q: How do I reset my Controller admin password?**

> Connect via SSH and update the salted hash that's stored in the database. _([UBNT-MikeD](https://community.ui.com/questions/Controller-not-letting-me-change-admin-password/3837caaa-2207-4eb7-8bf2-3e9d3ee2627a#answer/ba7d53ad-4162-4895-9973-a3cfbf177e65))_
```
# this resets the password for 'admin' to 'password'
mongo --port 27117 ace --eval 'db.admin.update( { "name" : "admin" }, { $set : { "x_shadow" : "$6$9Ter1EZ9$lSt6/tkoPguHqsDK0mXmUsZ1WE2qCM4m9AQ.x9/eVNJxws.hAxt2Pe8oA9TFB7LPBgzaHBcAfKFoLpRQlpBiX1" } } )'
```

**Q: Can I use an external MongoDB server?**

> In 5.3.x (and later) this is possible and can be configured in your `system.properties` file. _([UBNT-JoeHughes](https://community.ui.com/questions/External-MongoDB-Server/d311a8f8-43b6-4aeb-859d-eefec9dc1bbc#answer/b8a080b0-d05a-493c-914c-c804709c8d4a))_
```
db.mongo.local=false
db.mongo.uri=mongodb://user:password@host:port/unifi-ace
statdb.mongo.uri=mongodb://user:password@host:port/unifi-ace_stat
unifi.db.name=unifi-ace
```

**Q: How do I update DNS hostnames after editing the hosts file on my USG?**

> You can restart dnsmasq with a force-reload and it will re-read the hosts file. _([unifimynet](https://community.ui.com/questions/How-clear-local-client-DNS-entries-registed-via-DHCP-in-USG/93e58d69-19f2-4268-8078-aba32ff21aee#answer/26824a0f-ab39-4c55-9023-9640fd45f6cb))_
```
sudo /etc/init.d/dnsmasq force-reload
```

**Q: Can I make my custom scripts persist through upgrades on the USG?**

> Yes, store them in the `/config/scripts` folder to persist across firmware upgrades. _([unifimynet](https://community.ubnt.com/t5/UniFi-Routing-Switching/HowTo-protect-your-custom-scripts-across-firmware-versions-run-a/m-p/2147592/highlight/true#M66958))_

**Q: The fans on my UniFi device are too loud, can I make them quieter?**

> Yes, by installing replacement fans from Noctura. _([osunifi](https://community.ubnt.com/t5/UniFi-Routing-Switching/Replacing-the-Fan-in-a-UniFi-Switch-24-250W-Voltage/m-p/1625801/highlight/true#M19241))_

## Helpful UBNT Articles

- [How to install the Controller](https://help.ubnt.com/hc/en-us/articles/360012282453-UniFi-How-to-Install-Upgrade-the-UniFi-Controller-Software)
- [What TCP/UDP ports are used](https://help.ubnt.com/hc/en-us/articles/218506997-UniFi-Ports-Used)
- [Intro to firewall rules on the USG](https://help.ubnt.com/hc/en-us/articles/115003173168-UniFi-USG-Firewall-Introduction-to-Firewall-Rules)
- [How to disable interVLAN routing](https://help.ubnt.com/hc/en-us/articles/115010254227-UniFi-USG-Firewall-How-to-Disable-InterVLAN-Routing)
- [Best practice for mDNS/Chromecast](https://help.ubnt.com/hc/en-us/articles/360001004034-UniFi-Best-Practices-for-Managing-Chromecast-Google-Home-on-UniFi-Network)
- [Troubleshooting Wi-Fi issues](https://help.ubnt.com/hc/en-us/articles/360012947634-UniFi-Troubleshooting-Slow-Wi-Fi-Speeds-)
- [How to view log files](https://help.ubnt.com/hc/en-us/articles/204959834-UniFi-How-to-View-Log-Files)
- [Capturing debug information and using tcpdump](https://help.ubnt.com/hc/en-us/articles/227129127-UniFi-Methods-for-Capturing-Useful-Debug-Information)
- [About the config.properties file](https://help.ubnt.com/hc/en-us/articles/205146040-UniFi-Explaining-the-config-properties-File)
- [Advanced configuration of the USG with config.gateway.json](https://help.ubnt.com/hc/en-us/articles/215458888-UniFi-USG-Advanced-Configuration)
- [How to get access to beta firmware](https://help.ubnt.com/hc/en-us/articles/204908664-How-To-Sign-Up-for-Early-Access)
- [And a lot more...](https://help.ubnt.com/hc/en-us/categories/200320654-UniFi-Wireless)
- [No, really, you need to see this...](https://help.ubnt.com/hc/en-us/categories/200320654-UniFi-Wireless)

## USG Config File Examples

[S2S VPN when public IP is on modem by JP1008](https://community.ui.com/questions/A-site-to-Site-VPN-where-one-side-of-the-USG-is-behind-NAT-/cfa4c60e-cf17-4c8c-90db-480176965790)
```
{
  "vpn": {
    "ipsec": {
      "site-to-site": {
        "peer": {
          "<usg.wan.ip.address>": {
            "authentication": {
              "id": "<modem.public.ip.address>"
            }
          }
        }
      }
    }
  }
}
```

[mDNS Repeater by SprockTech](https://community.ubnt.com/t5/UniFi-Routing-Switching/mDNS-repeater-on-USG/m-p/2561622/highlight/true#M116921)
```
{
  "service": {
    "mdns": {
      "repeater": {
        "interface": [
          "eth1.100",
          "eth1.110"
        ]
      }
    }
  }
}
```

[Disable NAT masquerade by UBNT-cmb](https://community.ubnt.com/t5/UniFi-Routing-Switching/Guide-to-disabling-NAT-on-USG/m-p/2012460/highlight/true#M52511)
```
{
  "service": {
    "nat": {                                       
      "rule": {                   
        "5999": {                        
          "exclude": "''",        
          "outbound-interface": "eth0",
          "type": "masquerade"
        }
      }
    }
  }
}
```

[Redirect DNS requests by UBNT-AdamD](https://community.ubnt.com/t5/UniFi-Routing-Switching/Reverse-NAT-Capturing-DNS-and-NTP-requests-and-redirecting/m-p/2267661/highlight/true#M80066)
```
{
   "service":{
      "nat":{
         "rule":{
            "1500":{
               "destination":{
                  "port":"53"
               },
               "inbound-interface":"eth1.5",
               "inside-address":{
                  "address":"192.168.5.1"
               },
               "protocol":"tcp_udp",
               "type":"destination"
            }
         }
      }
   }
}
```

[Static IP assignment for VPN clients based on solution shared by jdtemple911](https://community.ui.com/questions/USG-FreeRadius-and-L2TP-VPN-Static-Ip-address/017d0a4e-ed2c-43de-a152-d7e65cea23d5)
```
{  
   "service":{  
      "radius-server":{  
         "user":{  
            "bob":{  
               "ip-address":"192.168.10.10"
            }
         }
      }
   }
}
```

## Quick Tips and Tricks
[Use MongoDB 3.6.x or newer by bkohler](https://community.ubnt.com/t5/UniFi-Routing-Switching/MongoDB-3-6/m-p/2204064/highlight/true#M73372)
```
mv /usr/bin/mongod /usr/bin/mongod.bin
touch /usr/bin/mongod
chmod +x /usr/bin/mongod
vi /usr/bin/mongod
```
/usr/bin/mongod:
```
#!/bin/bash
cleaned_args=$(echo $* | sed -e 's/--nohttpinterface//')
/usr/bin/mongod.bin ${cleaned_args}
```

***

[Delete a ghost admin account by SprockTech](https://community.ubnt.com/t5/UniFi-Routing-Switching/Two-problems-with-Cloud-Access-I-can-t-figure-out/m-p/2619083/highlight/true#M125569)
```
mongo --port 27117 ace --eval 'db.admin.deleteOne({"email": "example@email.com"})'
```

***

[Clear invalid “connectivity” settings in the database by SprockTech](https://community.ubnt.com/t5/UniFi-Wireless/Wireless-uplink-hidden-on-Debian-9-controller-but-not-Windows/m-p/2661429/highlight/true#M363007)
```
mongo --port 27117 ace --eval 'db.setting.deleteMany({key: "connectivity", site_id:{$exists: false}})'
```

## Advanced Walkthroughs
- [Multiple WAN IPs mapped to different destinations](https://community.ubnt.com/t5/UniFi-Routing-Switching/USG-Pro-Multiple-WAN-IPS-mapped-to-various-internal-locations/m-p/1770942/highlight/true#M29969) by ACoghlan
- [Install PIM for Lutron and Control4](https://community.ui.com/questions/Unifi-Made-Control4-s-Do-Not-Use-List-PIM-Support/dceb1f03-dab9-4215-ab3b-5b7061c9816e#answer/ba43d01e-765c-402c-8940-af32cf6fe950) by feitoitav
- [OpenVPN setup on the USG](https://community.ubnt.com/t5/UniFi-Routing-Switching/How-To-OpenVPN-Server-Configuration-on-the-USG/m-p/1683424/highlight/true#M22903) by appleguru
- [OpenVPN setup with RADIUS auth](https://gist.github.com/jcconnell/ec3c942c818a571d97f5ceaf954a37b0) by jcconnell

## Community Projects
- [REHL/CentOS package](https://community.ubnt.com/t5/UniFi-Wireless/Unofficial-RHEL-CentOS-UniFi-Controller-rpm-packages/m-p/2629864/highlight/true#M355546) by hobbes1069
- [Raspberry Pi install guide](https://community.ubnt.com/t5/UniFi-Routing-Switching/Step-By-Step-Tutorial-Guide-Raspberry-Pi-with-UniFi-controller/m-p/2470231/highlight/true#M105133) by SmokingCrop
- [Docker project](https://github.com/goofball222/unifi) by goofball222
- [API browser tool in PHP](https://github.com/Art-of-WiFi/UniFi-API-browser) by sloofmaster
- [API browser tool in Python](https://github.com/brontide/unifiapi) by brontide
- [JSON config builder tool](https://github.com/florisvdk/unifi-json-tool) by florisvdk
- [Signal and throughput tests](https://community.ubnt.com/t5/UniFi-Wireless-Beta/UniFi-Signal-and-Throughput-Tests/m-p/2192979/highlight/true#M61417) by Jardin_Espanol
- [DNS-based ad blocking](https://community.ubnt.com/t5/UniFi-Routing-Switching/HowTo-Ad-blocking-using-dnsmasq-d-instead-of-etc-hosts/m-p/2143511/highlight/true#M66463) by unifimynet
- [Multiple WAN IP config tool](https://community.ubnt.com/t5/UniFi-Routing-Switching/Tool-Map-Multiple-WAN-IP-to-Local-IPs-on-USG/m-p/2135356/highlight/true#M65469) by cody-code

## Misc
- [UniFi inform protocol notes](https://github.com/jk-5/unifi-inform-protocol)
- [More UniFi inform protocol notes](https://github.com/mcrute/ubntmfi/blob/master/inform_protocol.md)
- [Decrypt UNF backup files](https://github.com/zhangyoufu/unifi-backup-decrypt)