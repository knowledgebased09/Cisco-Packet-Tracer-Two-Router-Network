# Cisco Packet Tracer Two-Router Network

A two-router networking lab for practicing IPv4 addressing, routing and connectivity troubleshooting.

**Verification status:** Original PKT supplied by the project author; internal configuration and connectivity have not been independently verified. The addressing and static routing examples below are illustrative, not extracted from the PKT.

## Files
- [Packet Tracer project](packet-tracer/two-router-network.pkt)
- [Step-by-step documentation](docs/Two-Router-Network-Documentation.docx)
- [R1 example configuration](configs/R1-example.txt)
- [R2 example configuration](configs/R2-example.txt)

## Example topology
```text
PC1 --- SW1 --- R1 --- R2 --- SW2 --- PC2
```

## Example addressing
| Device | IP | Prefix | Gateway |
|---|---|---|---|
| R1 LAN | 192.168.10.1 | /24 | — |
| R1 WAN | 10.0.0.1 | /30 | — |
| R2 WAN | 10.0.0.2 | /30 | — |
| R2 LAN | 192.168.20.1 | /24 | — |
| PC1 | 192.168.10.10 | /24 | 192.168.10.1 |
| PC2 | 192.168.20.10 | /24 | 192.168.20.1 |

## Steps

### 1. Aim and scope
Design and configure a two-router IPv4 network in Cisco Packet Tracer and test communication between separate LANs. The supplied PKT is preserved unchanged. The following is a reproducible example, not an extraction of its actual configuration. Verify the original topology before applying any commands.

### 2. Inspect the original project
Open Packet Tracer 8.2.2 (the previously stated version), select File > Open, and open packet-tracer/two-router-network.pkt. Identify router models, interface names, switches, PCs and link types. On each router run enable, show running-config, show ip interface brief and show ip route. On each PC open Desktop > IP Configuration and record the IP, mask and gateway. Save a separate copy before changing anything.

### 3. Build the example topology
In a new workspace, add two routers, two switches and two PCs. Connect PC1 to Switch1 to R1; connect R1 to R2; connect R2 to Switch2 to PC2. Use copper straight-through for PC-to-switch and switch-to-router, and automatic cable selection for the router-to-router Ethernet link. Use the actual interface names displayed by your router. This example assumes G0/0 for LAN and G0/1 for WAN.

### 4. Example IPv4 addressing
LAN 1: 192.168.10.0/24; LAN 2: 192.168.20.0/24; transit: 10.0.0.0/30. Configure PC addresses using Desktop > IP Configuration > Static. A /24 mask is 255.255.255.0 and a /30 mask is 255.255.255.252.

### 5. Configure the routers
Open each router CLI. Enter the commands below for the example only. If the initial setup dialog appears, answer no. The no shutdown command enables each interface. Static routes tell each router how to reach the remote LAN.

### 6. Verify connectivity
On both routers run show ip interface brief and confirm connected ports are up/up. Run show ip route and look for connected routes and the remote static route (S). From PC1 Desktop > Command Prompt, ping 192.168.10.1, then ping 10.0.0.2, then ping 192.168.20.10. From PC2 ping 192.168.10.10. Run tracert 192.168.20.10 on PC1. Repeat initial pings if ARP causes the first attempt to fail. Record actual results; none have been tested here.

### 7. Troubleshooting and optional features
If ping fails, check cables, interface status, IP masks, PC gateways and both return routes. Use show running-config to compare settings. If the original uses RIP, OSPF, DHCP or other features, document those actual settings instead of assuming static routing. Do not add a second routing method just to match this example.

### 8. Save and collect evidence
Use copy running-config startup-config on each router. Save the Packet Tracer project using File > Save As. Capture the topology, each router interface summary and routing table, PC IP settings and successful ping results. Put images in screenshots/. Replace example values in the report and README with actual values after verification.

## Author
Katta Hemanth
