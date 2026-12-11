Knowledge
	• An IPv4 address has 32 bits. A /24 network leaves 256 addresses. Azure reserves 5 in every subnet, so 251 are usable.
	• Private ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. They are never routed on the internet, so every company reuses them.
	• TCP is reliable and ordered (web, SSH, SQL). UDP is fast with no guarantee (DNS queries, video). Ports: 22 SSH, 80 HTTP, 443 HTTPS, 3389 RDP, 1433 SQL Server.
	• Plan address space so networks that may connect later never overlap.
Hands-on lab
	• On paper split 10.10.0.0/16 into eight /24 networks. Write the first and last address of each.
	• Run ip a (Linux) or ipconfig /all (Windows). Find your IP, mask and gateway.
	• Run ping and traceroute (or tracert) to a public site and read each hop.
	• Check your answers with any online subnet calculator.
Read Networking basics



OSI models:

Application layer - human computer interaction, application access the network services
Presentation layer - ensures data is in usable format and encryption of data occurs here
Session layer- maintains connections and is responsible for controlling ports and sessions
Transport layer- transmits data using transmission protocols including TCP and UDP
Network layer - decides which physical path will the data take
Data link layer- defines the format of data on the network
Physical layer- transmits raw bit stream over the physical medium

TCP/IP model/ Internet Protocol Suite:

Application layer: combines session, presentation and application layer.
Transport layer
Network access/link layer: combines physical layer, data link layer and network layer

