In order to wireless connect displays, referee tablets, and the admin panel, the FMS's wifi network must be enabled.

Make sure the FMB is connected to the internet using Ethernet. Then. log in to the FMB using ssh or locally with the username `pi` and the password `raspberry`.

Next, run the following commands in the terminal to install the required packages:
``` sh
sudo apt-get update
sudo apt-get install dnsmasq hostapd
sudo systemctl stop dnsmasq
sudo systemctl stop hostapd
```

Now, reboot to save the setings
```sh
sudo reboot
```
Next, make sure you are in the ThriftyField repo's folder, then run:
```sh
bash ./enablewifi.sh
```

You will be presented with the nano editor. When you need to save your changes, hold the **CTRL** key, then, one at a time, press **O M X***.

Go to the end of the first file that opens, then edit it so it looks like the following:
```
interface wlan0
    static ip_address=110.10.100.1/24
    nohook wpa_supplicant
```

In the next file, find the line that starts with `#DAEMON_CONF`, and replace it with this:
```
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

In the next file, uncomment this line:
```
net.ipv4.ip_forward=1
```

In the final file, just above the `exit 0`, add this line:
```
iptables-restore < /etc/iptables.ipv4.nat
```

You have finished the configuration of the Field's network!

# Connecting to the network
A new wifi network will now be visible with the name `FieldNet` Use the password `5k24ThriftyField` to log in.