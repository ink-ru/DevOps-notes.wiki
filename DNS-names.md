<!-- 
https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax
-->

## Resolveconf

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

To check:

`resolvconf -l`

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

systemctl status systemd-resolved