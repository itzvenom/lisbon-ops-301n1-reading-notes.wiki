# Network Address Translation

Network Address Translation, or NAT, is a technique used in computer networking to map an IP address space into another by modifying network address information in the IP header of packets while they are in transit across a traffic routing device.

NAT assigns a unique IP address to each device on the network, allowing them to access the internet and communicate with other devices. Without NAT, devices would have to share a single IP address, causing conflicts and potentially leading to a traffic jam on the network.

![https://nordvpn.com/wp-content/uploads/2019/12/nat-firewall.gif](https://nordvpn.com/wp-content/uploads/2019/12/nat-firewall.gif)
_Source: NordVPN_

But NAT isn't just about assigning IP addresses. It also adds an extra layer of security to your network. By hiding the private IP addresses of devices on your network, it makes it more difficult for hackers to target them.

## Why does Network Address Translation matter?

NAT is a crucial component of modern computer networking, providing both security and accessibility for devices on the network.

Without NAT, each device on a private network would need to have a unique public IP address to connect to the Internet. Not only would this be expensive because public IP addresses are limited, but it would also expose each device to potential attacks from hackers and other malicious actors.

## Analogy with my previous work experience

Just like the waiters in a restaurant, the NAT on a router is responsible for routing requests from customers (devices on the private network) to the kitchen (server on the Internet) and delivering the finished dishes (Internet responses) to the correct customers. The waiters must be able to manage multiple orders at the same time, identify the customers who have placed each order, and ensure that each one receives the correct dish. Similarly, NAT on a router must be able to manage multiple requests from different devices, identify each device, and route Internet responses to the correct device.

## Common Network Types

There are four common types of computer networks: WAN, MAN, LAN and PAN. Each type of network has its own purpose and scope, ranging from long distance connections between countries to short range personal networks.

A Wide Area Network (WAN) is a network that extends over large geographical distances, connecting devices in different cities or even different countries. The Internet is an example of a WAN as it connects devices all over the world. Other examples of WAN include corporate networks that connect branch offices located in different parts of the world.

A Metropolitan Area Network (MAN) is a network that covers a metropolitan area, such as a city or metropolitan region. This network is usually used to connect devices in different buildings or university campuses. An example of MAN is the network that connects the buildings of a university in a city.

A Local Area Network (LAN) is a short-distance computer network that covers a limited area, such as a home, office, or school. LANs are generally used to connect devices in a limited geographical area, allowing those devices to communicate and share resources, such as printers and files. A common example of a LAN is the computer network in a company or office.

Finally, a Personal Area Network (PAN) is a personal computer network that covers a very small area, such as the area around a mobile device or personal computer. An example of a PAN is the connection between a smartphone and a wireless headset or other Bluetooth device.

In summary, WANs are long distance networks that connect devices in different cities or countries, MANs cover metropolitan areas, LANs are short distance networks that cover limited areas and PANs are personal networks of devices close to each other.

![https://www.businesstechweekly.com/wp-content/uploads/2021/08/LAN-vs-WAN-Types-of-Business-Networks.jpg](https://www.businesstechweekly.com/wp-content/uploads/2021/08/LAN-vs-WAN-Types-of-Business-Networks.jpg)

_Source: businesstechweekly.com_

## IPv4 and IPv6 Addressing

## Things I want to know more about