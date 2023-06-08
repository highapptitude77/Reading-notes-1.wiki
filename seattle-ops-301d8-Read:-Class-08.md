Wayne Brandon
06/07/2023

Readings: RADIUS Authentication

This topic is important because AAA increases the security and privacy of sensitive information when accessing a router or device remotely. By authenticating users, authorizing what actions they can take, and accounting for their actions, network resources are protected from unauthorized access. This helps to ensure that no malicious users are able to gain access to sensitive information. Security and privacy are paramount, and AAA helps to ensure that users can securely access network resources remotely.


Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story. 

Authentication – This is when you need to "put your identity out there" in order to get access to a network. It's like showing your ID before you get into a club or something. Admins can control how authentication works by setting up a method list which could include a local database or an external database like an ACS server.

Authorization – This is when admins control what a user can and can't access after they get authenticated. Kinda like setting up a VIP List at the club. This action involves setting up an authorization method list to determine which commands a user can use.

Accounting is like an accountant keeping track of your expenses. Just like an accountant would tell you how much money you are spending, the accounting system for a network lets the administrator know who’s been accessing network resources, & how much of those resources they used, and for how long.

What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?

They would need to double-check that the user has input the correct credentials in the login attempt. If the credentials are correct but authentication still fails, It may be an issue with the server setting, or possibly a bug in the application stopping authentication. The admin needs to also check if any recent changes were made that could have affected the authentication process, then work to fix the issue and get the authentication back on track.

What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

