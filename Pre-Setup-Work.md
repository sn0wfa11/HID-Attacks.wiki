After setting up the prerequisites, you will need to plan out a few things before getting started in building your own HID attacks. 

For this wiki, I am going to assume that you are using Kali Linux. Most Linux distributions will have the same or similar commands. I will not be covering using the Metasploit Framework in Windows.

## Listener IP Addresses and Ports
First, plan out IP addresses and ports to setup listeners for reverse connections. Personally, I prefer high order TCP ports (< 10000) since they are less likely to get scanned. However, these ports can sometimes be blocked by firewalls, so plan accordingly. (More on this later.) If you are planning on listening for connections outside of your home/office network, you will likely need to setup port forwarding on your router/NAT to direct incoming traffic from your public IP to your Kali machine.

For this wiki, I will be using the following IP and port setup for listeners:

```
IP Address: 192.168.1.101
Ports: 13002 to 13008 (TCP)
```

_If the above information foreign to you, then this is where you need to stop and get some background information on Internet Protocol (IP) networks before proceeding with this project. See the background information page for resources. (To be added soon)._

***
## Webserver IP Address and Port (Optional)
For the wiki example, I am going to host most of the actual payloads on a web server (Apache2) on Kali. This shortens the time it takes for the Teensy to type out its payload.

You can use the standard port 80 if you want. However, it is more likely to get scanned.

```
IP Address: 192.168.1.101
Port: 12056
```

***

Next, we will move to [payload selection.](https://github.com/jhale85446/HID-Attacks/wiki/Metasploit-Payload-Selection)