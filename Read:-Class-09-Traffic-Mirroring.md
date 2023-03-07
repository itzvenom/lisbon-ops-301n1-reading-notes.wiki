## What is Traffic Mirroring?

Traffic Mirroring is a technique used in computer networks to monitor network traffic by sending copies of data packets to a monitoring or analysis tool without affecting the normal flow of traffic on the network. The copies of data packets can be sent to a network analysis tool, such as an IDS/IPS, a log analysis system, or a packet recording device. 

It is important to ensure that the network infrastructure has sufficient bandwidth to support traffic mirroring without impacting network performance.

## Why Traffic Mirroring matters?

Traffic Mirroring is a valuable technique for monitoring and securing computer networks and should be considered as part of a comprehensive network security strategy as it can be used to identify traffic patterns, analyze performance issues, and identify potential security threats.

## How to capture network traffic? SPAN vs TAP

![https://insights.profitap.com/hs-fs/hubfs/Blog%20visuals/TAP%20vs.%20SPAN/SpanDiagram_Blog.png?width=320&name=SpanDiagram_Blog.png](https://insights.profitap.com/hs-fs/hubfs/Blog%20visuals/TAP%20vs.%20SPAN/SpanDiagram_Blog.png?width=320&name=SpanDiagram_Blog.png)![https://insights.profitap.com/hs-fs/hubfs/Blog%20visuals/TAP%20vs.%20SPAN/TAPDiagram_Blog.png?width=320&name=TAPDiagram_Blog.png ](https://insights.profitap.com/hs-fs/hubfs/Blog%20visuals/TAP%20vs.%20SPAN/TAPDiagram_Blog.png?width=320&name=TAPDiagram_Blog.png)

_Source: Profitap.com_

SPAN (Switched Port Analyzer) and TAP (Test Access Point) are two techniques used to monitor network traffic in real time.
SPAN sends copies of data packets to a monitoring port on a network switch, while TAP copies network traffic passing through the port to a monitoring device.
When using SPAN, the source port of the traffic must be configured to send copies of packets to the monitoring port. However, this can affect network performance if bandwidth is not sufficient to support port mirroring.
TAP, on the other hand, is a hardware device that can be connected to a network port and copies traffic to a monitoring device without affecting network performance.
SPAN is easier to configure than TAP, but may not provide complete visibility of network traffic.
TAP provides complete visibility into network traffic, allowing for more detailed analysis, but can be more expensive and requires more configuration than SPAN.
In summary, SPAN is a simpler and more cost-effective technique for capturing network traffic, but it may not provide complete visibility. TAP, on the other hand, is more advanced and provides complete visibility into network traffic, but can be more expensive and requires more configuration.

## Logs and Monitoring

Logs and network monitoring are critical for network security and to identify threats and anomalies.
Logging allows network administrators to track the activities of users and devices connected to the network.
Log analysis can help identify unauthorized access attempts, malicious activity, and other network anomalies.
Log collection can be accomplished through network monitoring tools such as IDS/IPS, firewalls, switches, and routers.
Real-time monitoring of network events can allow administrators to detect malicious activity in progress and take immediate action to stop it.
Log analysis can also be useful for compliance purposes, allowing companies to demonstrate that they are following information security policies.
It is important to implement clear network logging and monitoring policies and ensure that logs are securely stored and protected from unauthorized access.

## Things I want to know more about

Reason with TAP provides more visibility of the Network than using SPAN.