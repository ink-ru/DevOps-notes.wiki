### Resolve
rsolve.conf

### dnsmasq

`echo -e "\n8.8.8.8\n"  >> /etc/resolv.dnsmasq.conf`

`sudo service dnsmasq restart`

Edit _/etc/dnsmasq.conf_ add:

`resolv-file=/etc/resolv.dnsmasq.conf`

> [!NOTE]
> Disable to use resolve.conf
> In config &mdash; _/etc/NetworkManager/NetworkManager.conf_ comment line:
>`dns=dnsmasq`
