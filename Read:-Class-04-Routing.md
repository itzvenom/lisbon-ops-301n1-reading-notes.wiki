## What is Routing and how does it work?

Routing is the process of selecting a path for network traffic to travel from its source to its destination. In computer networking, routers are the devices responsible for routing traffic between different networks. When a packet is transmitted from a source device, the router analyzes the packet's header information to determine its destination address and selects the best path using the information in the routing table, the router selects the next best hop or intermediate router on the path towards the destination.

## Why does Routing matter?

Effective routing is critical for efficient and reliable network communication. It can improve network performance by reducing latency, packet loss, and congestion, and it can also increase network security by directing traffic through firewalls and other security devices.

## Network Topologies

Network topologies refer to the way devices are connected in a computer network, and there are several different types, including bus, ring, star, and mesh. Each topology has its own advantages and disadvantages, and the best choice depends on the specific needs of the network. It's important to have a deep understanding of network topologies and be able to adapt to changing circumstance.

![https://automationcommunity.com/wp-content/uploads/2023/01/Network-Topology-scaled.jpg](https://automationcommunity.com/wp-content/uploads/2023/01/Network-Topology-scaled.jpg)

For information of advantages and disadvantages of each Topology and how to choose the right one: [https://www.ittsystems.com/network-topology-guide/](https://www.ittsystems.com/network-topology-guide/)

## Routing Technologies

When we send data over the internet, it stops at every router to ask for directions, which are stored in routing tables. Routers evaluate the destination IP address and find the best route based on the routing table. Devices such as routers and workstations have routing tables that help them make forwarding decisions. A routing table only needs to know the next hop to send a packet on its way, not the entire path. There can also be a default route when there is no specific match. However, loops can happen when there are many routers and configurations, and to prevent this, IP version 4 has a mechanism called "time to live" that discards packets after a certain number of hops.

## Dynamic Routing

To make routing tables simpler, a single router cannot be configured with every possible destination in the world. As a solution, a default route can be added, which is a route used when nothing else in the routing table matches. This default connection or "gateway of last resort" is commonly defined with a route of 0.0.0.0/0, and is used to send packets to the internet when going out to the rest of the world.

Enters: Dynamic Routing

There are numerous dynamic routing protocols, and each of these protocols has its own way of establishing a routing table and finding the optimal route between two points.

**Distance-vector routing protocols** determine the best route based on the distance to a connection. The information exchanged between routers is used to determine the number of hops or routers required to reach another network.

Examples of distance-vector routing protocols include Routing Information Protocol (RIP) and Enhanced Interior Gateway Routing Protocol (EIGRP), which is prevalent in Cisco devices.

**Link-state protocols**, evaluate the status of the network and determines whether traffic can flow across that connection as well as consider the speed of the network links. This means you may end up taking some additional hops, but ultimately, you’re transmitting that traffic over a much faster network.

One very common version of a link-state routing protocol is OSPF, or Open Shortest Path First, and it’s commonly used on some of the largest networks to provide dynamic routing.

Lastly you can join both forces by having a **Hybrid routing protocol** a good example of this is: BGP or the Border Gateway Protocol

## Network Switching

A network switch forwards traffic based on destination MAC addresses and how it builds and updates the MAC address table (which correlates MAC Addresses to Interfaces) by examining the source MAC address of incoming traffic. Switches also prevent loops on the network and how they flood traffic when they don't have an entry for a specific MAC address. ARP protocol is used by devices to obtain the MAC address of a remote device on an IPv4 network.

## Analogy from your previous work or home experience

Just as a router receives data packets and makes decisions on where to send them, a restaurant manager receives customers and makes decisions on where to seat them.

In the same way, a router uses routing tables to determine the best path for data packets, a restaurant manager uses their knowledge of the restaurant's layout and availability to determine the best table for each customer.

## Things I want to know more about
