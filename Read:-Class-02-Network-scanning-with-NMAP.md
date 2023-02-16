## What is a Port Scanner and How Does it Work?

"Like car burglars test door handles to see which cars are locked, a port scan is a process which identifies “open doors” to a computer. Ports are points at which information comes and goes from a computer, so by scanning for open ports, attackers can find weakened pathways with which to enter your computer." Tobias Geisler Mesevage in [Datto](https://www.datto.com/blog/what-is-port-scanning)

A Port Scanner is a tool that can be used to probe a host for open, closed or filtered ports.

It works by sending packets to these ports one port at a time to check how the host responds and then based on the response try to determine the state of the port.

Open: The host responds, announcing it is listening and open to requests. An open port means it’s a path to attack the network.
Closed: The host responds, but notes there is no application listening.
Filtered: The host does not respond to a request. This could mean the packet was dropped by some reason such as congestion or a firewall.

![SYN Scan Example](https://i.imgur.com/tIavau7.png)

_Example of a SYN Scan and different host responses_

Bad actors can use port scanners to exploit vulnerabilities by finding vulnerable services running on the host.
Security analysts can also use port scans to confirm network security policies giving an important insight into the level of security offered by their networks.

## Why does Port Scanning matter?

Port Scanning tools gives us a way to automatically check for port states as well as fingerprinting different services and OSs.
While bad actors can use port scanners to exploit vulnerabilities by finding vulnerable services running on the host, security analysts can also use port scans to confirm network security policies giving an important insight into the level of security offered by their networks and see exactly what a bad actor could see if they used the tool.

## Common Ports

![https://2.bp.blogspot.com/-Ns-PAgtCgBQ/W68enZORKhI/AAAAAAAAA9Y/4XQ5ssqEO7Q6kOuPvcBEAVKqdN6bgi3rgCLcBGAs/s1600/ports-1.jpg](https://2.bp.blogspot.com/-Ns-PAgtCgBQ/W68enZORKhI/AAAAAAAAA9Y/4XQ5ssqEO7Q6kOuPvcBEAVKqdN6bgi3rgCLcBGAs/s1600/ports-1.jpg)
_Source: CCNA Academy_

## Analogy from your previous work or home experience

As a previous hospitality professional I consider using Nmap as having a skilled sous chef who can quickly scan the pantry and freezer, identify all available ingredients and provide a complete inventory report. This allows the chef to plan and prepare a meal efficiently without having to constantly stop and search for ingredients. In the same way, Nmap scans a network for available devices and open ports, allowing security professionals to efficiently identify potential vulnerabilities and secure the network without having to spend time manually searching for each one. Both the sous chef and Nmap serve as efficient and reliable assistants, providing the necessary information to complete the job effectively.

## Things I want to know more about

Learn what is the stealthiest way to scan a network without being detected.

Memorize the most common ports.