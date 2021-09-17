## Connecting to a Network

To connect to a network, you'll need to know a few things:

* Your Primary DNS (Domain Name Service) server
* Your Secondary DNS server, if you have one
* Whether your network uses DHCP or not. If your network does not use DHCP, you will also need to know:
    * Your computer's IP address
    * The network's netmask (usually 255.255.255.255 or 255.255.255.0)

On the desktop, double-click the **Preferences** icon. The Preferences window is displayed. Double-click the **Network** icon. The Network Preferences window is displayed:

[[/images/networking/network_prefs.png|Networking Preferences Window]]

In the **Host** field, type a name for this computer. This field is optional.

The **Domain** field is optional; if you want, you can type in the name of the network.

In the **Primary DNS** field, type in the name of your primary Domain Name Server. This is often 192.168.1.1.

If your network has a **secondary DNS**, enter it in the Secondary DNS field.

If the **Network Interfaces** field is blank, no network card was found in your PC, and you won't be able to get online. If a network card was found, it will be displayed as eth0. Select it and click the **Modify** button. The **Network Interface** window is displayed.

If your network uses DHCP, click the **Use DHCP** checkbox, then close the window. DHCP is a service that allows the computer to request its IP address and netmask from the DNS server. With this checkbox checked, all the information in this window will be received from the DNS server, so all the fields are disabled.

If your network does not use DHCP, enter this computer's IP address in the **IP Address** field, and the network's netmask in the **Netmask** field, then close the window.

Click the **Apply** button to save the changes you've made to your network preferences. You should now be connected to the network.

On the command line, you must edit _/atheos/sys/net_init.sh_ so it looks like:

    #!bin/sh
    ifconfig eth0 inet [your_ip] netmask [your_mask]
    route add net [your_ip] mask 0.0.0.0 gw [your_gateway]

and _/etc/resolv.conf_ as follows:

    nameserver [primary_dns]
    nameserver [secondary_dns]

and then just reboot or run _/atheos/sys/net_init.sh_.

## Enabling the telnet server

Telnetd runs, but is not available by default on Syllable. To enable telnet connections, type the following in a terminal window:

    $ cd /usr/inetutils/etc/
    $ jed inetd.conf

(Replace "jed" with whichever text editor you prefer. AEdit for example.)

Now scroll on down and you'll see the line:

    #telnet stream tcp nowait root /usr/inetutils/libexec/in.telnetd in.telnetd

Delete the `#` character to uncomment the line, so that it looks like this:

    telnet stream tcp nowait root /usr/inetutils/libexec/in.telnetd in.telnetd

Save the file, and then enter the following in the terminal window:

    $ kill_all inetd inetd
    $ inetd
This restarts inetd. Now telnet to Syllable will work, but be warned, there will be no username or password requested, and you will always log in as root. So, how about installing sshd instead? ;-)