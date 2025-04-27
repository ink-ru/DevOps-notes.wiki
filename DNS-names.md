<!-- 
https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax
-->

## Resolveconf

https://wiki.debian.org/resolv.conf

sudo apt install resolvconf


```bash
sudo systemctl status resolvconf
```

If not installed :no_entry_sign:
<!--
https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md
-->

```bash
sudo systemctl enable resolvconf
```
Edit /etc/rsolve.conf

```
resolvconf --enable-updates
resolvconf -u
```

To check:

`resolvconf -l`

/etc/resolvconf/resolv.conf.d/head


***

## dnsmasq

`echo -e "\n8.8.8.8\n"  >> /etc/resolv.dnsmasq.conf`

`sudo service dnsmasq restart`

Edit _/etc/dnsmasq.conf_ add:

`resolv-file=/etc/resolv.dnsmasq.conf`

> [!NOTE]
> :no_entry: Disable to use resolve.conf
> In config &mdash; _/etc/NetworkManager/NetworkManager.conf_ comment line:
>`dns=dnsmasq`

## systemd-resolved


`sudo apt install openvpn-systemd-resolved`

https://github.com/jonathanio/update-systemd-resolved 

https://github.com/WGH-/openvpn-update-resolv-conf/blob/master/update-systemd-network.sh 


systemctl status systemd-resolved

```
[Resolve]

MulticastDNS=no
LLMNR=no

DNS=1.1.1.1  8.8.4.4
FallbackDNS=8.8.8.8
Domains=~.
```

systemctl restart systemd-resolved
resolvectl status