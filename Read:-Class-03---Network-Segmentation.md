## What is a Network Segmentation and how does it work?

![https://images.squarespace-cdn.com/content/v1/52ae955ce4b04f67f91b6df5/1539617577717-4AKI2VV9FIUZEJY2P352/SegmentedNetwork.png](https://images.squarespace-cdn.com/content/v1/52ae955ce4b04f67f91b6df5/1539617577717-4AKI2VV9FIUZEJY2P352/SegmentedNetwork.png)
_Source: ckd3.com / Example of a Home Network Segmentation_

In short Network Segmentation "is a way to isolate devices on separate networks to achieve better sharing of throughput or bandwidth to the Internet, securing systems with more sensitive data, and separating systems from people and other systems that don’t have a need to connect to them." CKD3, October 15, 2018 by Chuck Davis

Network segmentation works by creating virtual boundaries that keep devices within a particular segment from communicating with devices in other segments without proper authorization. This technique makes it more challenging for attackers to move laterally across the network, helping to protect critical resources and sensitive data from unauthorized access. Imagine if you will, a vast and intricate network, visualize the same network being sliced into smaller and more manageable segments, each with its own devices, users, and permissions. 

By segmenting the network, we create individual domains with their own rules, reducing the chances of a single point of failure and limiting the spread of malicious traffic.

## Why does Network Segmentation matter?

Network Segmentation matters because because it limits the impact of security incidents, controls the spread of malware, minimizes network downtime, and increases network performance. When we divide the network into smaller segments, each of those with its own set of security policies and access controls, it allows administrators to secure and manage the network infrastructure more effectively. Some industry regulations and standards require Network Segmentation, to ensure the protection of sensitive data and mitigating the risks of possible cyber threats. For organizations and IT professionals, understanding the importance of Network Segmentation and implementing it is highly advantageous in terms of reducing risk and enhancing security.

## Classful Subnetting

"Classful addressing divides the IPv4 address space (0.0.0.0-255.255.255.255) into 5 IP address classes: A, B, C, D, and E. However, class A networks, along with class B networks and class C networks, are used for network hosts. Class D networks, which cover the 224.0.0.0-239.255.255.255 IP address range, are reserved for multicasting, and class E (240.0.0.0-255.255.255.255) is reserved for “future use.”"

![https://img-blog.csdn.net/20150731231518566](https://img-blog.csdn.net/20150731231518566)

_Source: Csdn.net_

## VLANs and Trunking

VLANs make it so we can segment networks virtually (by using software) so different VLANs cannot communicate with each other unless do define them to.

![https://www.networkacademy.io/sites/default/files/inline-images/VLANs%20routing.gif](https://www.networkacademy.io/sites/default/files/inline-images/VLANs%20routing.gif)

_Source: NetworkAcademy.io_

By using this image example, we can see that VLAN 10 endpoints can only talk to other endpoints connected to VLAN 10 and endpoints on VLAN 20 can only talk to other endpoints connected to VLAN 20.

Trunking make it possible to connect VLAN 10 to VLAN 20 on both sides by using two switches in Trunk Mode as seen in the picture below. This way different VLANs in different switches can connect to each other.

![https://www.networkacademy.io/sites/default/files/inline-images/VLAN-Tagging.gif](https://www.networkacademy.io/sites/default/files/inline-images/VLAN-Tagging.gif)

_Source: NetworkAcademy.io_

## Analogy from your previous work or home experience

As a previous restaurant manager the kitchen, dining area and bar must be separated to ensure a smooth operations. Each area has its own staff, equipment, etc and combining them would lead to chaos. Trying to make an analogy means that network segmentation separates different parts of a network into smaller and much more manageable segments of a bigger network. Each one of those segments has its own set of devices, users, and permissions which makes them isolated from the whole network, preventing the spread of malware or unauthorized access to possible critical resources. Network Administrators, just like a restaurant manager must keep an eye on each area of the restaurant (Network) to ensure they are operating efficiently.

## Things I want to know more about

CIDR Notation Calculations