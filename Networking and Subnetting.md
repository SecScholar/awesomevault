# Network Architecture & Subnetting Guide
**Date:** December 03, 2025
**Context:** Home Lab (Proxmox / OPNsense / VLANs)

## 1. Anatomy of the `192.168.x.x` Address

When you see an address like `192.168.1.50`, you are looking at a **Class C** Private Network address.

### The Historical Classes
Before modern networking (CIDR), IP addresses were strictly divided into classes based on their first number (octet).

| Class | Range | Intent | Supports |
| :--- | :--- | :--- | :--- |
| **Class A** | `1.0.0.0` - `126.255.255.255` | Massive Organizations | 16 Million Hosts |
| **Class B** | `128.0.0.0` - `191.255.255.255` | Medium Companies | 65,534 Hosts |
| **Class C** | `192.0.0.0` - `223.255.255.255` | Small Networks (You are here) | 254 Hosts |

### The "Private" Twist (RFC 1918)
Not all Class C addresses are for home use. The specific range `192.168.0.0` to `192.168.255.255` is reserved by **RFC 1918**.
* **Non-Routable:** These addresses do not exist on the public internet. If you try to send data to `192.168.1.1` across the web, backbone routers will drop it immediately.
* **NAT (Network Address Translation):** Your OPNsense router translates all your internal `192.168...` requests into your single Public WAN IP provided by your ISP.

---

## 2. Subnetting: The "Pizza" Analogy

Subnetting is the art of slicing a network into smaller pieces. We define the size of the slice using a **Subnet Mask** (or CIDR notation).

### The Standard Home Slice: `/24`
Most home routers default to `255.255.255.0`, which is written as `/24`.

* **IP:** `192.168.1.5`
* **Mask:** `255.255.255.0`

This mask tells the computer:
1.  **Network Portion:** The first 3 numbers (`192.168.1`) are the "Street Name". All devices on this street must match these numbers.
2.  **Host Portion:** The last number (`.5`) is the "House Number". This is unique to the device.

### How to Calculate Available Addresses
The math is binary ($2^n$), but here is the practical calculation for a standard Class C (`/24`) network:

$$\text{Total Addresses} = 256 \quad (0 \text{ through } 255)$$

However, you lose 2 addresses in every network, no matter what:
1.  **The Network ID (`.0`):** Identifies the network itself.
2.  **The Broadcast Address (`.255`):** Used to shout to everyone on the network.

$$\text{Usable Hosts} = 256 - 2 = \mathbf{254}$$

---

## 3. Expanding the Limits: VLANs and Supernetting

You asked: *"How many addresses can I use for VLANs?"*
The answer is effectively **infinite** for a home lab.

### Breaking the Class C Limit
Just because your main router uses `192.168.1.x` doesn't mean your VLANs have to. OPNsense allows you to create **distinct** networks using completely different classes.

#### The "Big Three" Private Blocks
You can mix and match these on the same OPNsense box:

1.  **The Class A Block (`10.0.0.0/8`):**
    * Range: `10.0.0.0` to `10.255.255.255`
    * **Capacity:** 16,777,214 IP addresses.
    * *Use Case:* Great for Labs because `10.10.10.x` is faster to type than `192.168.50.x`.

2.  **The Class B Block (`172.16.0.0/12`):**
    * Range: `172.16.0.0` to `172.31.255.255`
    * **Capacity:** 1,048,574 IP addresses.
    * *Use Case:* Often used for Docker containers or Guest Networks.

3.  **The Class C Block (`192.168.0.0/16`):**
    * Range: `192.168.0.0` to `192.168.255.255`
    * **Capacity:** 65,534 IP addresses (split into 256 subnets).

### Practical VLAN Segmentation Strategy
In your OPNsense setup, you act as the "ISP" for your VLANs. You can assign a whole subnet to each VLAN.

| VLAN ID | Subnet CIDR | Usable IPs | Purpose |
| :--- | :--- | :--- | :--- |
| **VLAN 1** | `192.168.50.0/24` | 254 | Home Devices / Wi-Fi |
| **VLAN 10** | `10.10.10.0/24` | 254 | Proxmox Lab |
| **VLAN 20** | `10.10.20.0/24` | 254 | Kubernetes Cluster |
| **VLAN 30** | `172.16.30.0/24` | 254 | IoT (Cameras/Thermostats) |

**Total Capacity in this setup:** 1,016 usable addresses across 4 networks. OPNsense routes traffic between them seamlessly.

---

## 4. CIDR Cheat Sheet (Subnet Reference)

Use this table when deciding how large to make a network.

| CIDR | Subnet Mask | Usable Hosts | Typical Use |
| :--- | :--- | :--- | :--- |
| **/32** | `255.255.255.255` | 1 | A single specific IP (Firewall rule) |
| **/30** | `255.255.255.252` | 2 | Point-to-Point link (Router to Router) |
| **/29** | `255.255.255.248` | 6 | Small block of Static Public IPs |
| **/24** | `255.255.255.0` | **254** | **Standard LAN / VLAN** |
| **/23** | `255.255.254.0` | 510 | Medium Office (Combines two /24s) |
| **/16** | `255.255.0.0` | 65,534 | Massive Campus Network |
| **/8** | `255.0.0.0` | 16 Million | ISP / Major Enterprise |

## 5. Summary for Your Lab
1.  **Your "Home" Network:** Likely Class C (`192.168.x.x`). Good for 254 devices.
2.  **Your "Lab" Network:** Can be Class A (`10.x.x.x`).
3.  **Gateway Rule:** A gateway (OPNsense) must have an IP address inside the subnet it serves.
    * *If VLAN is `10.10.10.x`, Gateway must be `10.10.10.1`.*
4.  **Routing:** OPNsense connects these different "Classes" together. You do not need to do any math to make them talk; the router handles the translation between Class C and Class A automatically.