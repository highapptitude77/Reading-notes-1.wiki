This topic matters because the security of networks and systems is increasingly important in our digital age, and Wireshark is a powerful tool for ensuring security. It can be used to monitor and analyze network traffic, diagnose and troubleshoot any issues, and identify malicious activities, helping to ensure that private information isn’t being accessed without permission. Secure networks are essential for protecting personal information and to ensuring that businesses are able to operate efficiently and securely.

Reading
[Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)

What does “OSI” stand for?
Open Systems Interconnection (OSI)

List the 7 layers of the OSI model and what each one is responsible for.

Physical layer - lowest layer, deals with cables and connectors, transmits bits node to node, hands off to data link layer.

Data link layer (DLL) - This layer’s primary function is to ensure data transfer is error free node to node over the physical connection (layer).

Network layer - This layer’s primary responsibility is the transmission of data between hosts located across different networks.

Transport layer - It is responsible for end to end delivery of the complete message.

Session layer - This layer establishes the connection, maintenance of sessions, & authentication, also security between end points.

Presentation layer - Also called the ‘translation layer’ data from the application layer is extracted & manipulated per the required format to transmit over the network.

Application layer - provides services to the users, like websites, email, transfer of files, and other functions.

Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?

Hardware layer = Physical layer, Data link layer, network layer

Software layer = Transport layer, Session layer, Presentation layer, Application layer

What does that even mean? - The OSI model is theoretical to begin with, it’s just used to classify computer systems, with hardware layers managing physical connections and software layers providing reliable communication & service.

How can the OSI model be used in troubleshooting?

It means by understanding the layers and how they interact, you can easily identify the source of an issue.


[What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)
Feel free to stop at “How to Use Wireshark”

Wireshark is a packet analyzer that monitors & analyzes network traffic. By capturing & interpreting data from ethernet, WiFi, 4G/LTE, & bluetooth it can detect abnormal behaviors, find the root cause of network issues, troubleshoot, check vulnerabilities, & detect malicious activities.

What is Wireshark?
Wireshark is a packet analyzer

What is a packet?
It is a unit of data sent across a network.

What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?

Analyze network traffic - nefarious purposes would be like using it to access information without permission to use for unauthorized purposes. benevolent purposes would be like using it to defend against flaws, vulnerabilities, look for malicious activities, troubleshooting.

Troubleshooting network problems - nefarious purposes example would be testing & optimizing malicious payloads. benevolent purposes would be detecting, documenting, and correcting network issues, ensuring optimal performance.

Security monitoring - nefarious purposes would be like using it to evade detection, gain access to protected information. benevolent purposes, would be detecting malicious activities.