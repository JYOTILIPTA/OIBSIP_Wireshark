##### **Capture Network Traffic with Wireshark** 



The objective of this lab was to capture real-time network traffic on a Windows desktop, filter protocols, and analyze packet behavior.



###### **Lab Objectives**



* Capture live network traffic using Wireshark
* Observe DHCP, CAPWAP, SSDP, IGMP and broadcast packets
* Filter and identify HTTP traffic (if present)
* Analyze communication patterns between hosts



###### **Summary of Captured Traffic**



Network capture contained several types of broadcast and multicast packets. Below is a summary of the packets based on the output:



**1. DHCP Traffic**



DHCP packets were observed from 0.0.0.0 to 255.255.255.255, including:

* DHCP Discover
* DHCP Request

This indicates devices on the network broadcasting to obtain an IP address via DHCP.



**Example entries:**



DHCP Discover - Transaction ID 0x73c869af  

DHCP Request  - Transaction ID 0x40a48490



**2. CAPWAP-Control Traffic**



This captured multiple CAPWAP Discovery Requests, typically sent by wireless access points searching for a controller.



**Common source IPs:**



10.5.0.121

10.5.0.150

10.5.0.167

10.5.0.144

10.5.0.122



**Destination:**- **255.255.255.255 (broadcast)**



**3. SSDP (UPnP) Traffic**



SSDP packets were captured, showing devices performing service discovery.



**Example:**



SSDP M-SEARCH \* HTTP/1.1  

Destination: 239.255.255.250 (multicast)



This indicates devices such as Smart TVs, IoT devices, or Windows services broadcasting discovery messages.



**4. IGMPv2 Traffic**



An IGMP Membership Report was captured:



Group: 239.255.255.250



This means a device joined a multicast group (common for SSDP/UPnP).





###### **HTTP Traffic**



No direct HTTP traffic in the provided output. This is normal like:



* No browser activity occurred
* Traffic was encrypted (HTTPS), not HTTP
* Network devices only broadcasted non-HTTP packets



###### **Conclusion**



The capture shows typical network behavior involving:



* DHCP device initialization
* CAPWAP AP-controller discovery
* SSDP device discovery
* Multicast memberships (IGMP)



