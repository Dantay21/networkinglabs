                                              Small Office Network — Router-on-a-Stick and Layer 2 Security

I built this network in Cisco Packet Tracer to get more hands-on practice with the topics I covered while preparing for my CCNA. The idea was to set up a small office with separate VLANs for IT, Marketing and HR, configure DHCP for each department and secure the switches. I also added SSH so the switches can be managed remotely.
Topology
- 1 Cisco ISR4321 router
- 2 Cisco 2960 switches
- 6 PCs (2 per department)

I used a trunk between the router and SW1 because traffic from all three VLANs needs to reach the router. The connection between SW1 and SW2 is an access link in VLAN 30 since HR is the only department connected to SW2.

 SW1
- G0/2: Trunk to R1, carrying VLANs 10, 20 and 30 (native VLAN 110).
- G0/1: Access port connecting to SW2 (VLAN 30).
- Fa0/1–2: VLAN 10.
- Fa0/3–4: VLAN 20.
- All unused ports are shut down.
  
SW2
- G0/1: Access port connecting to SW1 (VLAN 30).
- Fa0/1–2: VLAN 30.
- All unused ports are shut down.

                                                          SSH
Both switches have the domain smallOffice.com, a local admin account and an enable secret. The VTY lines use login local and transport input ssh.

username "admin" secret "Admin1"

password for executable privilege is "entry"  

  
                                                IP addressing
I used VLSM to divide the 192.168.176.0/24 network into two /27 subnets and a /29 subnet.

10	192.168.176.0/27	255.255.255.224	192.168.176.1	192.168.176.5–30
20	192.168.176.32/27	255.255.255.224	192.168.176.33	192.168.176.37–62
30	192.168.176.64/29	255.255.255.248	192.168.176.65	192.168.176.67–70

R1 handles both inter-VLAN routing and DHCP. I created a subinterface for each VLAN on G0/0/0:
I configured a DHCP pool for each subnet and excluded the following addresses so they wouldn't be assigned to PCs:
192.168.176.0-192.168.176.4, 192.168.176.32-192.168.176.36, 192.168.176.64-192.168.176.66
Each pool uses its corresponding router subinterface as the default gateway and smallOffice.com as its domain name. There is no separate DNS server in this lab.

                                                Switch security
- Port security: Sticky MAC learning with a maximum of one MAC address per PC-facing port. The violation mode was left at its default (shutdown).
- DHCP snooping: Enabled for VLANs 10, 20 and 30 on SW1 and VLAN 30 on SW2 to block rogue DHCP server messages.
- DHCP rate limiting: Set to 10 DHCP messages per second on all six PC-facing ports to help mitigate DHCP starvation.
- Dynamic ARP Inspection (DAI): Enabled on the same VLANs as DHCP snooping to validate ARP messages against the DHCP snooping binding table.
- Native VLAN: Changed to VLAN 110 on the router-facing trunk. Only VLANs 10, 20 and 30 are allowed on this trunk.
- PortFast and BPDU Guard: Enabled on all PC-facing ports.
- Unused ports: Administratively shut down.

                                                          SSH
Both switches have the domain smallOffice.com, a local admin account and an enable secret. The VTY lines use login local and transport input ssh.


An issue I ran into

After enabling DHCP snooping, the PCs stopped getting IP addresses and the DHCP snooping binding table was empty.
I found that disabling Option 82 insertion on both switches using no ip dhcp snooping information option resolved the issue without having to disable DHCP snooping.

I kept the scope of this lab small so I could focus on switching, IP addressing, security and troubleshooting.
