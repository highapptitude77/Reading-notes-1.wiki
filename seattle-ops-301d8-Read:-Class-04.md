Wayne Brandon
06/01/2023

Readings: Routing

Having a network set up correctly is important for businesses trying to stay productive. VirtualBox offers a range of network settings that can help businesses get the network done right. It helps connect virtual machines (VM) with physical and virtual networks so that data can be exchanged between different computers. Configuring this in the right way is key to making sure the network is stable and secure, and that businesses can make the most of their operations.



Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
VirtualBox has a mode called NAT Network which makes it possible to act like an Ethernet cable is unplugged from the network. This setting creates a virtual private network so unplugging a cable appears to happen in reality.

Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
A Bridge Mode network would be the best option. This will allow the VM to receive an IP address from your local area network, while keeping it separate from the rest of the computers on the network. Your VM will be accessible from the rest of the computers on the network just like a regular physical server would be.

What are the three options of promiscuous mode and what does each do?
1. Accept All: This option allows the network interface card (NIC) to accept all incoming data packets, regardless of the destination address.
2. None: This option prevents the NIC from accepting any data packets, regardless of the source address.
3. Reject Multicast: This option prevents the NIC from accepting any data packets that are intended for a multicast group, such as a large audience composed of many devices simultaneously receiving streaming video.

What is Port Forwarding?
Port forwarding is the process of redirecting traffic from a private network to a specific device on the same network. It enables a remote user to access services such as a web server or file server located within the private network from the public internet.

