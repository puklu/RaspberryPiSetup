This is a guide on how to set uo your Raspberry Pi using just an ethernet cable to connect to the Pi. You dont need any monitor and keyboard for the Pi.

# Pre-requisites

- Raspberry Pi (with SD card)
- Ethernet Cable

# 0. Initial Goal
- Raspberry Pi connected to laptop via Ethernet
- Laptop to act as a router / DHCP / NAT
- Pi to receive internet from laptop
- Enable wifi on the Pi.
- Also: WiFi profiles, hotspot, new user, hostname

 # 0.1
 - Find out the ethernet interface for the laptop using `ip link` (`eno1` in this case) since we are using ethernet cable to connect to the RPi. The etherne tshould show `UP` somewhere when the cable between the laptop and Pi is connected. `ip addr show eno1` will show more details about the specific inteface, like the IP address assigned to it.
 - Use the following to set up a static ip address for the ethernet interface if you need it:
   ```
   #setting address 192.168.10.1 with subnet 255.255.255.0
   sudo ip addr add 192.168.10.1/24 dev eno1 
   sudo ip link set eno1 up
	```

- Flash the Pi's SD card with an OS. **Do not change any default username and password, for some reason it never works out (unless you probably will use a montitor and keyboard with the Pi**. While flashing the Pi's SD card with an OS, enable ssh or  create an empty `ssh` file at the root of the filesystem later on to be able to ssh into the Pi.
- Create a `dhcpcd.conf` file  at the root of the filesystem with the following contents so that the Pi has a static IP:
  	```
	  interface eth0
	  static ip_address=192.168.10.2/24
	  static routers=192.168.10.1
	  static domain_name_servers=8.8.8.8
	```

- Now the laptop's ethernet has a static IP `192.168.10.1` and Pi has a static IP `192.168.10.2`, both of the are on the same subnet. So when a cable is connected between the two, you should be able to ssh into the Pi, though the Pi won't have any internet yet.

Note: This did not work for me. I had to switch to NetworkManager (`nmcli`) to be able to make any communication work between the two probably because both NetworkManager and dhcpcd tried to control the same interface!? Probably because the Raspberry Pi OS prefers NetworkManager?


------------------------------------------
- What is NAT (Network Address Translation)?

  	NAT is when a device, usually a router, or in your case the laptop, takes traffic from one network and translates it so it can go out to another network. Put simply, NAT lets multiple devices share a single internet connection. Without NAT,  Laptop refuses to forward packets because the Pi’s IP is private (10.42.0.x). Internet routers do not know how to return packets directly to the Pi. Laptop rewrites where the packets came from.
  ```
  Outgoing packet (from Pi):
	Source: 10.42.0.91
	Destination: 8.8.8.8
  ```

  Laptop rewrites it to:
  ```
  Source: 195.161.156.225  (laptop's WiFi IP)
  Destination: 8.8.8.8
  ```

	The world sees it as coming from your laptop.
	```Incoming reply:
		8.8.8.8 → 195.161.156.225
	```		


	Laptop uses NAT tables to send it back to the Pi:
	```
	8.8.8.8 → 10.42.0.91
	```
-----------------------------------------------------


# 1. Laptop: Set up a NAT + DHCP server using dnsmasq 

- Laptop’s Ethernet port had no DHCP server. That meant:
	- The pi would not receive an IP address
	- so you cannot SSH into it
	- Rpi can't get internet

	Ethernet by default does not assign IP addresses automatically, unless a DHCP server exists on that interface. So without dnsmasq (DHCP server) the Pi would not be assigned and IP address by the laptop.

- NAT allows: 
	Pi → Laptop Ethernet → Laptop WiFi → Internet
      So the laptop acts like a router.
	- The Pi sends packets to the laptop.
	- Laptop rewrites packets and sends them to the WiFi network.
	- Replies returned back through the laptop to the Pi.
- Laptop has to function as:

 Role | 	Provided by 
|-------|---------------|
DHCP server |	dnsmasq
Gateway (router) | NAT rules
DNS resolver |	dnsmasq (optional)
Bridge to WiFi	| NetworkManager 

- `sudo apt install dnsmasq`
  
- In file `/etc/dnsmasq.d/pi-dhcp.conf` paste the following
  ```
  interface=eno1
  bind-interfaces
  dhcp-range=192.168.10.100,192.168.10.200,12h
  ```

	- You can also run dnsmasq temporarily to be able to assign an IP to the Pi so that you can quickly ssh into it and set up a static ip:
	```
	sudo dnsmasq --interface=eno1 --bind-interfaces --dhcp-range=192.168.10.100,192.168.10.200,12h
	
	```
- Unplug and plug the ethernet cable into the Pi. Check for IP address assigned to Pi using
  ```
  arp -a
  nmcli device status
  ```
  , lets say it is `192.168.10.113`

 - You can ssh into the Pi using this address at this point
    `ssh pi@192.168.10.113` using the default Pi credentials but it can't access internet through the laptop yet.

 - On the laptop, run:
	```
	sudo nmcli connection add type ethernet \
	ifname eno1 con-name shared-eth0 \
	ipv4.method shared ipv6.method ignore
	```
	
	This tell the NetworkManager to:
	- Create a new Ethernet connection named `shared-eth0`
	- Enable ipv4.method shared, which:
		- Automatically starts a DHCP server
		- Automatically sets up NAT
		- Automatically enables IP forwarding
		- Automatically configures firewall rules
		
	This is NetworkManager’s automatic Internet sharing mode.

	- This replaces all of this manually:
		- dnsmasq
		- iptables
		- sysctl ip forwarding
		- DHCP server setup

# 2. Remove NetworkManger static IP settings from Pi:
			  
- `ssh` into the PI, remove NetworkManger static IP settings:
  	```
	sudo nmcli connection modify "Wired connection 1" ipv4.addresses ""
	sudo nmcli connection modify "Wired connection 1" ipv4.gateway ""
	sudo nmcli connection modify "Wired connection 1" ipv4.dns ""
	sudo nmcli connection modify "Wired connection 1" ipv4.method auto
	```

  Reactivate:
  ```
  sudo nmcli connection up "Wired connection 1"
	```

# 3. Update Pi

- You probably have internet on the Pi now. Lets first fix the time on Pi otherwise APT would be broken:
  ```
  sudo timedatectl set-ntp true
  sudo timedatectl set-timezone <timezone>
  sudo timedatectl status
  ```

- Update the PI
    ```
	sudo apt update
	sudo apt full-upgrade -y
	```

# 4. Enable wifi on the Pi
- Lets also enable the wifi on the Pi. Check status
  ```
  rfkill list
  ```
  It probably shows soft block

  Unblock it:
  ```
  sudo rfkill unblock wifi
  ```

- Lets connect it to wifi, lets say a hotpot form the phone
	  Scan:
  ```
  nmcli device wifi list
	```

	Connect:
   ```
	sudo nmcli device wifi connect "HOTSPOT_NAME" password "HOTSPOT_PASS"
	```
 	or
	```
	sudo nmcli device wifi connect "YourSSID" password "YourPassword"
	sudo nmcli connection show
	sudo nmcli connection modify "YourSSID" ipv4.method auto
	sudo nmcli connection up "YourSSID"
	```

	You can add multiple wifi profiles for the Pi to connect automatically to:


	Test ssh from laptop to Pi over hotspot:
		Connect the laptop to the same hotspot and
    ```
	ssh pi@raspberrypi.local
    ```
	This should work!

# 5. Change credentials

- On the Pi, lets change all the default credentials:
	- Change the default password
	  ```
	  passwd
	  ```
	  
  	- Create a new user

	  ```
		sudo adduser <newusername>
		sudo usermod -aG sudo <newusername>
	  ```

  	- Log in as new user and remove the old user (**Warning:** Only do this after a new sudo user exists)
	  ```
		 sudo deluser --remove-home pi
	  ```

	- Change hostname
	  ```
	  sudo hostnamectl set-hostname <newhostname>
	  ```