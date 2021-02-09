## This is a temporary page, will be deleted
Assuming host interface `eno49` and the MicroVM's tap name is `5_tap`
```
sudo iptables -t nat -A POSTROUTING -o eno49 -j MASQUERADE
sudo iptables -A FORWARD -i 5_tap -o eno49 -j ACCEPT
sudo iptables -A FORWARD -o 5_tap -i eno49 -j ACCEPT
sudo iptables -A FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

To list the relevant iptables rules:
```
sudo iptables-save | grep ELATED,ESTABLISHED && sudo iptables-save | grep 5_tap && sudo iptables-save | grep eno49
```