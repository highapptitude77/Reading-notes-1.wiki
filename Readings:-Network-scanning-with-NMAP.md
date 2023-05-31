Wayne Brandon
06/01/2023

Readings: Network scanning with NMAP

This topic is important because port scanners are a critical security tool used by network administrators to identify and protect against any potential vulnerabilities on their networks. It does this by sending out communication requests to the port (similar to a door) to find out its current status and response. There are three kinds of responses a port scanner can receive - accept, reject, or no response. TCP and UDP are different protocols used when communicating between devices. Each protocol uses its own specific ports - Telnet (23), SSH (22), DNS (53), SMTP (25), HTTP (80), HTTPS (443), RDP (3389), and Ping (7).


What is a port? Describe it with an analogy that would help a family member understand.
A port is like a drive thru at a restaurant. It’s a place where people meet-up to exchange (money for food). A computer port is also the place where an exchange happens. Information is dropped off/picked up at the port.

What does a port scanner send to a port to check the current status?
It typically sends a ‘SYN’ packet.

When a port scanner sends a request to connect, what are the three possible responses? Describe them.
Open response - means a port is accessible for communication

Closed response - means a port can’t be connected to

Filtered response - means a port is blocked and can’t be connected to

What is the difference between TCP and UDP?
Transmission Control Protocol has to have confirmation of received data, & verifies the data received is the same as the data sent.
User Datagram Protocol does not require confirmation of received data, & does not verify any type of error checking of the data.


[Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)

List and describe the ports used for the following:

Telnet - Transmission Control Protocol has to have confirmation of received data, & verifies the data received is the same as the data sent.
User Datagram Protocol does not require confirmation of received data, & does not verify any type of error checking of the data.

SSH - a network protocol that allows a user on one computer to log into another computer that is part of the same network.

DNS - Domain name system is responsible for translating domain names into specific IP address

SMTP - Simple mail transfer protocol is an internet standard for electronic mail transmission

HTTP - Hypertext transfer protocol is a set of rules for transferring files

HTTPS - Hypertext transfer protocol is the secure version of HTTP

RDP - Remote Desktop protocol creates secure connections between clients, servers, and vm’s

Ping - Ping is a computer network utility that tests if a particular host is reachable  across an IP network








 





