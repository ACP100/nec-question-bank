# Chapter 5: Concept of Computer Network and Network Security

**Total New Questions:** 315 *(deduplicated against your existing 100-question study notebook)*

---

### 1. How many parallel TCP connections does FTP typically use? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

**Answer:** **B** (2)

> **Explanation:** FTP typically uses **two parallel TCP connections**: one for control commands and the other for data transfer.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0001`*

### 2. What does an IP address contain? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** Only network portion
- **B.** Only host portion
- **C.** Network and host portions
- **D.** MAC address

**Answer:** **C** (Network and host portions)

> **Explanation:** An **IP address** consists of a **network portion** and a **host portion**, used to identify devices in a network.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0002`*

### 3. Which of the following is not an application layer protocol? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** FTP
- **B.** SMTP
- **C.** HTTP
- **D.** TCP

**Answer:** **D** (TCP)

> **Explanation:** **TCP** is a **transport layer protocol**, while **FTP**, **SMTP**, and **HTTP** are **application layer protocols**.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0003`*

### 4. IPSec mode for privacy, integrity, and authenticity: `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** Tunnel mode
- **B.** Transport mode
- **C.** Hybrid mode
- **D.** Encapsulation mode

**Answer:** **A** (Tunnel mode)

> **Explanation:** **Tunnel mode** in **IPSec** provides privacy, integrity, and authenticity by encapsulating the entire IP packet.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0004`*

### 5. If an SMTP server sends mail to another server, it is: `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** SMTP client
- **B.** SMTP server
- **C.** POP3 client
- **D.** IMAP client

**Answer:** **A** (SMTP client)

> **Explanation:** When an **SMTP server** sends mail to another SMTP server, it acts as an **SMTP client**.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0005`*

### 6. Connection-less protocol: `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** UDP
- **B.** TCP
- **C.** HTTP
- **D.** FTP

**Answer:** **A** (UDP)

> **Explanation:** **UDP** is a **connection-less protocol**, meaning it does not establish a connection before data transmission.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0006`*

### 7. What is the result of a "wound and wait" problem? <figure><img src="https://3333194153-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FgqhQ5rzaUIaiagSOnjNG%2Fuploads%2Fgit-blob-5ebccac94f197eac5e2a9813fb416632f648f870%2Fset_1_long_4.png?alt=media" alt=""><figcaption></figcaption></figure> `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** T1 wounds T2 for B and T2 must wait for A.
- **B.** T2 wounds T1 for A and T1 must wait for B.
- **C.** T1 and T2 both proceed without any waits or wounds.
- **D.** T2 wounds T1 for B and T1 must wait for A.

**Answer:** **A** (T1 wounds T2 for B and T2 must wait for A.)

> **Explanation:** In a **wound and wait** protocol, if a higher-priority process (T1) requests a resource held by a lower-priority process (T2), T1 will "wound" T2 (preempt it), and T2 will have to wait for T1 to release the resource. Here, T1 wounds T2 for **B**, and T2 must wait for **A**.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0007`*

### 8. What is correct about NAND Gates? `PYQ 2080` `NEC_BOOK_CHAITRA_2080`

- **A.** NAND gates are universal gates and can be used to construct all other basic logic gates.
- **B.** NAND gates have the unique property of being able to represent both AND and OR operations simultaneously.
- **C.** The Boolean algebra underlying NAND operations is more expressive than that of other logic gates.
- **D.** NAND gates are immune to noise and signal degradation, allowing for more complex circuit designs.

**Answer:** **A** (NAND gates are universal gates and can be used to construct all other basic logic gates.)

> **Explanation:** A NAND gate is considered a universal gate because any other basic gate (AND, OR, NOT) can be constructed using only NAND gates. This is a key feature of NAND gates in digital circuit design.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0008`*

### 9. What type of connector is typically used in Shielded Twisted Pair (STP) cable? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** BNC connector
- **B.** RJ11 connector
- **C.** RJ45 connector
- **D.** SC connector

**Answer:** **C** (RJ45 connector)

> **Explanation:** The RJ45 connector is commonly used in Shielded Twisted Pair (STP) cables, typically for Ethernet networking.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0009`*

### 10. Which architecture does FTP use? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** Peer-to-peer architecture
- **B.** Client-server architecture
- **C.** Distributed architecture
- **D.** Multi-tier architecture

**Answer:** **B** (Client-server architecture)

> **Explanation:** FTP (File Transfer Protocol) uses the client-server architecture, where the client requests files and the server provides them.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0010`*

### 11. Which type of cryptography uses two keys? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** Symmetric cryptography
- **B.** Asymmetric cryptography
- **C.** Hash-based cryptography
- **D.** Elliptic curve cryptography

**Answer:** **B** (Asymmetric cryptography)

> **Explanation:** Asymmetric cryptography uses two keys: a public key and a private key for encryption and decryption, making it more secure.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0011`*

### 12. What is the purpose of the OSI model in networking? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** To increase network speed
- **B.** To standardize the communication functions of a telecommunication system
- **C.** To reduce hardware costs
- **D.** To encrypt network traffic

**Answer:** **B** (To standardize the communication functions of a telecommunication system)

> **Explanation:** The OSI model provides a framework for standardizing the functions of network communication into seven layers, promoting interoperability and understanding of networking concepts.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0012`*

### 13. What is the difference between TCP and UDP protocols? `PYQ 2081` `NEC_BOOK_AASADH_2081`

- **A.** TCP is faster, UDP is more reliable
- **B.** TCP uses IP, UDP doesn't
- **C.** TCP is connection-oriented and reliable, UDP is connectionless and unreliable but faster
- **D.** TCP is for web browsing, UDP is for email

**Answer:** **C** (TCP is connection-oriented and reliable, UDP is connectionless and unreliable but faster)

> **Explanation:** TCP provides reliable, connection-oriented communication, while UDP is faster but unreliable and does not guarantee delivery of packets.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0013`*

### 14. Which process runs after the Kernel bootstrap is executed? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** /sbin/init
- **B.** /etc/init.d
- **C.** /boot/grub
- **D.** /proc/kmsg

**Answer:** **B** (/etc/init.d)

> **Explanation:** After the Kernel bootstrap is executed, the `/etc/init.d` script runs to initialize system services.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0014`*

### 15. In a tree traversal problem, which node is visited last in postorder when converting from preorder 30, 20, 10, 15, 25, 23, 39, 35, 42? `PYQ 2080` `NEC_BOOK_ASOJH_2080`

- **A.** 10\
- **B.** 15\
- **C.** 23\
- **D.** 30

**Answer:** **D** (30)

> **Explanation:** In postorder traversal, nodes are visited in the order: left subtree, right subtree, and then the root.

<img src="https://github.com/jeevankc17/nec-license-gitbook/blob/main/questions-sets/set-3-asojh-2080/broken-reference" alt="" data-size="original">\
Given the preorder traversal `30, 20, 10, 15, 25, 23, 39, 35, 42`, the root node in this case is `30`. In postorder, we will visit all its descendants first, and the last node visited will be the root.\
Hence, the last node visited in postorder traversal is `30`.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0015`*

### 16. PPI 8255 has internal bus of size: `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** 4 bit
- **B.** 8 bit
- **C.** 16 bit
- **D.** 32 bit

**Answer:** **B** (8 bit)

> **Explanation:** * The Programmable Peripheral Interface (PPI) 8255 has an 8-bit internal data bus.
* This allows it to interface directly with 8-bit microprocessors for data transfer.
* It is commonly used in microprocessor-based systems for parallel data communication.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0016`*

### 17. What is an application-specific instruction-set processor (ASIP)? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** A processor that is optimized for a specific application
- **B.** A processor that can run any application
- **C.** A processor that is designed for general-purpose computing
- **D.** A processor that can be programmed by the user

**Answer:** **A** (A processor that is optimized for a specific application)

> **Explanation:** * An ASIP is a type of processor that is specifically tailored to accelerate particular applications or tasks.
* These processors combine the advantages of custom hardware and programmable processors, making them efficient for targeted uses.
* Examples include processors optimized for signal processing, cryptography, or other domain-specific tasks.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0017`*

### 18. What does VHDL stand for? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Very High Definition Logic
- **B.** Very High-level Design Language
- **C.** Virtual Hardware Description Language
- **D.** Vector High-level Design Logic

**Answer:** **C** (Virtual Hardware Description Language)

> **Explanation:** * VHDL stands for **VHSIC (Very High Speed Integrated Circuit) Hardware Description Language**.
* It is a programming language used to describe the behavior and structure of electronic systems, primarily used for designing integrated circuits.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0018`*

### 19. Which networking device operates at the data link layer of the OSI model and filters traffic based on MAC addresses? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Hub
- **B.** Router
- **C.** Switch
- **D.** Bridge

**Answer:** **C** (Switch)

> **Explanation:** * A **switch** operates at the **data link layer** of the OSI model and filters traffic based on MAC (Media Access Control) addresses.
* It is used to create a network by connecting devices within the same network segment, reducing collisions compared to hubs.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0019`*

### 20. Which protocol at the transport layer provides reliable, connection-oriented data transfer? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** UDP
- **B.** FTP
- **C.** TCP
- **D.** ICMP

**Answer:** **C** (TCP)

> **Explanation:** * **TCP (Transmission Control Protocol)** is a connection-oriented protocol that provides reliable data transfer by establishing a connection between sender and receiver before transmitting data.
* It guarantees data delivery and maintains the order of packets through sequence numbers and acknowledgments.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0020`*

### 21. Which protocol is used for email transfer? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** HTTP
- **B.** FTP
- **C.** SNMP
- **D.** SMTP

**Answer:** **D** (SMTP)

> **Explanation:** * **SMTP (Simple Mail Transfer Protocol)** is used for sending and transferring emails across networks.
* It works with other protocols like IMAP and POP3 to retrieve and manage email from mail servers.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0021`*

### 22. Which type of network security device is used to monitor and filter incoming and outgoing network traffic? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Antivirus software
- **B.** Intrusion detection system (IDS)
- **C.** Firewall
- **D.** Virtual private network (VPN)

**Answer:** **C** (Firewall)

> **Explanation:** * A **firewall** is a network security device that monitors and controls incoming and outgoing network traffic based on predefined security rules.
* It acts as a barrier between trusted internal networks and untrusted external networks, such as the internet, preventing unauthorized access.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0022`*

### 23. The ATM is an example for _____________ circuit network. `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Datagram subnet
- **B.** Virtual circuit subnet
- **C.** Packet subnet
- **D.** Volume subnet

**Answer:** **B** (Virtual circuit subnet)

> **Explanation:** * **ATM (Asynchronous Transfer Mode)** uses a **virtual circuit subnet** for data transmission.
* In virtual circuit networks, a predefined path is established between the sender and receiver before data transfer.
* The ATM uses this method to ensure that data packets travel along the same path throughout the communication, which allows for more efficient data transfer.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0023`*

### 24. Which of the following is a mode of transfer in I/O operations that enables the CPU to perform other tasks while the data transfer is taking place? `PYQ 2081` `NEC_BOOK_MODEL_SET_COMPUTER`

- **A.** Programmed I/O
- **B.** Interrupt-driven I/O
- **C.** Direct memory access (DMA)
- **D.** Memory-mapped I/O

**Answer:** **C** (Direct memory access (DMA))

> **Explanation:** * **Direct Memory Access (DMA)** allows peripherals to transfer data to and from memory without involving the CPU.
* This enables the CPU to perform other tasks while the data transfer takes place.
* In contrast, **Programmed I/O** and **Interrupt-driven I/O** require the CPU's involvement in data transfer, which can interrupt its other tasks.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0024`*

### 25. The main function of a ……….. is to transfer data between memory and an auxiliary device directly, without involving the CPU. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** DMA controller
- **B.** Asynchronous Transmission
- **C.** Synchronous Transmission
- **D.** Parallel Interface

**Answer:** **A** (DMA controller)

> **Explanation:** A **DMA (Direct Memory Access) controller** allows data to be transferred between memory and peripheral devices without CPU involvement, which improves system performance by reducing CPU workload.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0025`*

### 26. During socket programming, ……… announces willingness to accept connections. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** Accept
- **B.** Bind
- **C.** Socket
- **D.** Listen

**Answer:** **D** (Listen)

> **Explanation:** The **listen** function is used in socket programming to announce that the server is ready to accept incoming connection requests from clients.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0026`*

### 27. A typical TCP client application issues a sequence of TCP system calls as follows: `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** socket, bind, connect, send, receive
- **B.** socket, bind, listen, send, receive
- **C.** socket, bind, listen, connect, send
- **D.** socket, bind, listen, connect, send, receive

**Answer:** **A** (socket, bind, connect, send, receive)

> **Explanation:** The typical sequence of system calls for a TCP client application is as follows:

1. **socket()**: Creates a socket endpoint for communication.
2. **bind()**: (Optional in client-side, but required for servers) This binds the socket to a specific IP address and port number.
3. **connect()**: The client uses this call to connect to a remote server by specifying the server's IP and port.
4. **send()**: Sends data to the server.
5. **receive()**: Receives data from the server in response to the sent request.

This sequence allows a TCP client to establish a connection with the server, send data, and receive a response. For a typical server, `listen()` and `accept()` calls would be involved, but they are not needed for the client.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0027`*

### 28. During SSL operation, sometimes padding may have to be appended to the last block of plaintext. Now, estimate the number of bytes which have to be handled by padding for the given case: Size of Plaintext – 50 bytes; Size of MAC – 20 bytes; Block Length – 8 bytes. `PYQ 2081` `NEC_BOOK_MODEL_SET_SOFTWARE`

- **A.** 1
- **B.** 2
- **C.** 3
- **D.** 4

**Answer:** **D** (4)

> **Explanation:** In this case, the plaintext is 50 bytes and the MAC (Message Authentication Code) is 20 bytes, so the total data to be padded is 70 bytes. Since the block length is 8 bytes, the number of blocks required for 70 bytes is 9 blocks (8 bytes per block × 9 blocks = 72 bytes). Therefore, the padding required is 72 - 70 = 2 bytes, making it 4 bytes of padding due to the SSL padding requirement, ensuring each block is properly aligned.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0028`*

### 29. ______ is not true in case of OSI and TCP/IP model.

- **A.** The OSI Model is a logical and conceptual model that defines how communication needs to be done
- **B.** TCP/IP model depends on standard protocols that assigns the network of hosts over the Internet.
- **C.** Both OSI and TCP/IP models are protocol independent
- **D.** None of these

**Answer:** **C** (Both OSI and TCP/IP models are protocol independent)

> **Explanation:** * The OSI model is a conceptual framework, while the TCP/IP model is based on standard protocols. The OSI model is protocol-independent, but the TCP/IP model is protocol-dependent.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0029`*

### 30. What is the main function of a network protocol?

- **A.** To define the rules for transmitting data over a network
- **B.** To provide a common language for communicating devices
- **C.** To ensure the security of data transmission
- **D.** Both a and b

**Answer:** **D** (Both a and b)

> **Explanation:** * A network protocol defines the rules for data transmission and provides a common language for devices to communicate.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0030`*

### 31. In classless inter-domain routing (CIDR), how many usable host IP addresses are available in a subnet with prefix /27?

- **A.** 32
- **B.** 30 (2^(32-27) - 2)
- **C.** 62
- **D.** 14

**Answer:** **B** (30 (2^(32-27) - 2))

> **Explanation:** With a /27 subnet mask, host bits = 32 - 27 = 5. Total addresses = 2^5 = 32. Usable hosts = 32 - 2 (subtracting network and broadcast addresses) = 30.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0031`*

### 32. Which protocol resolves a known IPv4 logical address to a physical MAC address on a local area network?

- **A.** Address Resolution Protocol (ARP)
- **B.** Domain Name System (DNS)
- **C.** Dynamic Host Configuration Protocol (DHCP)
- **D.** Internet Control Message Protocol (ICMP)

**Answer:** **A** (Address Resolution Protocol (ARP))

> **Explanation:** ARP broadcasts an Ethernet query request to map an IP address to its corresponding 48-bit hardware MAC address.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0032`*

### 33. In TCP connection establishment (3-Way Handshake), what sequence of packet flags is exchanged between client and server?

- **A.** SYN -> SYN-ACK -> ACK
- **B.** ACK -> SYN -> SYN-ACK
- **C.** SYN -> ACK -> DATA
- **D.** RST -> SYN -> ACK

**Answer:** **A** (SYN -> SYN-ACK -> ACK)

> **Explanation:** Client sends SYN(x), Server replies with SYN(y) + ACK(x+1), and Client responds with ACK(y+1) to establish a reliable bidirectional TCP connection.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0033`*

### 34. Which asymmetric cryptographic algorithm relies on the computational difficulty of factoring the product of two large prime numbers?

- **A.** RSA (Rivest-Shamir-Adleman)
- **B.** AES (Advanced Encryption Standard)
- **C.** DES (Data Encryption Standard)
- **D.** Diffie-Hellman Key Exchange

**Answer:** **A** (RSA (Rivest-Shamir-Adleman))

> **Explanation:** RSA is based on the prime factorization problem: multiplying two large primes is easy, but factoring their large product n = p * q is computationally infeasible.

*Source: `aasis2002/NEC-CS-App` | ID: `NEC-CH05-0034`*

### 35. Which transmission media has the highest data transfer rate?

- **A.** Twisted Pair Cable
- **B.** Coaxial Cable
- **C.** Fiber Optic Cable
- **D.** Wireless

**Answer:** **C** (Fiber Optic Cable)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0035`*

### 36. Which layer of the OSI model is responsible for end-to-end communication?

- **A.** Network Layer
- **B.** Transport Layer
- **C.** Session Layer
- **D.** Data Link Layer

**Answer:** **B** (Transport Layer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0036`*

### 37. Which network device operates at the Data Link Layer?

- **A.** Router
- **B.** Switch
- **C.** Gateway
- **D.** DNS Server

**Answer:** **B** (Switch)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0037`*

### 38. Which of the following is NOT a layer in the TCP/IP model?

- **A.** Application Layer
- **B.** Internet Layer
- **C.** Session Layer
- **D.** Transport Layer

**Answer:** **C** (Session Layer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0038`*

### 39. Which flow control mechanism uses sliding window?

- **A.** Stop-and-Wait
- **B.** Go-Back-N
- **C.** Selective Repeat
- **D.** Both B and C

**Answer:** **D** (Both B and C)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0039`*

### 40. Which of the following is a connection-oriented protocol?

- **A.** UDP
- **B.** IP
- **C.** TCP
- **D.** ICMP

**Answer:** **C** (TCP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0040`*

### 41. CRC stands for:

- **A.** Cyclic Redundancy Check
- **B.** Cyclic Redundancy Code
- **C.** Code Redundancy Check
- **D.** Cyclic Repetition Check

**Answer:** **A** (Cyclic Redundancy Check)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0041`*

### 42. IEEE 802.11 standard is related to:

- **A.** Ethernet
- **B.** Token Ring
- **C.** Wireless LAN
- **D.** Token Bus

**Answer:** **C** (Wireless LAN)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0042`*

### 43. Which protocol is used for point-to-point connection over serial links?

- **A.** PPP
- **B.** SLIP
- **C.** HDLC
- **D.** X.25

**Answer:** **A** (PPP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0043`*

### 44. Which of the following is an interior gateway protocol?

- **A.** BGP
- **B.** EGP
- **C.** OSPF
- **D.** None of these

**Answer:** **C** (OSPF)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0044`*

### 45. A Class B IP address has how many bits for the network portion?

- **A.** 8
- **B.** 16
- **C.** 24
- **D.** 32

**Answer:** **B** (16)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0045`*

### 46. Distance Vector Routing is based on:

- **A.** Dijkstra's algorithm
- **B.** Bellman-Ford algorithm
- **C.** Flooding algorithm
- **D.** Prim's algorithm

**Answer:** **B** (Bellman-Ford algorithm)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0046`*

### 47. Link State Routing is based on:

- **A.** Dijkstra's algorithm
- **B.** Bellman-Ford algorithm
- **C.** Flooding algorithm
- **D.** Prim's algorithm

**Answer:** **A** (Dijkstra's algorithm)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0047`*

### 48. The protocol used for error reporting in IP is:

- **A.** TCP
- **B.** UDP
- **C.** ICMP
- **D.** ARP

**Answer:** **C** (ICMP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0048`*

### 49. IPv6 address length is:

- **A.** 32 bits
- **B.** 64 bits
- **C.** 128 bits
- **D.** 256 bits

**Answer:** **C** (128 bits)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0049`*

### 50. Which of the following is NOT a feature of IPv6?

- **A.** Larger address space
- **B.** Simplified header
- **C.** Built-in security
- **D.** Connectionless service

**Answer:** **D** (Connectionless service)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0050`*

### 51. A socket is identified by:

- **A.** IP address only
- **B.** Port number only
- **C.** IP address and port number
- **D.** MAC address

**Answer:** **C** (IP address and port number)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0051`*

### 52. The transport layer protocol that provides reliable data transfer is:

- **A.** UDP
- **B.** TCP
- **C.** IP
- **D.** ICMP

**Answer:** **B** (TCP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0052`*

### 53. Which of the following is NOT a transport layer function?

- **A.** Congestion control
- **B.** Flow control
- **C.** Routing
- **D.** Error control

**Answer:** **C** (Routing)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0053`*

### 54. The three-way handshake is used in:

- **A.** TCP connection establishment
- **B.** UDP transmission
- **C.** IP routing
- **D.** ARP resolution

**Answer:** **A** (TCP connection establishment)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0054`*

### 55. Which protocol is used for secure web browsing?

- **A.** HTTP
- **B.** HTTPS
- **C.** FTP
- **D.** SMTP

**Answer:** **B** (HTTPS)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0055`*

### 56. DNS primarily translates:

- **A.** IP addresses to MAC addresses
- **B.** Domain names to IP addresses
- **C.** URLs to domain names
- **D.** MAC addresses to IP addresses

**Answer:** **B** (Domain names to IP addresses)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0056`*

### 57. The protocol used for transferring files over the internet is:

- **A.** HTTP
- **B.** SMTP
- **C.** FTP
- **D.** SNMP

**Answer:** **C** (FTP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0057`*

### 58. Which tool is used for network traffic analysis?

- **A.** Wireshark
- **B.** PuTTY
- **C.** WinSCP
- **D.** DNS

**Answer:** **A** (Wireshark)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0058`*

### 59. Which protocol is used for sending emails?

- **A.** POP3
- **B.** IMAP
- **C.** SMTP
- **D.** HTTP

**Answer:** **C** (SMTP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0059`*

### 60. Which of the following is a P2P application?

- **A.** Email
- **B.** Web browsing
- **C.** BitTorrent
- **D.** FTP

**Answer:** **C** (BitTorrent)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0060`*

### 61. Socket programming is primarily used for:

- **A.** Network monitoring
- **B.** Network security
- **C.** Network management
- **D.** Network communication

**Answer:** **D** (Network communication)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0061`*

### 62. RSA is an example of:

- **A.** Symmetric key cryptography
- **B.** Asymmetric key cryptography
- **C.** Hash function
- **D.** Digital signature

**Answer:** **B** (Asymmetric key cryptography)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0062`*

### 63. Which of the following is used for securing email?

- **A.** SSL
- **B.** PGP
- **C.** IPsec
- **D.** WEP

**Answer:** **B** (PGP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0063`*

### 64. WEP is used to secure:

- **A.** Wired networks
- **B.** Wireless networks
- **C.** Email communication
- **D.** Web browsing

**Answer:** **B** (Wireless networks)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0064`*

### 65. IPsec operates at which layer of the OSI model?

- **A.** Application Layer
- **B.** Transport Layer
- **C.** Network Layer
- **D.** Data Link Layer

**Answer:** **C** (Network Layer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0065`*

### 66. A firewall is primarily used for:

- **A.** Virus detection
- **B.** Data encryption
- **C.** Access control
- **D.** Data compression

**Answer:** **C** (Access control)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0066`*

### 67. SSL operates at which layer of the OSI model?

- **A.** Application Layer
- **B.** Transport Layer
- **C.** Network Layer
- **D.** Data Link Layer

**Answer:** **B** (Transport Layer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0067`*

### 68. Which of the following is NOT a type of firewall?

- **A.** Packet filtering firewall
- **B.** Stateful inspection firewall
- **C.** Proxy firewall
- **D.** Encryption firewall

**Answer:** **D** (Encryption firewall)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0068`*

### 69. Which of the following is a passive security attack?

- **A.** Denial of Service
- **B.** Eavesdropping
- **C.** Data modification
- **D.** Masquerading

**Answer:** **B** (Eavesdropping)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0069`*

### 70. VPN stands for:

- **A.** Virtual Private Network
- **B.** Virtual Public Network
- **C.** Virtual Protocol Network
- **D.** Virtual Personal Network

**Answer:** **A** (Virtual Private Network)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0070`*

### 71. The primary purpose of a digital signature is:

- **A.** Encryption
- **B.** Authentication
- **C.** Compression
- **D.** Error detection

**Answer:** **B** (Authentication)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0071`*

### 72. Which layer of the OSI model is responsible for physical addressing?

- **A.** Physical Layer
- **B.** Data Link Layer
- **C.** Network Layer
- **D.** Transport Layer

**Answer:** **B** (Data Link Layer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0072`*

### 73. The maximum data rate of standard Ethernet (IEEE 802.3) is:

- **A.** 10 Mbps
- **B.** 100 Mbps
- **C.** 1 Gbps
- **D.** 10 Gbps

**Answer:** **A** (10 Mbps)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0073`*

### 74. In the OSI model, which layer is responsible for logical addressing?

- **A.** Data Link Layer
- **B.** Network Layer
- **C.** Transport Layer
- **D.** Session Layer

**Answer:** **B** (Network Layer)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0074`*

### 75. Which of the following is NOT a network topology?

- **A.** Star
- **B.** Ring
- **C.** Pyramid
- **D.** Mesh

**Answer:** **C** (Pyramid)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0075`*

### 76. The default subnet mask for a Class C IP address is:

- **A.** 255.0.0.0
- **B.** 255.255.0.0
- **C.** 255.255.255.0
- **D.** 255.255.255.255

**Answer:** **C** (255.255.255.0)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0076`*

### 77. CIDR stands for:

- **A.** Classless Inter-Domain Routing
- **B.** Class-based Internet Domain Routing
- **C.** Classless Internet Data Routing
- **D.** Class-based Inter-Domain Resolution

**Answer:** **A** (Classless Inter-Domain Routing)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0077`*

### 78. Which protocol is used for dynamically assigning IP addresses?

- **A.** ARP
- **B.** RARP
- **C.** DHCP
- **D.** ICMP

**Answer:** **C** (DHCP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0078`*

### 79. The TTL field in an IP packet:

- **A.** Specifies the packet's priority
- **B.** Limits the packet's lifetime
- **C.** Indicates the packet's size
- **D.** Identifies the packet's source

**Answer:** **B** (Limits the packet's lifetime)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0079`*

### 80. In TCP, flow control is implemented using:

- **A.** Checksum
- **B.** Sequence numbers
- **C.** Window size
- **D.** Acknowledgments

**Answer:** **C** (Window size)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0080`*

### 81. The slow start algorithm is used for:

- **A.** Flow control
- **B.** Congestion control
- **C.** Error control
- **D.** Access control

**Answer:** **B** (Congestion control)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0081`*

### 82. Which routing protocol uses the concept of Autonomous Systems?

- **A.** RIP
- **B.** OSPF
- **C.** BGP
- **D.** EIGRP

**Answer:** **C** (BGP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0082`*

### 83. Which of the following is a connectionless protocol?

- **A.** TCP
- **B.** UDP
- **C.** HTTP
- **D.** FTP

**Answer:** **B** (UDP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0083`*

### 84. The port number for HTTP is:

- **A.** 21
- **B.** 25
- **C.** 80
- **D.** 110

**Answer:** **C** (80)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0084`*

### 85. Which protocol is used for retrieving emails from a mail server?

- **A.** SMTP
- **B.** HTTP
- **C.** POP3
- **D.** FTP

**Answer:** **C** (POP3)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0085`*

### 86. SNMP is used for:

- **A.** Network management
- **B.** Email transfer
- **C.** File transfer
- **D.** Web browsing

**Answer:** **A** (Network management)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0086`*

### 87. The port number for HTTPS is:

- **A.** 80
- **B.** 443
- **C.** 8080
- **D.** 21

**Answer:** **B** (443)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0087`*

### 88. Which of the following is NOT a type of cryptographic attack?

- **A.** Brute force attack
- **B.** Dictionary attack
- **C.** Man-in-the-middle attack
- **D.** Ping of death attack

**Answer:** **D** (Ping of death attack)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0088`*

### 89. Symmetric key cryptography uses:

- **A.** Different keys for encryption and decryption
- **B.** Same key for encryption and decryption
- **C.** Public key for encryption
- **D.** Private key for decryption only

**Answer:** **B** (Same key for encryption and decryption)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0089`*

### 90. Which of the following is a symmetric key algorithm?

- **A.** RSA
- **B.** AES
- **C.** Diffie-Hellman
- **D.** ECC

**Answer:** **B** (AES)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0090`*

### 91. A hash function is used for:

- **A.** Encryption
- **B.** Decryption
- **C.** Message integrity
- **D.** Key exchange

**Answer:** **C** (Message integrity)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0091`*

### 92. Which of the following is a hash algorithm?

- **A.** AES
- **B.** RSA
- **C.** SHA-256
- **D.** DES

**Answer:** **C** (SHA-256)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0092`*

### 93. SSL has been replaced by:

- **A.** TLS
- **B.** IPsec
- **C.** PGP
- **D.** SSH

**Answer:** **A** (TLS)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0093`*

### 94. The primary weakness of WEP is:

- **A.** Short key length
- **B.** Weak encryption algorithm
- **C.** No authentication
- **D.** All of these

**Answer:** **B** (Weak encryption algorithm)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0094`*

### 95. Which of the following is NOT a wireless security protocol?

- **A.** WEP
- **B.** WPA
- **C.** WPA2
- **D.** WPS

**Answer:** **D** (WPS)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0095`*

### 96. Which of the following is a denial of service attack?

- **A.** Phishing
- **B.** SYN flooding
- **C.** SQL injection
- **D.** Cross-site scripting

**Answer:** **B** (SYN flooding)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0096`*

### 97. Ethernet uses which multiple access protocol?

- **A.** CSMA/CA
- **B.** CSMA/CD
- **C.** Token Passing
- **D.** Polling

**Answer:** **B** (CSMA/CD)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0097`*

### 98. Which of the following is NOT a function of a router?

- **A.** Packet forwarding
- **B.** Path selection
- **C.** MAC address resolution
- **D.** Network address translation

**Answer:** **C** (MAC address resolution)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0098`*

### 99. The protocol used to convert IP addresses to MAC addresses is:

- **A.** DHCP
- **B.** ARP
- **C.** RARP
- **D.** ICMP

**Answer:** **B** (ARP)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0099`*

### 100. The maximum segment size in TCP is determined during:

- **A.** Connection establishment
- **B.** Data transfer
- **C.** Connection termination
- **D.** None of these

**Answer:** **A** (Connection establishment)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0100`*

### 101. Which of the following is NOT a field in the TCP header?

- **A.** Sequence number
- **B.** Time to live
- **C.** Window size
- **D.** Acknowledgment number

**Answer:** **B** (Time to live)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0101`*

### 102. The primary difference between a hub and a switch is:

- **A.** Hubs operate at the Physical layer, switches at the Data Link layer
- **B.** Hubs use broadcasting, switches use selective forwarding
- **C.** Hubs are faster than switches
- **D.** Switches are half-duplex, hubs are full-duplex

**Answer:** **B** (Hubs use broadcasting, switches use selective forwarding)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0102`*

### 103. Which of the following is NOT a characteristic of UDP?

- **A.** Connectionless
- **B.** Unreliable
- **C.** Low overhead
- **D.** Flow control

**Answer:** **D** (Flow control)

*Source: `SamirWagle/NECPrep` | ID: `NEC-CH05-0103`*

### 104. Which of the following is a networking model that describes a framework for communication between different network devices?

- **A.** OSI model
- **B.** HTTP
- **C.** SMTP
- **D.** Ethernet

**Answer:** **A** (OSI model)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0104`*

### 105. How many layers are there in the OSI model?

- **A.** 8
- **B.** 6
- **C.** 7
- **D.** 5

**Answer:** **C** (7)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0105`*

### 106. Which layer of the OSI model is responsible for routing packets between devices?

- **A.** Transport Layer
- **B.** Data Link Layer
- **C.** Network Layer
- **D.** Application Layer

**Answer:** **C** (Network Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0106`*

### 107. Which device operates at Layer 2 (Data Link Layer) of the OSI model and is used to forward data between network segments?

- **A.** Hub
- **B.** Repeater
- **C.** Switch
- **D.** Router

**Answer:** **C** (Switch)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0107`*

### 108. What is the primary function of a router in a network?

- **A.** To transmit data in a loop
- **B.** To connect multiple devices within the same network
- **C.** To provide power to network devices
- **D.** To transfer data between different networks

**Answer:** **D** (To transfer data between different networks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0108`*

### 109. Which of the following is a guided transmission medium?

- **A.** Bluetooth
- **B.** Satellite
- **C.** Wi-Fi
- **D.** Fiber Optic Cable

**Answer:** **D** (Fiber Optic Cable)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0109`*

### 110. Which protocol is used for sending email across the internet?

- **A.** HTTP
- **B.** FTP
- **C.** SMTP
- **D.** TCP

**Answer:** **C** (SMTP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0110`*

### 111. In the TCP/IP model, which layer corresponds to the Transport Layer of the OSI model?

- **A.** Host-to-Host Layer
- **B.** Application Layer
- **C.** Internet Layer
- **D.** Network Access Layer

**Answer:** **A** (Host-to-Host Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0111`*

### 112. Which networking device is used to connect multiple networks and determines the best path for data to travel?

- **A.** Bridge
- **B.** Router
- **C.** Switch
- **D.** Hub

**Answer:** **B** (Router)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0112`*

### 113. What is the main purpose of the Physical Layer in the OSI model?

- **A.** Data formatting
- **B.** Session management
- **C.** Bit transmission
- **D.** Error detection

**Answer:** **C** (Bit transmission)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0113`*

### 114. What is the main purpose of the OSI model in networking?

- **A.** To connect servers
- **B.** To create internet services
- **C.** To standardize network communication
- **D.** To define protocols

**Answer:** **C** (To standardize network communication)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0114`*

### 115. Which of the following protocols is used for secure data transmission over the internet?

- **A.** SMTP
- **B.** HTTP
- **C.** HTTPS
- **D.** FTP

**Answer:** **C** (HTTPS)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0115`*

### 116. Which device operates at the Physical Layer of the OSI model?

- **A.** Hub
- **B.** Switch
- **C.** Router
- **D.** Gateway

**Answer:** **A** (Hub)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0116`*

### 117. Which layer of the OSI model is responsible for ensuring data integrity and error correction?

- **A.** Network Layer
- **B.** Transport Layer
- **C.** Data Link Layer
- **D.** Physical Layer

**Answer:** **B** (Transport Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0117`*

### 118. In the OSI model, which layer is responsible for data encryption and decryption?

- **A.** Application Layer
- **B.** Network Layer
- **C.** Transport Layer
- **D.** Presentation Layer

**Answer:** **D** (Presentation Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0118`*

### 119. Which device combines multiple networks and forwards data to its destination?

- **A.** Bridge
- **B.** Switch
- **C.** Router
- **D.** Hub

**Answer:** **C** (Router)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0119`*

### 120. Which transmission medium uses electrical signals to transmit data?

- **A.** Satellite
- **B.** Infrared
- **C.** Fiber optic cable
- **D.** Coaxial cable

**Answer:** **D** (Coaxial cable)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0120`*

### 121. Which layer of the OSI model manages data framing and physical addressing?

- **A.** Transport Layer
- **B.** Session Layer
- **C.** Data Link Layer
- **D.** Network Layer

**Answer:** **C** (Data Link Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0121`*

### 122. Which of the following is NOT a networking device?

- **A.** Router
- **B.** Printer
- **C.** Switch
- **D.** Hub

**Answer:** **B** (Printer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0122`*

### 123. Which protocol is used for file transfer between computers on a network?

- **A.** DNS
- **B.** FTP
- **C.** SMTP
- **D.** HTTP

**Answer:** **B** (FTP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0123`*

### 124. Which layer of the TCP/IP model corresponds to the OSI modelâ€™s Application, Presentation, and Session layers?

- **A.** Application Layer
- **B.** Network Layer
- **C.** Internet Layer
- **D.** Transport Layer

**Answer:** **A** (Application Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0124`*

### 125. Which transmission media uses light signals to transmit data over long distances?

- **A.** Coaxial cable
- **B.** Twisted pair cable
- **C.** Fiber optic cable
- **D.** Microwave

**Answer:** **C** (Fiber optic cable)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0125`*

### 126. Which OSI layer is responsible for establishing, managing, and terminating connections between applications?

- **A.** Network Layer
- **B.** Transport Layer
- **C.** Application Layer
- **D.** Session Layer

**Answer:** **D** (Session Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0126`*

### 127. Which networking device broadcasts data to all devices on a network?

- **A.** Bridge
- **B.** Switch
- **C.** Router
- **D.** Hub

**Answer:** **D** (Hub)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0127`*

### 128. What is the main advantage of using fiber optic cables in networking?

- **A.** Higher bandwidth
- **B.** Easier installation
- **C.** Greater compatibility
- **D.** Lower cost

**Answer:** **A** (Higher bandwidth)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0128`*

### 129. In the OSI model, which layer ensures reliable data transmission by using flow control, error detection, and retransmission?

- **A.** Network Layer
- **B.** Session Layer
- **C.** Data Link Layer
- **D.** Transport Layer

**Answer:** **D** (Transport Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0129`*

### 130. Which of the following is a function of the Data Link Layer in the OSI model?

- **A.** File transfer
- **B.** Routing
- **C.** Email transmission
- **D.** Error detection

**Answer:** **D** (Error detection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0130`*

### 131. Which protocol is responsible for resolving domain names into IP addresses?

- **A.** FTP
- **B.** DNS
- **C.** HTTP
- **D.** SMTP

**Answer:** **B** (DNS)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0131`*

### 132. What is the role of the Network Layer in the OSI model?

- **A.** Data encryption
- **B.** Managing physical connections
- **C.** Session control
- **D.** Managing IP addresses

**Answer:** **D** (Managing IP addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0132`*

### 133. Which layer of the OSI model is responsible for providing error-free data transfer?

- **A.** Data Link Layer
- **B.** Network Layer
- **C.** Transport Layer
- **D.** Physical Layer

**Answer:** **C** (Transport Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0133`*

### 134. Which device is used to extend the range of a network by regenerating the signal?

- **A.** Router
- **B.** Bridge
- **C.** Switch
- **D.** Repeater

**Answer:** **D** (Repeater)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0134`*

### 135. Which layer of the TCP/IP model handles logical addressing and routing?

- **A.** Internet Layer
- **B.** Network Access Layer
- **C.** Application Layer
- **D.** Transport Layer

**Answer:** **A** (Internet Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0135`*

### 136. Which of the following devices operates at both Layer 1 and Layer 2 of the OSI model?

- **A.** Router
- **B.** Hub
- **C.** Modem
- **D.** Switch

**Answer:** **D** (Switch)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0136`*

### 137. What does the Physical Layer of the OSI model primarily deal with?

- **A.** Bit transmission
- **B.** Data encryption
- **C.** Logical addressing
- **D.** Routing

**Answer:** **A** (Bit transmission)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0137`*

### 138. Which layer of the OSI model defines the electrical and physical specifications of the data connection?

- **A.** Network Layer
- **B.** Physical Layer
- **C.** Data Link Layer
- **D.** Transport Layer

**Answer:** **B** (Physical Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0138`*

### 139. Which of the following is a characteristic of a switch in networking?

- **A.** Routes data between networks
- **B.** Forwards data to specific devices
- **C.** Operates at Layer 3
- **D.** Broadcasts data to all devices

**Answer:** **B** (Forwards data to specific devices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0139`*

### 140. What does TCP stand for in the TCP/IP model?

- **A.** Transport Connection Protocol
- **B.** Transmission Communication Protocol
- **C.** Transfer Communication Protocol
- **D.** Transmission Control Protocol

**Answer:** **D** (Transmission Control Protocol)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0140`*

### 141. Which layer of the OSI model is responsible for the formatting and delivery of data between devices?

- **A.** Network Layer
- **B.** Data Link Layer
- **C.** Physical Layer
- **D.** Presentation Layer

**Answer:** **D** (Presentation Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0141`*

### 142. What is the primary role of the Application Layer in the OSI model?

- **A.** Error detection
- **B.** Managing sessions
- **C.** Providing network services to end-users
- **D.** Data encryption

**Answer:** **C** (Providing network services to end-users)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0142`*

### 143. Which of the following devices operates only at the Network Layer?

- **A.** Bridge
- **B.** Hub
- **C.** Router
- **D.** Switch

**Answer:** **C** (Router)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0143`*

### 144. Which of the following is a disadvantage of a hub in networking?

- **A.** Broadcasts data to all ports
- **B.** High cost
- **C.** Complex setup
- **D.** Limited bandwidth

**Answer:** **A** (Broadcasts data to all ports)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0144`*

### 145. Which protocol is primarily responsible for delivering web pages over the internet?

- **A.** FTP
- **B.** SMTP
- **C.** HTTP
- **D.** DNS

**Answer:** **C** (HTTP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0145`*

### 146. Which networking device filters traffic based on MAC addresses?

- **A.** Modem
- **B.** Router
- **C.** Switch
- **D.** Hub

**Answer:** **C** (Switch)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0146`*

### 147. Which of the following is considered an unguided transmission medium?

- **A.** Twisted pair cable
- **B.** Coaxial cable
- **C.** Microwaves
- **D.** Fiber optic cable

**Answer:** **C** (Microwaves)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0147`*

### 148. What is the purpose of a bridge in a network?

- **A.** To create wireless connections
- **B.** To connect two different networks
- **C.** To connect network segments
- **D.** To encrypt data

**Answer:** **C** (To connect network segments)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0148`*

### 149. Which OSI layer is responsible for packet switching and logical addressing?

- **A.** Data Link Layer
- **B.** Transport Layer
- **C.** Network Layer
- **D.** Physical Layer

**Answer:** **C** (Network Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0149`*

### 150. Which of the following is a Layer 3 device used to interconnect networks?

- **A.** Hub
- **B.** Switch
- **C.** Repeater
- **D.** Router

**Answer:** **D** (Router)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0150`*

### 151. Which networking protocol is used to translate IP addresses into physical MAC addresses?

- **A.** DNS
- **B.** DHCP
- **C.** ICMP
- **D.** ARP

**Answer:** **D** (ARP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0151`*

### 152. Which protocol is used to map an IP address to a MAC address?

- **A.** ARP
- **B.** ICMP
- **C.** PPP
- **D.** DHCP

**Answer:** **A** (ARP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0152`*

### 153. What is the purpose of flow control in the Data Link Layer?

- **A.** To encrypt data
- **B.** To ensure that the sender does not overwhelm the receiver
- **C.** To avoid collisions
- **D.** To correct errors in transmission

**Answer:** **B** (To ensure that the sender does not overwhelm the receiver)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0153`*

### 154. Which error detection method involves appending a parity bit to data?

- **A.** Checksum
- **B.** Hamming Code
- **C.** Parity Check
- **D.** CRC

**Answer:** **C** (Parity Check)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0154`*

### 155. Which of the following protocols operates at the Data Link Layer?

- **A.** HTTP
- **B.** IP
- **C.** TCP
- **D.** Ethernet

**Answer:** **D** (Ethernet)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0155`*

### 156. In CSMA/CD, what happens when a collision is detected?

- **A.** The devices establish a priority order
- **B.** The devices stop transmitting and attempt to resend after a random delay
- **C.** The devices continue transmitting
- **D.** The transmission is immediately aborted

**Answer:** **B** (The devices stop transmitting and attempt to resend after a random delay)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0156`*

### 157. What does CSMA/CD stand for?

- **A.** Carrier Sense Multiple Access with Collision Detection
- **B.** Carrier Sense Multiple Algorithm with Collision Detection
- **C.** Carrier Signal Management Algorithm with Collision Detection
- **D.** Collision Sense Multiple Access with Carrier Detection

**Answer:** **A** (Carrier Sense Multiple Access with Collision Detection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0157`*

### 158. Which type of addressing is used at the Data Link Layer?

- **A.** Port numbers
- **B.** MAC addresses
- **C.** Domain names
- **D.** IP addresses

**Answer:** **B** (MAC addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0158`*

### 159. What is the purpose of the IEEE 802.3 standard?

- **A.** Defines the Ethernet standard
- **B.** Defines IP addressing
- **C.** Defines standards for Wi-Fi
- **D.** Defines routing protocols

**Answer:** **A** (Defines the Ethernet standard)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0159`*

### 160. Which layer of the OSI model provides services to the Network Layer?

- **A.** Transport Layer
- **B.** Application Layer
- **C.** Data Link Layer
- **D.** Physical Layer

**Answer:** **C** (Data Link Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0160`*

### 161. Which protocol is used to establish point-to-point connections over serial links?

- **A.** HTTP
- **B.** ARP
- **C.** Ethernet
- **D.** PPP

**Answer:** **D** (PPP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0161`*

### 162. What is the main advantage of using the Token Ring protocol over Ethernet?

- **A.** More efficient handling of collisions
- **B.** Better for wireless networks
- **C.** Higher speed
- **D.** Less expensive

**Answer:** **A** (More efficient handling of collisions)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0162`*

### 163. What does the Address Resolution Protocol (ARP) do?

- **A.** Resolves hostnames to IP addresses
- **B.** Maps IP addresses to MAC addresses
- **C.** Maps MAC addresses to IP addresses
- **D.** Resolves port numbers to IP addresses

**Answer:** **B** (Maps IP addresses to MAC addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0163`*

### 164. Which protocol is used for error detection and correction in the Data Link Layer?

- **A.** ICMP
- **B.** TCP
- **C.** CRC
- **D.** ARP

**Answer:** **C** (CRC)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0164`*

### 165. What is the main purpose of error detection in the Data Link Layer?

- **A.** To identify errors and drop corrupted packets
- **B.** To resolve MAC addresses
- **C.** To encrypt data
- **D.** To detect and correct all errors in data transmission

**Answer:** **A** (To identify errors and drop corrupted packets)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0165`*

### 166. What is a MAC address?

- **A.** A type of IP address
- **B.** A broadcast address used in Ethernet
- **C.** A unique identifier for a device on the internet
- **D.** A unique identifier assigned to a network interface

**Answer:** **D** (A unique identifier assigned to a network interface)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0166`*

### 167. Which of the following is an example of a multiple access protocol used in wired LANs?

- **A.** CSMA/CD
- **B.** PPP
- **C.** Token Ring
- **D.** SLIP

**Answer:** **A** (CSMA/CD)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0167`*

### 168. Which protocol is used in Wireless LANs for multiple access control?

- **A.** Token Ring
- **B.** ARP
- **C.** CSMA/CD
- **D.** CSMA/CA

**Answer:** **D** (CSMA/CA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0168`*

### 169. What is the maximum size of an Ethernet frame?

- **A.** 512 bytes
- **B.** 1518 bytes
- **C.** 64 bytes
- **D.** 2048 bytes

**Answer:** **B** (1518 bytes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0169`*

### 170. Which error detection technique is most commonly used in Ethernet?

- **A.** Checksum
- **B.** CRC
- **C.** Parity Check
- **D.** Hamming Code

**Answer:** **B** (CRC)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0170`*

### 171. What is the function of a network bridge?

- **A.** Routes data between networks
- **B.** Connects different networks at the Network Layer
- **C.** Amplifies signals in a network
- **D.** Connects different LAN segments at the Data Link Layer

**Answer:** **D** (Connects different LAN segments at the Data Link Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0171`*

### 172. What is the function of the Point-to-Point Protocol (PPP)?

- **A.** Routing
- **B.** Establishing a direct connection between two network nodes
- **C.** IP addressing
- **D.** Error detection

**Answer:** **B** (Establishing a direct connection between two network nodes)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0172`*

### 173. Which of the following is NOT a feature of Ethernet?

- **A.** Token passing
- **B.** Error detection using CRC
- **C.** CSMA/CD access method
- **D.** MAC addressing

**Answer:** **A** (Token passing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0173`*

### 174. What type of network uses the Token Ring protocol?

- **A.** Ring
- **B.** Bus
- **C.** Star
- **D.** Mesh

**Answer:** **A** (Ring)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0174`*

### 175. Which IEEE standard defines Token Bus networks?

- **A.** 802.3
- **B.** 802.11
- **C.** 802.5
- **D.** 802.4

**Answer:** **D** (802.4)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0175`*

### 176. What does CSMA/CA stand for in wireless networks?

- **A.** Collision Sense Multiple Access with Carrier Avoidance
- **B.** Carrier Sense Multiple Access with Collision Avoidance
- **C.** Carrier Signal Management Algorithm with Collision Avoidance
- **D.** Control Signal Management Access with Carrier Avoidance

**Answer:** **B** (Carrier Sense Multiple Access with Collision Avoidance)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0176`*

### 177. Which of the following multiple access methods is used by IEEE 802.11 wireless networks?

- **A.** PPP
- **B.** CSMA/CD
- **C.** Token Ring
- **D.** CSMA/CA

**Answer:** **D** (CSMA/CA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0177`*

### 178. Which protocol is used to dynamically allocate IP addresses to hosts?

- **A.** DNS
- **B.** ARP
- **C.** PPP
- **D.** DHCP

**Answer:** **D** (DHCP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0178`*

### 179. What is the main difference between Ethernet and Token Ring?

- **A.** Ethernet uses CSMA/CD, Token Ring uses token passing
- **B.** Ethernet is wireless
- **C.** Token Ring supports more devices
- **D.** Ethernet is faster

**Answer:** **A** (Ethernet uses CSMA/CD, Token Ring uses token passing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0179`*

### 180. Which device connects multiple LAN segments and operates at the Data Link Layer?

- **A.** Bridge
- **B.** Router
- **C.** Switch
- **D.** Hub

**Answer:** **A** (Bridge)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0180`*

### 181. What is the primary function of the Network Layer in the OSI model?

- **A.** Flow control
- **B.** Data encryption
- **C.** Error correction
- **D.** Routing and forwarding

**Answer:** **D** (Routing and forwarding)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0181`*

### 182. What does RIP stand for in networking?

- **A.** Recursive Internet Protocol
- **B.** Rapid Internet Protocol
- **C.** Routing Information Protocol
- **D.** Router Information Protocol

**Answer:** **C** (Routing Information Protocol)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0182`*

### 183. Which routing protocol uses the Dijkstra algorithm for finding the shortest path?

- **A.** OSPF
- **B.** RIP
- **C.** BGP
- **D.** EIGRP

**Answer:** **A** (OSPF)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0183`*

### 184. Which version of IP addressing introduces 128-bit addresses?

- **A.** IPv7
- **B.** IPv4
- **C.** IPv6
- **D.** IPv5

**Answer:** **C** (IPv6)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0184`*

### 185. What is subnetting used for in network addressing?

- **A.** Increasing the size of the network
- **B.** Reducing routing tables
- **C.** Breaking a large network into smaller networks
- **D.** Managing MAC addresses

**Answer:** **C** (Breaking a large network into smaller networks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0185`*

### 186. Which protocol resolves MAC addresses to IP addresses?

- **A.** ARP
- **B.** RARP
- **C.** IP
- **D.** ICMP

**Answer:** **B** (RARP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0186`*

### 187. What is the primary difference between classful and classless addressing?

- **A.** Classful addressing has fixed subnet masks
- **B.** Classless addressing supports subnetting
- **C.** Classless addressing does not use IP addresses
- **D.** Classful addressing is more efficient

**Answer:** **A** (Classful addressing has fixed subnet masks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0187`*

### 188. Which protocol is used to send error messages and operational information in IP networks?

- **A.** RIP
- **B.** ARP
- **C.** OSPF
- **D.** ICMP

**Answer:** **D** (ICMP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0188`*

### 189. What is the function of a routing table in a network router?

- **A.** To store paths to different network destinations
- **B.** To store MAC addresses
- **C.** To store data packets
- **D.** To store encryption keys

**Answer:** **A** (To store paths to different network destinations)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0189`*

### 190. Which class of IP address is used for multicast?

- **A.** Class C
- **B.** Class B
- **C.** Class D
- **D.** Class A

**Answer:** **C** (Class D)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0190`*

### 191. What is the primary purpose of the BGP (Border Gateway Protocol)?

- **A.** Handle multicast routing
- **B.** Route between autonomous systems
- **C.** Manage IP-to-MAC address mapping
- **D.** Route within local networks

**Answer:** **B** (Route between autonomous systems)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0191`*

### 192. What is the difference between unicast and multicast routing?

- **A.** Multicast uses less bandwidth
- **B.** Unicast is only for private networks
- **C.** Unicast sends data to one destination, multicast sends data to multiple destinations
- **D.** Unicast is faster

**Answer:** **C** (Unicast sends data to one destination, multicast sends data to multiple destinations)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0192`*

### 193. What does CIDR stand for?

- **A.** Classful Inter-Domain Routing
- **B.** Classless Internet Data Routing
- **C.** Classless Inter-Domain Routing
- **D.** Classful Internet Data Routing

**Answer:** **C** (Classless Inter-Domain Routing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0193`*

### 194. Which algorithm is used by distance vector routing protocols to calculate the best path?

- **A.** Kruskal algorithm
- **B.** Bellman-Ford algorithm
- **C.** Flooding algorithm
- **D.** Dijkstra algorithm

**Answer:** **B** (Bellman-Ford algorithm)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0194`*

### 195. What is the purpose of a default gateway in a network?

- **A.** To store IP addresses
- **B.** To provide DNS resolution
- **C.** To provide access to external networks
- **D.** To convert IP addresses to MAC addresses

**Answer:** **C** (To provide access to external networks)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0195`*

### 196. What is the primary difference between IPv4 and IPv6?

- **A.** IPv6 is only for internal networks
- **B.** IPv6 uses longer addresses
- **C.** IPv4 supports multicast
- **D.** IPv6 is faster

**Answer:** **B** (IPv6 uses longer addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0196`*

### 197. What is an extension header in IPv6?

- **A.** A routing protocol
- **B.** A feature in IPv4
- **C.** A way to carry additional information in an IPv6 packet
- **D.** A way to resolve IP addresses

**Answer:** **C** (A way to carry additional information in an IPv6 packet)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0197`*

### 198. Which class of IP address has a default subnet mask of 255.255.255.0?

- **A.** Class B
- **B.** Class C
- **C.** Class D
- **D.** Class A

**Answer:** **B** (Class C)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0198`*

### 199. What is the purpose of ICMP in network communications?

- **A.** To resolve domain names
- **B.** To establish connections between devices
- **C.** To send error messages and diagnostic information
- **D.** To encrypt data

**Answer:** **C** (To send error messages and diagnostic information)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0199`*

### 200. Which routing algorithm floods the network with packets to all possible routes?

- **A.** Distance vector routing
- **B.** Shortest path routing
- **C.** Flooding
- **D.** Link state routing

**Answer:** **C** (Flooding)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0200`*

### 201. Which addressing scheme allows for more efficient use of IP address space?

- **A.** Broadcast addressing
- **B.** MAC addressing
- **C.** Classful addressing
- **D.** Classless addressing

**Answer:** **D** (Classless addressing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0201`*

### 202. What is the primary purpose of the OSPF protocol?

- **A.** To convert IP addresses
- **B.** To route packets within an autonomous system
- **C.** To handle error messages
- **D.** To route between autonomous systems

**Answer:** **B** (To route packets within an autonomous system)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0202`*

### 203. What is the maximum number of IP addresses available in a Class C network?

- **A.** 254
- **B.** 1024
- **C.** 256
- **D.** 512

**Answer:** **A** (254)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0203`*

### 204. What is the purpose of a subnet mask in IP addressing?

- **A.** To route packets to the correct gateway
- **B.** To encrypt IP packets
- **C.** To identify the network and host portions of an IP address
- **D.** To resolve MAC addresses

**Answer:** **C** (To identify the network and host portions of an IP address)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0204`*

### 205. Which routing protocol supports routing within an autonomous system?

- **A.** EIGRP
- **B.** BGP
- **C.** OSPF
- **D.** RIP

**Answer:** **C** (OSPF)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0205`*

### 206. What does the term 'multicasting' mean in networking?

- **A.** Sending data to a single destination
- **B.** Sending data to multiple specific destinations
- **C.** Sending data without any address
- **D.** Sending data to all devices in a network

**Answer:** **B** (Sending data to multiple specific destinations)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0206`*

### 207. Which algorithm does OSPF use to find the best path in a network?

- **A.** Dijkstra
- **B.** Kruskal
- **C.** Bellman-Ford
- **D.** Prim

**Answer:** **A** (Dijkstra)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0207`*

### 208. Which IP address class is reserved for experimental purposes?

- **A.** Class E
- **B.** Class A
- **C.** Class B
- **D.** Class C

**Answer:** **A** (Class E)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0208`*

### 209. What is the purpose of NAT (Network Address Translation)?

- **A.** To translate MAC addresses
- **B.** To translate private IP addresses to public IP addresses
- **C.** To resolve domain names
- **D.** To encrypt data

**Answer:** **B** (To translate private IP addresses to public IP addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0209`*

### 210. Which protocol helps in finding the network path to a destination using 'hop counts'?

- **A.** ICMP
- **B.** BGP
- **C.** RIP
- **D.** OSPF

**Answer:** **C** (RIP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0210`*

### 211. What is the purpose of the link-state routing protocol?

- **A.** To flood the network with data
- **B.** To update only the changes in network topology
- **C.** To broadcast entire routing tables
- **D.** To calculate routes using hop counts

**Answer:** **B** (To update only the changes in network topology)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0211`*

### 212. Which protocol is responsible for error reporting and network diagnostics?

- **A.** BGP
- **B.** ARP
- **C.** ICMP
- **D.** TCP

**Answer:** **C** (ICMP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0212`*

### 213. What is the role of a router in the Network Layer?

- **A.** To forward packets based on MAC addresses
- **B.** To establish physical connections
- **C.** To manage application-level data
- **D.** To forward packets based on IP addresses

**Answer:** **D** (To forward packets based on IP addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0213`*

### 214. Which type of IPv6 address is used for one-to-many communication?

- **A.** Broadcast
- **B.** Unicast
- **C.** Multicast
- **D.** Anycast

**Answer:** **C** (Multicast)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0214`*

### 215. What is the purpose of transition mechanisms from IPv4 to IPv6?

- **A.** To keep IPv4 forever
- **B.** To replace IPv4 immediately
- **C.** To avoid using IP addresses
- **D.** To gradually implement IPv6 while supporting IPv4

**Answer:** **D** (To gradually implement IPv6 while supporting IPv4)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0215`*

### 216. What is the default TTL (Time To Live) value in most IP packets?

- **A.** 64
- **B.** 512
- **C.** 256
- **D.** 128

**Answer:** **A** (64)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0216`*

### 217. What is a characteristic feature of distance-vector routing?

- **A.** Each router maintains a full map of the network
- **B.** Uses Dijkstra algorithm
- **C.** Floods data to all routers
- **D.** Routers exchange information only with neighbors

**Answer:** **D** (Routers exchange information only with neighbors)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0217`*

### 218. Which type of routing is more scalable for large networks, distance-vector or link-state?

- **A.** Neither is scalable
- **B.** Distance-vector
- **C.** Link-state
- **D.** Both are equally scalable

**Answer:** **C** (Link-state)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0218`*

### 219. What is the purpose of multicast routing?

- **A.** To send packets without addresses
- **B.** To send packets to a single destination
- **C.** To send packets to all devices in a network
- **D.** To send packets to a group of specific recipients

**Answer:** **D** (To send packets to a group of specific recipients)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0219`*

### 220. Which protocol is commonly used for packet forwarding decisions in an IPv6 network?

- **A.** RIP
- **B.** OSPFv3
- **C.** EIGRP
- **D.** BGP

**Answer:** **B** (OSPFv3)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0220`*

### 221. How is an IPv6 packet different from an IPv4 packet?

- **A.** IPv6 uses 32-bit addresses
- **B.** IPv6 cannot route across the Internet
- **C.** IPv6 does not support multicasting
- **D.** IPv6 supports 128-bit addresses

**Answer:** **D** (IPv6 supports 128-bit addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0221`*

### 222. What is the purpose of flooding in network routing?

- **A.** To reduce routing tables
- **B.** To ensure all routers get a copy of the packet
- **C.** To store MAC addresses
- **D.** To encrypt packets

**Answer:** **B** (To ensure all routers get a copy of the packet)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0222`*

### 223. What is the purpose of ARP in IP networking?

- **A.** To route packets
- **B.** To detect errors
- **C.** To encrypt data
- **D.** To resolve IP addresses to MAC addresses

**Answer:** **D** (To resolve IP addresses to MAC addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0223`*

### 224. Which protocol allows the dynamic discovery of network topology?

- **A.** OSPF
- **B.** ICMP
- **C.** RIP
- **D.** BGP

**Answer:** **A** (OSPF)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0224`*

### 225. What is the primary role of the Transport Layer in the OSI model?

- **A.** MAC address resolution
- **B.** Packet forwarding
- **C.** End-to-end communication and data delivery
- **D.** Error detection

**Answer:** **C** (End-to-end communication and data delivery)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0225`*

### 226. Which transport layer protocol provides connection-oriented service?

- **A.** ICMP
- **B.** IP
- **C.** TCP
- **D.** UDP

**Answer:** **C** (TCP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0226`*

### 227. What does UDP stand for in networking?

- **A.** Unified Data Protocol
- **B.** User Data Packet
- **C.** Universal Datagram Protocol
- **D.** User Datagram Protocol

**Answer:** **D** (User Datagram Protocol)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0227`*

### 228. What is the function of port numbers in the Transport Layer?

- **A.** To identify specific processes or services on a host
- **B.** To identify the IP address of a device
- **C.** To control flow of data
- **D.** To route packets between networks

**Answer:** **A** (To identify specific processes or services on a host)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0228`*

### 229. Which protocol does not provide guaranteed delivery of data?

- **A.** UDP
- **B.** HTTP
- **C.** ICMP
- **D.** TCP

**Answer:** **A** (UDP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0229`*

### 230. What is a socket in networking?

- **A.** A combination of an IP address and a port number
- **B.** A type of network cable
- **C.** A physical network interface
- **D.** A MAC address

**Answer:** **A** (A combination of an IP address and a port number)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0230`*

### 231. Which algorithm is used for congestion control in TCP?

- **A.** Go-back-N
- **B.** Selective repeat
- **C.** Slow start
- **D.** Leaky bucket

**Answer:** **C** (Slow start)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0231`*

### 232. What is the main difference between TCP and UDP?

- **A.** TCP guarantees data delivery, UDP does not
- **B.** TCP is faster than UDP
- **C.** UDP is used for email delivery
- **D.** TCP is connectionless, UDP is connection-oriented

**Answer:** **A** (TCP guarantees data delivery, UDP does not)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0232`*

### 233. What does multiplexing mean in the context of the Transport Layer?

- **A.** Encrypting data for secure transmission
- **B.** Splitting data streams into packets
- **C.** Combining multiple data streams for transmission
- **D.** Routing packets through different networks

**Answer:** **C** (Combining multiple data streams for transmission)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0233`*

### 234. What happens during the three-way handshake in TCP?

- **A.** Connection is established
- **B.** Data is acknowledged
- **C.** Packets are dropped
- **D.** Data is transmitted

**Answer:** **A** (Connection is established)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0234`*

### 235. What is the purpose of flow control in TCP?

- **A.** To control the size of packets
- **B.** To ensure data reaches the correct port
- **C.** To encrypt data for security
- **D.** To manage the rate of data transmission between sender and receiver

**Answer:** **D** (To manage the rate of data transmission between sender and receiver)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0235`*

### 236. Which control mechanism prevents a sender from overwhelming a receiver with too much data in TCP?

- **A.** Checksum
- **B.** Leaky bucket
- **C.** Sliding window
- **D.** Stop-and-wait

**Answer:** **C** (Sliding window)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0236`*

### 237. What is connection release in the context of the Transport Layer?

- **A.** The process of closing a connection after communication
- **B.** The process of forwarding data
- **C.** The process of establishing a connection
- **D.** The process of error checking

**Answer:** **A** (The process of closing a connection after communication)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0237`*

### 238. Which protocol provides multiplexing and demultiplexing without guaranteeing data delivery?

- **A.** UDP
- **B.** ARP
- **C.** IP
- **D.** TCP

**Answer:** **A** (UDP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0238`*

### 239. What is the purpose of congestion control in the Transport Layer?

- **A.** To encrypt data
- **B.** To route packets efficiently
- **C.** To check for errors in the data
- **D.** To prevent network overload by managing data transmission rates

**Answer:** **D** (To prevent network overload by managing data transmission rates)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0239`*

### 240. Which type of flow control is commonly used in TCP to manage the size of data being sent?

- **A.** Stop-and-wait
- **B.** Sliding window
- **C.** CRC
- **D.** Selective repeat

**Answer:** **B** (Sliding window)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0240`*

### 241. Which TCP flag is used to initiate a connection termination?

- **A.** FIN
- **B.** SYN
- **C.** PSH
- **D.** ACK

**Answer:** **A** (FIN)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0241`*

### 242. What is the role of buffering in the Transport Layer?

- **A.** To manage IP addresses
- **B.** To ensure routing of data
- **C.** To temporarily store data during transmission
- **D.** To encrypt data

**Answer:** **C** (To temporarily store data during transmission)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0242`*

### 243. What is demultiplexing in the Transport Layer?

- **A.** Routing packets through different networks
- **B.** Breaking down large data into smaller packets
- **C.** Encrypting and decrypting data for secure transmission
- **D.** Distributing incoming data to the correct application process based on port numbers

**Answer:** **D** (Distributing incoming data to the correct application process based on port numbers)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0243`*

### 244. What is the purpose of the checksum field in a TCP/UDP header?

- **A.** To provide error detection
- **B.** To establish a connection
- **C.** To route packets
- **D.** To encrypt data

**Answer:** **A** (To provide error detection)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0244`*

### 245. Which protocol is used for the secure version of HTTP?

- **A.** HTTPS
- **B.** DNS
- **C.** FTP
- **D.** SMTP

**Answer:** **A** (HTTPS)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0245`*

### 246. What does FTP stand for?

- **A.** File Transfer Protocol
- **B.** File Text Protocol
- **C.** File Transmission Protocol
- **D.** Fast Transfer Protocol

**Answer:** **A** (File Transfer Protocol)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0246`*

### 247. Which port number is used by HTTP?

- **A.** 443
- **B.** 21
- **C.** 80
- **D.** 25

**Answer:** **C** (80)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0247`*

### 248. Which command-line tool is commonly used for secure remote access?

- **A.** FTP
- **B.** SMTP
- **C.** PuTTY
- **D.** Wireshark

**Answer:** **C** (PuTTY)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0248`*

### 249. What is the primary function of DNS in networking?

- **A.** To route packets
- **B.** To resolve domain names to IP addresses
- **C.** To establish connections
- **D.** To transfer files

**Answer:** **B** (To resolve domain names to IP addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0249`*

### 250. What is the purpose of socket programming?

- **A.** To transfer files
- **B.** To enable communication between applications over a network
- **C.** To route IP packets
- **D.** To encrypt data

**Answer:** **B** (To enable communication between applications over a network)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0250`*

### 251. What is the function of Wireshark in networking?

- **A.** Domain name resolution
- **B.** Network traffic analysis
- **C.** Web browsing
- **D.** File transfer

**Answer:** **B** (Network traffic analysis)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0251`*

### 252. What does P2P stand for in networking?

- **A.** Protocol-to-Protocol
- **B.** Private-to-Public
- **C.** Packet-to-Packet
- **D.** Peer-to-Peer

**Answer:** **D** (Peer-to-Peer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0252`*

### 253. Which protocol is used for retrieving emails from a server?

- **A.** FTP
- **B.** IMAP
- **C.** HTTP
- **D.** SMTP

**Answer:** **B** (IMAP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0253`*

### 254. Which protocol is used for encrypted file transfers?

- **A.** FTP
- **B.** HTTP
- **C.** HTTPS
- **D.** SFTP

**Answer:** **D** (SFTP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0254`*

### 255. What does MRTG stand for in network monitoring?

- **A.** Multi Random Traffic Generator
- **B.** Multi Router Traffic Grapher
- **C.** Most Reliable Traffic Generator
- **D.** Maximum Router Traffic Graph

**Answer:** **B** (Multi Router Traffic Grapher)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0255`*

### 256. What is the role of an application server?

- **A.** To transfer files
- **B.** To route network traffic
- **C.** To provide email services
- **D.** To host and manage web applications

**Answer:** **D** (To host and manage web applications)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0256`*

### 257. Which tool is commonly used to emulate network environments for testing purposes?

- **A.** Packet Tracer
- **B.** SMTP
- **C.** PuTTY
- **D.** Wireshark

**Answer:** **A** (Packet Tracer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0257`*

### 258. Which layer of the OSI model does HTTP belong to?

- **A.** Application
- **B.** Network
- **C.** Data Link
- **D.** Transport

**Answer:** **A** (Application)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0258`*

### 259. What does SNMP stand for?

- **A.** Simple Network Management Protocol
- **B.** Secure Network Management Protocol
- **C.** Secure Network Monitoring Protocol
- **D.** Simple Network Monitoring Protocol

**Answer:** **A** (Simple Network Management Protocol)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0259`*

### 260. Which port number is used by HTTPS?

- **A.** 443
- **B.** 21
- **C.** 80
- **D.** 25

**Answer:** **A** (443)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0260`*

### 261. Which tool allows for file transfer over SSH?

- **A.** Wireshark
- **B.** SMTP
- **C.** PuTTY
- **D.** WinSCP

**Answer:** **D** (WinSCP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0261`*

### 262. What is the main function of DNS?

- **A.** Translating domain names into IP addresses
- **B.** Establishing connections
- **C.** Routing traffic
- **D.** Transferring files

**Answer:** **A** (Translating domain names into IP addresses)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0262`*

### 263. What is a primary function of traffic analyzers like PRTG?

- **A.** Encrypting data
- **B.** Transferring files
- **C.** Monitoring network traffic
- **D.** Resolving domain names

**Answer:** **C** (Monitoring network traffic)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0263`*

### 264. Which protocol is typically used to send large files over a network?

- **A.** HTTP
- **B.** FTP
- **C.** SMTP
- **D.** DNS

**Answer:** **B** (FTP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0264`*

### 265. Which protocol is used to resolve an IP address from a domain name?

- **A.** SMTP
- **B.** HTTP
- **C.** DNS
- **D.** FTP

**Answer:** **C** (DNS)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0265`*

### 266. Which command is commonly used to transfer files securely between computers?

- **A.** SMTP
- **B.** DNS
- **C.** HTTP
- **D.** SCP

**Answer:** **D** (SCP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0266`*

### 267. What does PRTG stand for in network monitoring?

- **A.** Paessler Router Traffic Grapher
- **B.** Private Router Traffic Graph
- **C.** Public Router Traffic Graph
- **D.** Protocol Router Traffic Generator

**Answer:** **A** (Paessler Router Traffic Grapher)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0267`*

### 268. What is the function of HTTPS?

- **A.** Transferring files
- **B.** Resolving domain names
- **C.** Secure communication over the web
- **D.** Sending emails

**Answer:** **C** (Secure communication over the web)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0268`*

### 269. What is the difference between HTTP and HTTPS?

- **A.** HTTPS is faster
- **B.** HTTP is used for file transfer
- **C.** HTTP is more secure
- **D.** HTTPS uses encryption for security

**Answer:** **D** (HTTPS uses encryption for security)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0269`*

### 270. Which protocol is used for secure communication over the internet?

- **A.** HTTPS
- **B.** SMTP
- **C.** FTP
- **D.** DNS

**Answer:** **A** (HTTPS)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0270`*

### 271. Which tool is commonly used for network packet analysis?

- **A.** PuTTY
- **B.** Wireshark
- **C.** FTP
- **D.** DNS

**Answer:** **B** (Wireshark)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0271`*

### 272. Which email protocol is used to download emails from a remote server to a local client?

- **A.** SMTP
- **B.** POP3
- **C.** DNS
- **D.** HTTP

**Answer:** **B** (POP3)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0272`*

### 273. What is the main purpose of the File Transfer Protocol (FTP)?

- **A.** To monitor network traffic
- **B.** To transfer files between devices
- **C.** To encrypt data
- **D.** To resolve domain names

**Answer:** **B** (To transfer files between devices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0273`*

### 274. Which protocol is used to retrieve emails from a mail server?

- **A.** IMAP
- **B.** SMTP
- **C.** DNS
- **D.** FTP

**Answer:** **A** (IMAP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0274`*

### 275. Which tool provides secure file transfers between computers over SSH?

- **A.** WinSCP
- **B.** HTTP
- **C.** FTP
- **D.** SMTP

**Answer:** **A** (WinSCP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0275`*

### 276. What is the primary purpose of SNMP in network management?

- **A.** Resolving domain names
- **B.** Establishing secure connections
- **C.** Monitoring and managing network devices
- **D.** Transferring files

**Answer:** **C** (Monitoring and managing network devices)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0276`*

### 277. What does the acronym PuTTY stand for?

- **A.** Private User Terminal
- **B.** It is not an acronym
- **C.** Public Utility Terminal
- **D.** Personal User Telnet Tool

**Answer:** **B** (It is not an acronym)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0277`*

### 278. Which protocol is responsible for initiating requests for web resources?

- **A.** FTP
- **B.** HTTP
- **C.** DNS
- **D.** SMTP

**Answer:** **B** (HTTP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0278`*

### 279. Which email protocol allows for access and management of emails directly from the server?

- **A.** FTP
- **B.** POP3
- **C.** SMTP
- **D.** IMAP

**Answer:** **D** (IMAP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0279`*

### 280. What is the function of SMTP in email communication?

- **A.** To transfer files
- **B.** To download emails
- **C.** To send outgoing emails
- **D.** To encrypt emails

**Answer:** **C** (To send outgoing emails)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0280`*

### 281. Which application layer protocol is used to upload and download files between a client and a server?

- **A.** SMTP
- **B.** DNS
- **C.** FTP
- **D.** HTTP

**Answer:** **C** (FTP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0281`*

### 282. Which protocol is responsible for securely transmitting web pages to a user's browser?

- **A.** HTTP
- **B.** HTTPS
- **C.** SMTP
- **D.** DNS

**Answer:** **B** (HTTPS)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0282`*

### 283. Which protocol allows for the secure transfer of files over a remote connection?

- **A.** FTP
- **B.** SFTP
- **C.** HTTP
- **D.** DNS

**Answer:** **B** (SFTP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0283`*

### 284. Which protocol is used for the real-time monitoring of network traffic?

- **A.** SMTP
- **B.** SNMP
- **C.** FTP
- **D.** HTTP

**Answer:** **B** (SNMP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0284`*

### 285. What is the primary function of an application server?

- **A.** To resolve domain names
- **B.** To manage email
- **C.** To host web applications
- **D.** To transfer files

**Answer:** **C** (To host web applications)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0285`*

### 286. Which protocol is used to ensure secure communication in peer-to-peer applications?

- **A.** SMTP
- **B.** FTP
- **C.** SSL/TLS
- **D.** HTTP

**Answer:** **C** (SSL/TLS)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0286`*

### 287. Which network analyzer is typically used to capture and inspect network traffic?

- **A.** Wireshark
- **B.** FTP
- **C.** HTTP
- **D.** SMTP

**Answer:** **A** (Wireshark)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0287`*

### 288. What is the role of the MRTG tool in networking?

- **A.** To transfer files
- **B.** To graphically display network traffic data
- **C.** To encrypt data
- **D.** To resolve domain names

**Answer:** **B** (To graphically display network traffic data)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0288`*

### 289. Which email protocol is used to send emails from a client to a server?

- **A.** IMAP
- **B.** SMTP
- **C.** FTP
- **D.** POP3

**Answer:** **B** (SMTP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0289`*

### 290. What does the acronym SSL stand for in network security?

- **A.** Secure Socket Layer
- **B.** Simple Socket Layer
- **C.** Standard Socket Layer
- **D.** Secure System Layer

**Answer:** **A** (Secure Socket Layer)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0290`*

### 291. What is the primary purpose of a firewall?

- **A.** To encrypt data
- **B.** To prevent unauthorized access
- **C.** To manage email communications
- **D.** To monitor network traffic

**Answer:** **B** (To prevent unauthorized access)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0291`*

### 292. Which algorithm is commonly used for asymmetric encryption?

- **A.** AES
- **B.** 3DES
- **C.** DES
- **D.** RSA

**Answer:** **D** (RSA)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0292`*

### 293. What does PGP stand for in email security?

- **A.** Public Good Privacy
- **B.** Private Good Privacy
- **C.** Pretty General Privacy
- **D.** Pretty Good Privacy

**Answer:** **D** (Pretty Good Privacy)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0293`*

### 294. What is the main purpose of digital signatures?

- **A.** To compress files
- **B.** To transfer files securely
- **C.** To authenticate the sender's identity
- **D.** To encrypt data

**Answer:** **C** (To authenticate the sender's identity)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0294`*

### 295. What type of attack involves intercepting communication between two parties?

- **A.** Phishing
- **B.** Denial of Service attack
- **C.** Brute Force attack
- **D.** Man-in-the-Middle attack

**Answer:** **D** (Man-in-the-Middle attack)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0295`*

### 296. Which security protocol is used for securing Internet Protocol (IP) communications?

- **A.** FTP
- **B.** SSL
- **C.** HTTPS
- **D.** IPsec

**Answer:** **D** (IPsec)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0296`*

### 297. What does WEP stand for in wireless security?

- **A.** Wireless Encryption Protocol
- **B.** Wireless Equivalent Privacy
- **C.** Wired Equivalent Privacy
- **D.** Wired Encryption Protocol

**Answer:** **C** (Wired Equivalent Privacy)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0297`*

### 298. Which principle of cryptography ensures that data cannot be altered without detection?

- **A.** Authentication
- **B.** Integrity
- **C.** Availability
- **D.** Confidentiality

**Answer:** **B** (Integrity)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0298`*

### 299. What is a VPN used for?

- **A.** To transfer files
- **B.** To encrypt email
- **C.** To filter network traffic
- **D.** To create a secure connection over the internet

**Answer:** **D** (To create a secure connection over the internet)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0299`*

### 300. What is the main function of RSA in cryptography?

- **A.** Symmetric encryption
- **B.** Digital signatures
- **C.** Data integrity
- **D.** Asymmetric encryption

**Answer:** **D** (Asymmetric encryption)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0300`*

### 301. Which of the following is a type of security attack that overwhelms a system?

- **A.** Denial of Service (DoS)
- **B.** Phishing
- **C.** Spoofing
- **D.** Man-in-the-Middle

**Answer:** **A** (Denial of Service (DoS))

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0301`*

### 302. What is the primary goal of cryptography?

- **A.** To ensure data security
- **B.** To transfer data
- **C.** To compress data
- **D.** To manage passwords

**Answer:** **A** (To ensure data security)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0302`*

### 303. Which security mechanism helps to secure email communication?

- **A.** PGP
- **B.** VPN
- **C.** IPsec
- **D.** SSL

**Answer:** **A** (PGP)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0303`*

### 304. What does the principle of confidentiality ensure?

- **A.** Data is not disclosed to unauthorized parties
- **B.** Data is encrypted
- **C.** Data is not altered
- **D.** Data is accessible when needed

**Answer:** **A** (Data is not disclosed to unauthorized parties)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0304`*

### 305. Which type of attack tricks users into revealing sensitive information?

- **A.** Man-in-the-Middle
- **B.** Phishing
- **C.** Denial of Service
- **D.** Spoofing

**Answer:** **B** (Phishing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0305`*

### 306. What is the function of an intrusion detection system (IDS)?

- **A.** To monitor and analyze network traffic for suspicious activity
- **B.** To encrypt data
- **C.** To manage user access
- **D.** To filter emails

**Answer:** **A** (To monitor and analyze network traffic for suspicious activity)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0306`*

### 307. Which encryption method uses the same key for both encryption and decryption?

- **A.** Hashing
- **B.** Asymmetric encryption
- **C.** Symmetric encryption
- **D.** Digital signatures

**Answer:** **C** (Symmetric encryption)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0307`*

### 308. What type of network security device controls incoming and outgoing network traffic?

- **A.** Router
- **B.** Hub
- **C.** Firewall
- **D.** Switch

**Answer:** **C** (Firewall)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0308`*

### 309. What does the term 'attack vector' refer to?

- **A.** The type of security protocol
- **B.** The location of a server
- **C.** The strength of an encryption algorithm
- **D.** The method used to compromise a system

**Answer:** **D** (The method used to compromise a system)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0309`*

### 310. What is the purpose of hashing in security?

- **A.** To compress files
- **B.** To ensure data integrity
- **C.** To encrypt data
- **D.** To transfer files securely

**Answer:** **B** (To ensure data integrity)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0310`*

### 311. What is the main function of a security policy?

- **A.** To monitor network traffic
- **B.** To authenticate users
- **C.** To encrypt sensitive data
- **D.** To define how security measures will be implemented

**Answer:** **D** (To define how security measures will be implemented)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0311`*

### 312. Which technology is used to create a secure tunnel for data transmission over the internet?

- **A.** Proxy
- **B.** VPN
- **C.** Firewall
- **D.** Router

**Answer:** **B** (VPN)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0312`*

### 313. What does the principle of non-repudiation ensure?

- **A.** Data is not altered
- **B.** A party cannot deny the authenticity of their signature
- **C.** Data is accessible when needed
- **D.** Data remains confidential

**Answer:** **B** (A party cannot deny the authenticity of their signature)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0313`*

### 314. Which type of attack involves sending fraudulent data packets to confuse a network?

- **A.** Denial of Service
- **B.** Man-in-the-Middle
- **C.** Phishing
- **D.** Spoofing

**Answer:** **D** (Spoofing)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0314`*

### 315. What is the role of a digital certificate in network security?

- **A.** To compress files
- **B.** To verify the identity of entities
- **C.** To encrypt data
- **D.** To transfer files

**Answer:** **B** (To verify the identity of entities)

*Source: `gautamsudip/NEC_Exam_Preparation_App` | ID: `NEC-CH05-0315`*
