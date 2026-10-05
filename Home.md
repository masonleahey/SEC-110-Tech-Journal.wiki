# Welcome to the SEC-110-Tech-Journal wiki!
Here I will keep track of my Labs and Notes from SEC-110, Network Fundamentals. Some of the materials here will likely be copied from my notes, online sources, textbooks, or other Champlain resources.

### Week 1
Terms to Remember:

HTML -> Hypertext Markup Language

URL -> Universal Resource Locator

HTTP -> Hypertext Transfer Protocol

> I had no idea what any of these actually stood for despite using and hearing them probably thousands of times, personally thought it was cool.

Supply Chain Infiltration
* It had never occurred to me that government agencies and other powerful groups could infiltrate computers across the globe purely from compromising trusted suppliers. It makes complete sense, but still made me think for a moment about my own privacy and the things we assume are secure.

Hacktivism
* I have seen examples of hacktivism in the news and other media but am not familiar with the term. Honestly it's fun to say and I can't say I don't align morally with this type of protest, it seems like a good way to get your message across if done in a contained way.

Asymmetry
* Unfamiliar with this term being used within the realm of cyber security, but it’s an interesting idea I hadn’t really thought about.
It takes considerably more effort to ensure security across the entirety of your code then it does to ensure the lack of security across a very small part.


### Week 2
Terms to Remember: 

CIA Triad -> Confidentiality, Integrity, Availability

APT -> Advanced Persistent Threat

Confidentiality -> information isn't disclosed to unauthorized people

Integrity -> information stays accurate and unmodified

Availability -> information is accessible to authorized people

Defense in Depth -> multiple layers of security so if one fails, another still stops the attack

Threat -> anything that can exploit a vulnerability to obtain, damage, or destroy an asset

Vulnerability -> a weakness that can be exploited or triggered by a threat

APT -> Advanced Persistent Threat (nation-state backed, in it for the long haul)

Insider Threat -> someone with authorized access who misuses it

Adversary Motivations -> Every attack falls into the categories of theft, disclosure, disruption, destruction, or subversion.
Not all threats are malicious

Not Every Threat is Malicious -> Didn't expect plain human error like clicking a phishing link to count as a threat, but the damage ends up the same either way.

Insider Threats -> One of the hardest vulnerabilities to handle, the damage can be crippling and there's no amount of security which can effectively counter an insider threat.

### Week 3:

a lot of new words this week, but they are all pretty intuitive to me which is a good feeling.

Terms to Remember:

OSINT - Open Source Intelligence

PII -> Personally Identifiable Information

PHI -> Protected Health Information

HIPPA -> Health Insurance Portability and Accountability Act

CFAA -> Computer Fraud and Abuse Act

McCumber Cube -> a 3d model for securing data, breaks it into Security Goals, Information States, and Countermeasures.

Data Abstraction -> Simplifying data by stripping it down to its essential characteristics

Personal Level Data -> SSN, usernames and passwords, addresses, biometrics, credit information.

Data In Rest ->  Data sitting in storage (device, server, backup)

Data In Transit -> Data Moving its way across a network

Data in Processing -> data actively in use by an application

Hashing -> one way function which turns input into a string of fixed length

### Week 4:

There was a lot of overlap this week with my other courses so thankfully I was already familiar with a lot of the new content.

Terms to remember:

Net ID -> the beginning part of an IP address that says which network a device is on.

Host ID -> whatever is left over after the Net ID, identifies the device on that network.

Subnet Mask -> defines how many bits of the address are the Net ID, like /24 (8 bits remaining for Host ID).

MAC Address -> unique address on every network adapter, used to get data to the right device on the local network.

NIC -> Network Interface Controller, the hardware that sends the packet out onto the network and there's only one per device on the network.

Default Gateway -> the local router that a packet gets sent to first.

OSI Model -> a 7 layer framework for how data travels from one device to another over a network. The layers are Physical, Data Link, Network, Transport, Session, Presentation, and Application.

TCP and UDP -> the protocols at the Transport layer that keep data in order.


### Week 5:

Lots of new terms this week we're getting into the basics of Cryptography 

Terms to remember:

Cryptography -> the art of writing and solving codes

Cryptology -> the study of cryptography, covering making and breaking codes.

Cipher -> the method/code used to disguise text

Plaintext -> the original, readable text

Ciphertext -> the encrypted text

Authentication -> verifying a user is who they claim to be

Symmetric Encryption -> one shared secret key encrypts and decrypts, fast but vulnerable

Asymmetric Encryption -> uses a public/private key pair, slower but safer.

Public Key -> available to anyone, used to encrypt messages to the owner

Private Key -> only the owner has it, used to decrypt what the public key encrypted

Caesar Cipher -> shifts each letter a set number of places in the alphabet

AES -> Advanced Encryption Standard, symmetric algorithm used for data at rest

Certificate Authority -> trusted source that issues and signs digital certificates

Digital Signature -> a "virtual fingerprint" built from certificates and hashes that provides non-repudiation


### Week 6

Terms to Remember:

Integrity -> making sure data wasn't changed in transit or at rest, checked with hash functions

Non Repudiation -> the sender can't deny they sent it, provided by digital signatures and certificates

Cryptographic Hash Function -> a hash function that's practically impossible to reverse or find collisions in

Collision -> two different inputs that produce the same hash value

Pseudorandomness -> output that looks random and has no detectable pattern, even though it isn't truly random

File Signature -> a file's hash used like a fingerprint to verify downloads or detect viruses and intrusions

MD5 -> Message Digest 5, a 128 bit hash algorithm that's broken and not safe for cryptographic use

Salting -> adding random characters to a password before it's hashed so identical passwords get different hashes

Rainbow Table -> a table of precomputed hashes used to crack password hashes, which salting defends against

Steganography -> hiding information inside another message or file (images, audio, video, whitespace, etc.) to avoid detection


### Week 7

Terms To Remember:

Access Control:

DAC: Discretionary Access Control, owner decides who can access resources

MAC: Mandatory Access Control, access based on security labels/classifications

RBAC: Role-Based Access Control, access based on job role

ABAC: Attribute-Based Access Control, access based on attributes (location, role, time)

Principle of Least Privilege: Only giving users access to what they NEED.

IoT: Using internet connected devices to monitor or access physical environments

**Security Types** 

Perimeter: Physical barriers that protect outer access, fences, locked doors, security guards

Environmental: Protects systems from natural or physical damage, fire alarms, cooling systems, backup power

System Boundary: Protecting internal systems from malicious damage, like a firewall to filter transmitted packets 

**Key Monitoring Tool Types**

SIEM: Security Information and Event Management

SOAR: Security Orchestration, Automation, and Response

XDR: Extended Detection and Response




