Day 02 – Cybersecurity Notes: Networking Fundamentals

Learning Path: Cybersecurity for Beginners
Topic: Internet, IP Address, DNS and Networking Commands
Level: Beginner
Day: 02

1. What is the Internet?

Definition:

The Internet is a global network of interconnected computer networks that communicate with each other using standardized protocols, mainly the TCP/IP protocol suite.

Explanation:

The Internet connects millions of computers, servers, smartphones and other devices around the world.

Examples:

Browsing Google.
Watching YouTube.
Sending emails.
Using social media.
Attending online meetings.

Tamil Explanation:

Internet என்பது உலகம் முழுவதும் உள்ள computers, mobiles மற்றும் servers ஒன்றோடொன்று இணைந்து தகவல்களைப் பரிமாறிக்கொள்ள உதவும் மிகப்பெரிய network ஆகும்.

Interview Question

Q1. What is the Internet?

Answer:

The Internet is a global network of interconnected networks that allows devices to communicate and share information using standard communication protocols.

2. What is a Computer Network?

Definition:

A computer network is a collection of two or more computing devices connected together to communicate and share resources such as files, printers and internet access.

Examples:

Home Wi-Fi network.
Office network.
School computer laboratory network.

Tamil Explanation:

இரண்டு அல்லது அதற்கு மேற்பட்ட devices ஒன்றோடொன்று connect ஆகி data மற்றும் resources share செய்வது Network எனப்படும்.

Interview Question

Q2. What is a computer network?

Answer:

A computer network is a group of interconnected devices that communicate and share data and resources.

3. What is a Client?

Definition:

A client is a computer, device or software application that requests services or resources from a server over a network.

Examples:

Laptop.
Smartphone.
Google Chrome.
Firefox browser.

Example:

When you open Google Chrome and visit a website, your browser acts as a client.

Tamil Explanation:

Server-லிருந்து information அல்லது service கேட்கும் device அல்லது application Client எனப்படும்.

Interview Question

Q3. What is a client?

Answer:

A client is a device or application that requests services or resources from a server.

4. What is a Server?

Definition:

A server is a computer system or software application that provides services, resources or data to clients over a network.

Types of Servers:

Web Server – Provides websites.
Mail Server – Handles email communication.
File Server – Stores and shares files.
Database Server – Stores and manages data.
DNS Server – Provides DNS information.

Tamil Explanation:

மற்ற devices கேட்கும் தகவல்கள் மற்றும் services வழங்கும் computer அல்லது software Server எனப்படும்.

Interview Question

Q4. What is a server?

Answer:

A server is a computer or software application that provides services and resources to client devices over a network.

5. How Does the Internet Work?

When a user visits a website, the following process generally happens:

The user enters a website name in a browser.
The browser initiates DNS resolution to find the destination IP address.
The browser establishes a network connection with the server.
The browser sends an HTTP or HTTPS request.
The server processes the request.
The server sends a response.
The browser displays the webpage.

Example:

When you enter www.example.com, your browser uses DNS to find the necessary IP address and communicates with the website server.

Interview Question

Q5. Explain how the Internet works.

Answer:

When a user enters a website address, DNS helps resolve the domain name into an IP address. The browser then communicates with the web server using HTTP or HTTPS, and the server sends the requested webpage content back to the browser.

6. What is HTTP?

Full Form: HyperText Transfer Protocol.

Definition:

HTTP is an application-layer protocol used for transferring web resources between clients and servers.

Purpose:

Transfers website content.
Handles browser requests.
Transfers data between web clients and servers.

Tamil Explanation:

HTTP என்பது browser மற்றும் web server இடையே website information பரிமாறிக்கொள்ள பயன்படும் protocol ஆகும்.

7. What is HTTPS?

Full Form: HyperText Transfer Protocol Secure.

Definition:

HTTPS is HTTP communication protected by TLS (Transport Layer Security), which provides encryption, authentication and data integrity.

Advantages:

Protects data during transmission.
Helps prevent interception and modification.
Provides server authentication through certificates.

Tamil Explanation:

HTTPS என்பது TLS encryption protection உடன் browser மற்றும் server இடையே data communication நடைபெறும் முறையாகும்.

Difference Between HTTP and HTTPS
HTTP	HTTPS
HTTP without TLS	HTTP protected by TLS
No encryption provided by HTTP itself	Encrypts communication in transit
Less suitable for sensitive information	Recommended for secure web communication
Uses HTTP protocol	Uses HTTP over TLS
Interview Question

Q6. What is the difference between HTTP and HTTPS?

Answer:

HTTP is a protocol for transferring web resources without built-in encryption. HTTPS protects HTTP communication using TLS, providing encryption, authentication and data integrity.

8. What is an IP Address?

Full Form: Internet Protocol Address.

Definition:

An IP address is a logical numerical identifier assigned to a network interface to identify it and help route data across an IP network.

Example:

192.168.1.10

Purpose:

Identifies network interfaces.
Helps devices communicate.
Helps route packets between networks.

Tamil Explanation:

Network-ல் ஒரு device-ஐ அடையாளம் கண்டு data சரியான இடத்திற்கு செல்ல உதவும் numerical address IP Address எனப்படும்.

9. Types of IP Addresses

There are two major IP versions:

A. IPv4

Full Form: Internet Protocol Version 4.

Definition:

IPv4 is a version of the Internet Protocol that uses 32-bit addresses represented in dotted-decimal format.

Example:

192.168.1.10

Important Points:

Uses 32 bits.
Contains four octets.
Each octet represents 8 bits.
Uses decimal numbers separated by dots.
B. IPv6

Full Form: Internet Protocol Version 6.

Definition:

IPv6 is a version of the Internet Protocol that uses 128-bit addresses represented in hexadecimal notation.

Example:

2001:db8::1

Important Points:

Uses 128 bits.
Uses hexadecimal notation.
Uses colons as separators.
Provides a much larger address space than IPv4.
Difference Between IPv4 and IPv6
IPv4	IPv6
32-bit address	128-bit address
Decimal notation	Hexadecimal notation
Four octets	Eight groups before compression
Dots separate octets	Colons separate groups
Example: 192.168.1.10	Example: 2001:db8::1
Interview Question

Q7. What is the difference between IPv4 and IPv6?

Answer:

IPv4 uses 32-bit addresses represented in decimal notation, whereas IPv6 uses 128-bit addresses represented in hexadecimal notation. IPv6 provides a much larger address space.

10. What is a Private IP Address?

Definition:

A private IP address is an IP address reserved for communication within private networks and is not directly routable over the public Internet.

Private IPv4 Ranges:

Range	Address Block
Class A private range	10.0.0.0 – 10.255.255.255
Class B private range	172.16.0.0 – 172.31.255.255
Class C private range	192.168.0.0 – 192.168.255.255

Examples:

192.168.1.10
10.0.0.5
172.16.5.10

Where is it used?

Home networks.
Office networks.
Internal company networks.
School networks.

Tamil Explanation:

Private IP என்பது home, office போன்ற internal networks-ல் பயன்படுத்தப்படும் IP address ஆகும்.

11. What is a Public IP Address?

Definition:

A public IP address is an internet-routable IP address used for communication across the public Internet.

Examples of usage:

Public websites.
Internet-facing servers.
Public network services.

Tamil Explanation:

Public IP என்பது public internet-ல் தொடர்பு கொள்ள பயன்படும் globally routable IP address ஆகும்.

Difference Between Private IP and Public IP
Private IP	Public IP
Used in private networks	Used on the public Internet
Not directly internet-routable	Internet-routable
Can be reused across separate private networks	Must be globally unique while assigned
Commonly assigned by local router	Commonly assigned through an ISP or provider
Interview Question

Q8. What is the difference between Private IP and Public IP?

Answer:

A private IP address is used within internal networks and is not directly routed over the public Internet. A public IP address is globally internet-routable and allows communication with public network services.

12. What is NAT?

Full Form: Network Address Translation.

Definition:

NAT is a networking technique that translates IP address information between different addressing domains.

Purpose:

Allows multiple devices to share a public IPv4 address.
Helps connect private networks to public networks.
Conserves public IPv4 address space.

Example:

A home network may contain:

Laptop – Private IP.
Mobile – Private IP.
Smart TV – Private IP.

The router commonly uses NAT to allow these devices to access the Internet through a public IPv4 address.

Tamil Explanation:

பல private IP devices ஒரே public IPv4 address மூலம் internet access பெற NAT உதவுகிறது.

Interview Question

Q9. What is NAT?

Answer:

NAT stands for Network Address Translation. It translates IP addresses between networks and commonly allows multiple devices using private IP addresses to share a public IPv4 address.

13. What is DNS?

Full Form: Domain Name System.

Definition:

DNS is a distributed hierarchical naming system that translates human-readable domain names into information used to locate network services, especially IP addresses.

Example:

google.com → Associated IP address information.

Why is DNS needed?

Humans can easily remember website names, while computers use IP addresses for network communication.

DNS helps connect these two.

Tamil Explanation:

DNS என்பது website domain name-ஐ வைத்து அதற்கான IP address போன்ற தகவல்களை கண்டுபிடிக்க உதவும் system ஆகும்.

14. How Does DNS Work?

When a user visits a website:

The user enters a domain name.
The computer checks available DNS cache information.
If needed, a DNS resolver processes the query.
The resolver may contact a root DNS server.
The resolver may contact a TLD DNS server.
The resolver obtains information from the authoritative DNS server.
The DNS response is returned to the client.

Important DNS Components:

DNS Resolver – Processes DNS queries.
Root DNS Server – Directs queries towards TLD servers.
TLD DNS Server – Directs queries towards authoritative servers.
Authoritative DNS Server – Provides authoritative DNS records.

Tamil Explanation:

Website பெயரை type செய்தவுடன் DNS system அந்த domain-க்கான IP information-ஐ கண்டுபிடித்து computer-க்கு வழங்க உதவுகிறது.

Interview Question

Q10. What is DNS and why is it important?

Answer:

DNS stands for Domain Name System. It helps resolve human-readable domain names into IP addresses and other DNS information, making it easier for users to access network services.

15. Important DNS Record Types
Record	Full Purpose
A	Maps domain to IPv4 address
AAAA	Maps domain to IPv6 address
CNAME	Creates an alias for another domain name
MX	Identifies mail servers
NS	Identifies authoritative DNS servers
Interview Question

Q11. What are the common DNS record types?

Answer:

The common DNS records are A, AAAA, CNAME, MX and NS.

A maps a domain to IPv4.
AAAA maps a domain to IPv6.
CNAME creates a domain alias.
MX identifies mail servers.
NS identifies authoritative DNS servers.
16. What is Command Prompt?

Definition:

Command Prompt is a Windows command-line interface that allows users to interact with the operating system using text-based commands.

How to Open CMD:

Press Windows + R.
Type cmd.
Press Enter.

Tamil Explanation:

Command Prompt என்பது Windows-ல் commands type செய்து operating system-உடன் interact செய்ய உதவும் interface ஆகும்.

17. Important Networking Commands
Command 1: ipconfig

Definition:

ipconfig is a Windows command-line utility used to display TCP/IP network configuration information.

Command:

bash
ipconfig


Purpose:

Displays IPv4 address.
Displays subnet mask.
Displays default gateway.
Displays network adapter configuration.

Important Terms:

IPv4 Address: Address assigned to the network interface.

Subnet Mask: Identifies the network and host portions of an IPv4 address.

Default Gateway: Router or network device used to forward traffic outside the local network when no more specific route applies.

Example Output:

text
Wireless LAN adapter Wi-Fi:

IPv4 Address: 192.168.1.10
Subnet Mask: 255.255.255.0
Default Gateway: 192.168.1.1


Note: These are illustrative values.

Interview Question

Q12. What is the use of ipconfig?

Answer:

ipconfig is a Windows networking command used to display IP configuration information such as IPv4 address, subnet mask and default gateway.

Command 2: ping

Definition:

Ping is a network diagnostic utility that uses ICMP Echo Request and Echo Reply messages to test basic network connectivity.

Command:

bash
ping example.com


Purpose:

Checks basic connectivity.
Measures round-trip time.
Helps identify possible network communication issues.

Important Terms:

Reply: A response received from the destination.

Time: Round-trip time measured in milliseconds.

TTL: Time To Live, a packet header field that helps prevent packets from circulating indefinitely.

Request Timed Out: No response was received within the configured waiting time.

Tamil Explanation:

Ping command மூலம் ஒரு destination-க்கு network communication response கிடைக்கிறதா என்பதை சோதிக்கலாம்.

Interview Question

Q13. What is the use of ping?

Answer:

Ping is used to test basic network connectivity by sending ICMP Echo Request messages and checking for Echo Reply messages.

Command 3: nslookup

Definition:

nslookup is a command-line utility used to query DNS servers and retrieve DNS information about domain names and IP addresses.

Command:

bash
nslookup example.com


Purpose:

Checks DNS resolution.
Retrieves IP address information.
Identifies the DNS server responding to the query.

Important Terms:

DNS Server: Server that responds to DNS queries.

Domain Name: Human-readable name of a network resource.

DNS Resolution: Process of obtaining DNS information for a domain name.

Interview Question

Q14. What is the use of nslookup?

Answer:

nslookup is used to query DNS servers and obtain information about domain names and their associated IP addresses.

18. Difference Between ipconfig, ping and nslookup
Command	Purpose
ipconfig	Displays network configuration
ping	Tests basic network connectivity
nslookup	Queries DNS information

Practical Commands:

bash
ipconfig

ping example.com

nslookup example.com

19. Important Networking Terms
Term	Definition
Router	Device that forwards packets between networks
Switch	Connects devices within a local network
Packet	Unit of data transmitted across a packet-based network
Protocol	Rules governing communication
Port	Number identifying a communication endpoint
Firewall	Security control that filters network traffic
Bandwidth	Maximum data transfer capacity
Latency	Delay in network communication
Subnet Mask	Identifies network and host portions of IPv4 addresses
Default Gateway	Device used to forward traffic to other networks
20. Cybersecurity Relevance

Networking fundamentals are important in cybersecurity because security analysts investigate network communication, DNS activity, IP addresses and suspicious connections.

SOC Analyst uses networking knowledge to:

Investigate suspicious IP addresses.
Review DNS query logs.
Identify unusual network connections.
Investigate possible phishing domains.
Understand network traffic.
Investigate connectivity-related security alerts.

Example:

If an employee reports that a company website is not loading, an analyst may:

Check network configuration using ipconfig.
Test basic connectivity using ping.
Check domain resolution using nslookup.
Review relevant network and security logs.
21. Day 02 Interview Questions and Answers

Q15. What is an IP address?

An IP address is a logical numerical identifier assigned to a network interface to identify it and support packet routing.

Q16. What is the full form of DNS?

DNS stands for Domain Name System.

Q17. What is the full form of NAT?

NAT stands for Network Address Translation.

Q18. What is the full form of HTTP?

HTTP stands for HyperText Transfer Protocol.

Q19. What is the full form of HTTPS?

HTTPS stands for HyperText Transfer Protocol Secure.

Q20. What is the full form of ICMP?

ICMP stands for Internet Control Message Protocol.

Q21. What is the full form of TTL?

TTL stands for Time To Live.

Q22. What is the default gateway?

A default gateway is a network device, commonly a router, that forwards packets to destinations outside the local network when no more specific route applies.

Q23. What is a subnet mask?

A subnet mask is used with an IPv4 address to identify the network and host portions of the address.

Q24. What happens when DNS fails?

A device may be unable to resolve a domain name into the required network information. Access through the domain name may fail even when the network connection itself is working.

Q25. Can ping fail even when a website is working?

Yes. A destination may block ICMP traffic while still allowing HTTP or HTTPS communication.

22. Day 02 Practical Lab

Perform these basic diagnostic activities on your own Windows computer.

Task 1: Check Network Configuration
bash
ipconfig


Observe:

IPv4 Address.
Subnet Mask.
Default Gateway.
Task 2: Test Connectivity
bash
ping example.com


Observe:

Replies.
Round-trip time.
Packet loss.
Task 3: Check DNS Resolution
bash
nslookup example.com


Observe:

DNS server.
Queried domain.
Returned IP address.

Security Note: Only perform network testing on systems and networks you own or have permission to investigate.

23. Day 02 Revision Summary
Topic	Key Point
Internet	Global interconnected networks
Network	Connected devices sharing information
Client	Requests services
Server	Provides services
HTTP	Web communication protocol
HTTPS	HTTP protected by TLS
IP Address	Logical network identifier
IPv4	32-bit address
IPv6	128-bit address
Private IP	Internal network addressing
Public IP	Internet-routable addressing
NAT	Network Address Translation
DNS	Domain Name System
A Record	IPv4 address
AAAA Record	IPv6 address
MX Record	Mail server information
ipconfig	Network configuration
ping	Basic connectivity test
nslookup	DNS lookup
Conclusion

Today I learned the fundamentals of computer networking, including how the Internet works, the difference between IPv4 and IPv6, private and public IP addresses, DNS resolution and important Windows networking commands.

I also learned how these concepts are useful in cybersecurity investigations and SOC Analyst activities.

Day 02 Status: Completed after studying the topics and performing the practical exercises.

Next Topic: Day 03 – HTML Fundamentals, LAN, WAN, TCP and UDP.
