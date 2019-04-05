## FAQs
Do you have questions? Do you feel that they are of the "frequent" variety? If so, then feel free to peruse this fine list of questions to see if you can find an answer.

- Q: Why isn't the latest stable Controller version available via `apt-get update` after it's been announced on the community forum?

  - A: **One week from the time a release goes stable (on the community forum), it will be pushed to the download site, Debian/Ubuntu/Cloud Key repos, etc.**
    - [Original answer by UBNT-MikeD](https://community.ubnt.com/t5/UniFi-Wireless/Notes-on-UniFi-releases-Stable-Candidate-Stable-repos-download/m-p/1800676/highlight/true#M203780)

- Q: Do I have to perform a stepped version upgrade to get the latest version?

  - A: **Nope. You can go direct from most previous versions going back to 3.1.0 to the latest version.**
    - [Original answer from UBNT-MikeD](https://community.ubnt.com/t5/UniFi-Routing-Switching/UniFi-SDN-Controller-5-6-40-LTS-Stable-has-been-released/m-p/2563704/highlight/true#M117245)

- Q: Why can't I adopt a UAP-AC Gen1, UAP-AC Outdoor and/or PicoM2 device into my 5.7.x or newer Controller?

  - A: **UniFi Controller 5.6.x will be the LTS release for the UAP-AC and UAP-AC-Outdoor models (and PicoM2).**
    - [Original answer by UBNT-APieper](https://community.ubnt.com/t5/UniFi-Updates-Blog/UAP-AC-UAP-AC-Outdoor-LTS-Announcement/ba-p/2059058)

- Q: Help, I can't login! How do I reset my Controller admin password?

  - A: **Update the salted hash that's stored in the database.**
    - [Original answer by UBNT-MikeD](https://community.ubnt.com/t5/UniFi-Wireless/Controller-not-letting-me-change-admin-password/m-p/1560546/highlight/true#M160088)

- Q: Can I use an external MongoDB server?

  - A: **In 5.3.x (and later) this is possible and can be configured in your system.properties file.**
    - [Original answer by UBNT-JoeHughes](https://community.ubnt.com/t5/UniFi-Wireless/External-MongoDB-Server/m-p/1711073/highlight/true#M188357)

- Q: How do I clear old hostnames from the hosts file on my USG?

  - A: **You can restart dnsmasq with a force-reload and it will re-read the hosts file.**
    - [Original answer by unifimynet](https://community.ubnt.com/t5/UniFi-Routing-Switching/How-clear-local-client-DNS-entries-registed-via-DHCP-in-USG/m-p/2178760/highlight/true#M70380)

## Helpful UBNT Articles

- [Installing the Controller](https://help.ubnt.com/hc/en-us/articles/360012282453-UniFi-How-to-Install-Upgrade-the-UniFi-Controller-Software)
- [TCP/UDP ports used](https://help.ubnt.com/hc/en-us/articles/218506997-UniFi-Ports-Used)
- [Intro to firewall rules](https://help.ubnt.com/hc/en-us/articles/115003173168-UniFi-USG-Firewall-Introduction-to-Firewall-Rules)
- [Disable interVLAN routing](https://help.ubnt.com/hc/en-us/articles/115010254227-UniFi-USG-Firewall-How-to-Disable-InterVLAN-Routing)
- [Best practice for mDNS/Chromecast](https://help.ubnt.com/hc/en-us/articles/360001004034-UniFi-Best-Practices-for-Managing-Chromecast-Google-Home-on-UniFi-Network)
- [Troubleshooting Wi-Fi](https://help.ubnt.com/hc/en-us/articles/360012947634-UniFi-Troubleshooting-Slow-Wi-Fi-Speeds-)
- [How to view log files](https://help.ubnt.com/hc/en-us/articles/204959834-UniFi-How-to-View-Log-Files)
- [Capturing debug information, using tcpdump](https://help.ubnt.com/hc/en-us/articles/227129127-UniFi-Methods-for-Capturing-Useful-Debug-Information)
- [About the config.properties file](https://help.ubnt.com/hc/en-us/articles/205146040-UniFi-Explaining-the-config-properties-File)
- [Advanced configuration with JSON file](https://help.ubnt.com/hc/en-us/articles/215458888-UniFi-USG-Advanced-Configuration)
- [And a lot more...](https://help.ubnt.com/hc/en-us/categories/200320654-UniFi-Wireless)
- [No, really, you need to see this...](https://help.ubnt.com/hc/en-us/categories/200320654-UniFi-Wireless)

## USG Config File Examples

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

## Tips and Tricks
- [Use MongoDB 3.6.x or newer](https://community.ubnt.com/t5/UniFi-Routing-Switching/MongoDB-3-6/m-p/2204064/highlight/true#M73372) by bkohler
- [Delete a stuck admin account](https://community.ubnt.com/t5/UniFi-Routing-Switching/Two-problems-with-Cloud-Access-I-can-t-figure-out/m-p/2619083/highlight/true#M125569) by SprockTech
- [Clear invalid “connectivity” settings in the database](https://community.ubnt.com/t5/UniFi-Wireless/Wireless-uplink-hidden-on-Debian-9-controller-but-not-Windows/m-p/2661429/highlight/true#M363007) by SprockTech

## Advanced Stuff
- [Multiple WAN IPs mapped to different destinations](https://community.ubnt.com/t5/UniFi-Routing-Switching/USG-Pro-Multiple-WAN-IPS-mapped-to-various-internal-locations/m-p/1770942/highlight/true#M29969) by ACoghlan
- [Install PIM for Lutron and Control4](https://community.ubnt.com/t5/UniFi-Routing-Switching-Feature/Add-PIM-support-on-USG/idc-p/2609519/highlight/true#M6447) by feitoitav

## Community Projects
- [REHL/CentOS package](https://community.ubnt.com/t5/UniFi-Wireless/Unofficial-RHEL-CentOS-UniFi-Controller-rpm-packages/m-p/2629864/highlight/true#M355546) by hobbes1069
- [Raspberry Pi install guide](https://community.ubnt.com/t5/UniFi-Routing-Switching/Step-By-Step-Tutorial-Guide-Raspberry-Pi-with-UniFi-controller/m-p/2470231/highlight/true#M105133) by SmokingCrop
- [Docker project](https://github.com/goofball222/unifi) by goofball222
- [API browser tool](https://github.com/Art-of-WiFi/UniFi-API-browser) by sloofmaster
- [JSON config builder tool](https://github.com/florisvdk/unifi-json-tool) by florisvdk
- [Signal and throughput tests](https://community.ubnt.com/t5/UniFi-Wireless-Beta/UniFi-Signal-and-Throughput-Tests/m-p/2192979/highlight/true#M61417) by Jardin_Espanol
- [DNS-based ad blocking](https://community.ubnt.com/t5/UniFi-Routing-Switching/HowTo-Ad-blocking-using-dnsmasq-d-instead-of-etc-hosts/m-p/2143511/highlight/true#M66463) by unifimynet
- [Multiple WAN IP config tool](https://community.ubnt.com/t5/UniFi-Routing-Switching/Tool-Map-Multiple-WAN-IP-to-Local-IPs-on-USG/m-p/2135356/highlight/true#M65469) by cody-code

## Misc
- [UniFi inform protocol notes](https://github.com/jk-5/unifi-inform-protocol)
- [Decrypt UNF backup files](https://github.com/zhangyoufu/unifi-backup-decrypt)