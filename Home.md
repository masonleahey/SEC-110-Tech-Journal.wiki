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


**SEC 110 QUIZ 2 - QUICK REFERENCE**

**CIA TRIAD**

Confidentiality - info not disclosed to unauthorized people (encryption)

Integrity - info accurate and not altered (hashing)

Availability - info accessible to authorized people when needed (backups, redundancy)

Authentication - proving you are who you claim

Non-repudiation - proof someone did something so they can't deny it (digital signatures)

MFA - 2 of 3 factors: something you know / have / are

Password + security question = NOT MFA (both "know")

Defense in depth - multiple layers of security so if one fails another stops the attack

**ENCRYPTION**

Plaintext - original readable text

Ciphertext - encrypted/disguised text

Symmetric - one shared secret key, fast, used for data at rest (AES)

Asymmetric - public/private key pair, slow, no key exchange needed

Encrypt with public key -> only private key can decrypt

Encrypt with private key -> public key decrypts (used for signatures)

Data in transit - asymmetric starts connection, then symmetric key (TLS/SSL, SSH)

Atbash - reverse alphabet (A=Z, Hello = Svool)

Caesar - shift letters (ROT3: C -> F)

**HASHING**

Hash - fixed-size output from any size input, one-way, checks integrity

Message digest - another name for the hash output

Preimage resistant - can't reverse a hash to get the input

Collision resistant - two inputs can't produce the same hash

Hashing vs encryption - hashing is one-way with no key, encryption is reversible with a key

Salt - random string added to password before hashing, stops rainbow tables

Rainbow table - precomputed hashes used to crack passwords

Uses - password storage, file integrity checks, digital signatures, virus detection

**ALGORITHMS**

MD5 - 128-bit, 32 hex chars, broken/insecure

SHA-1 - 160-bit, 40 hex chars, deprecated (NSA/NIST 1993)

SHA-256 - 256-bit, 64 hex chars, current standard (SHA-2 family, 2001)

**DIGITAL SIGNATURES & CERTIFICATES**

Digital signature - hash of message encrypted with sender's PRIVATE key, verified with sender's PUBLIC key

Signature provides - integrity + authenticity + non-repudiation

Digital certificate - file that verifies identity of a user/device/website, contains public key

Certificate Authority (CA) - trusted third party that issues and signs certificates

X.509 - standard format for digital certificates

Cert contents - subject, issuer (CA), validity period, public key, serial number, fingerprints, chain of trust

Chain of trust - Root CA -> Intermediate CA -> site certificate

TLS - Transport Layer Security, encrypts web traffic, replaced SSL

HTTP - plaintext, no cert, port 80

HTTPS - encrypted with TLS, uses cert, port 443

**ACCESS CONTROL**

AAA - Authentication (who are you), Authorization (what can you do), Accounting (logging)

DAC - Discretionary, OWNER decides access (sharing a Google Doc)

MAC - Mandatory, based on security labels/clearance (Top Secret files)

RBAC - Role-Based, based on job role (teacher sees gradebook, student can't)

ABAC - Attribute-Based, based on attributes like location/time/device (company wifi during work hours)

Least privilege - only give the access needed for the job

**LINUX PERMISSIONS**

ls -l shows permissions like -rwxr-xr--

First char: - = file, d = directory

Three sets: owner | group | others

r = read = 4, w = write = 2, x = execute = 1

7 = rwx, 6 = rw-, 5 = r-x, 4 = r--, 0 = ---

chmod 755 = rwxr-xr-x

chmod 644 = rw-r--r--

chmod 777 = everyone full access (insecure)

chmod +x file - makes a script executable (required to run it)

chown user:group file - changes owner

sudo - run a command with admin privileges

sudo su - - become root

whoami - shows current user

useradd / adduser / passwd / userdel - manage users

/etc/shadow - where password hashes are stored

**PASSWORD CRACKING**

John the Ripper - open source password hash cracker in Kali, CPU-based, auto-detects hash type

John modes - single, wordlist (dictionary), incremental (brute force)

John example - john --wordlist=rockyou.txt hashes.txt

Hashcat - GPU-accelerated cracker, very fast, must specify hash type

Hashcat -m = hash type (0 = MD5, 100 = SHA-1, 1400 = SHA-256)

Hashcat -a = attack mode (0 = dictionary, 3 = brute force)

Dictionary attack - tries words from a wordlist

Brute force - tries every combination

Defenses - long complex passwords, salting, MFA, account lockout

**STEGANOGRAPHY**

Steganography - hiding a message inside another file so nobody knows it exists

Steg vs encryption - steg hides THAT a message exists, encryption hides WHAT it says

LSB - least significant bit, common way to hide data in image pixels

OpenStego - free open source steg tool, hides data in images, can password protect it, also does watermarking

**NMAP**

Nmap - scans for hosts, open ports, services, versions, and OS

Default scan - top 1000 TCP ports

-sS - TCP SYN stealth scan (half-open, needs sudo)

-sT - TCP connect scan (full handshake)

-sV - service/version detection

-O - OS detection (needs sudo)

-v - verbose

-p - specify ports (-p 22,80 or -p 1-5000 or -p- for all)

Port states - open, closed, filtered

nc -lp 4000 - netcat opens a listening port

**WIRESHARK**

Wireshark - captures/sniffs network traffic and shows packet headers

Saves captures as .pcap files

Can filter by protocol, host, port (http, dns, icmp, tcp.port == 80)

Follow TCP Stream - read a full conversation

HTTP/FTP/Telnet - plaintext, passwords visible in Wireshark

HTTPS/SSH - encrypted, unreadable

Packet sniffing - a passive attack

**NETWORK SEGMENTATION**

Segmentation - splitting a network into isolated zones to limit attacker movement and contain breaches

DMZ - separates public-facing servers from the private network

VLAN - virtual network isolation on the same switch

Subnetting - limits broadcast domains and access

Firewall types - packet filtering, stateful inspection, application layer

IDS - signature-based (known patterns) vs anomaly-based (unusual behavior)

Passive attacks - sniffing, traffic analysis

Active attacks - DoS/DDoS, IP spoofing, session hijacking, man-in-the-middle

**PORTS**

21 - FTP (insecure file transfer)

22 - SSH (secure remote login)

23 - Telnet (insecure remote login)

25 - SMTP (email)

53 - DNS

80 - HTTP

443 - HTTPS

445 - SMB (Windows file sharing, WannaCry target)

3306 - MySQL (database)

3389 - RDP (remote desktop)

Secure swaps - HTTP->HTTPS, Telnet->SSH, FTP->SFTP

**PHISHING INDICATORS**

Phishing - fake emails/sites to steal info (social engineering)

Spear phishing - targeted at a specific person

Whaling - targets executives

Smishing - SMS, Vishing - voice calls

Red flags - urgency/threats, mismatched or look-alike sender domain, link doesn't match when hovered, generic greeting, unexpected attachments, asks for passwords/payment/gift cards, spelling errors, too good to be true

Response - don't click, verify another way, report it

**CONFIRMATION BIAS & OTHER BIASES**

Confirmation bias - looking for/interpreting info that supports what you already believe, ignoring the rest (tunnel vision)

Security example - analyst ignores evidence that contradicts their first theory

Fix - look for evidence that disproves you, get a second opinion

Motivational - your goals shape your conclusions

Affinity - drawn to people with shared connections

Halo/Horns - one good or bad trait shapes your whole opinion

Similarity - surround yourself with people like you

Contrast - judging by comparison/stereotype not actual skill

Attribution - blaming external factors (traffic made me late)

Appearance - judging by looks/dress

Conformity - going along with the group

Cognitive - irrational thinking (flying feels more dangerous than driving)

Media - outlet shows only one side

Nonverbal - favoritism/exclusion through body language



# SEC-110 Quiz 2 Review


## 1. CIA Triad

Q: Which CIA principle ensures data is accessible to authorized users when needed?

A: Availability

## 2. Hashing vs. Encryption

Q: Explain the difference between hashing and encryption, with one real-world use for each.

My answer: Encryption is a 2-way process for securing data, making it unreadable unless you provide an encryption key that converts it back to plaintext. Hashing is an irreversible 1-way process for verifying the integrity of data.

Encryption use: HTTPS websites, where data is encrypted in transit between client and server.

Hashing use: Storing passwords, so the server can check a password without storing it in plaintext.

Key point: Hashing is one-way and makes a fixed-length digest, used for integrity (file downloads, password hashes). Encryption is reversible with a key, used for confidentiality (TLS, encrypted email).

## 3. SHA-512 in Kali

Q: Kali command to hash a file with SHA-512?

A: sha512sum testfile.txt

## 4. Interpreting an Nmap Scan

Scan: 22/tcp open ssh, 80/tcp open http, 139/tcp closed netbios-ssn, 445/tcp open microsoft-ds, 3306/tcp filtered mysql

My answer: Port 445 (SMB) being fully open is a big risk and should be filtered at the firewall. Port 80 is also risky since HTTP is unencrypted. It should be closed or replaced by HTTPS.

Key point: Open ports are 22 (SSH), 80 (HTTP), and 445 (SMB), so review those for config and patching. "Filtered" means a firewall is blocking probes, so Nmap can't tell if the port is open or closed. Scan from inside the network or use a SYN scan (nmap -sS) to confirm.

## 5. Access Control Models

Discretionary Access Control (DAC): The admin decides who can access what on an individual level. Advantage: more granular control for specific or niche cases.

Role-Based Access Control (RBAC): Access is determined by your job role. Advantage: everyone can share one file server, but only the HR role can open the folder with performance reviews.

## 6. X.509 Digital Certificates

My answer: An X.509 certificate verifies a website's authenticity and is issued by a Certificate Authority. You can check who issued it, when, and when it expires.

Key point: It binds a public key to an identity (a domain or person) and holds metadata (issuer, validity) used to authenticate keys.

## 7. Certificate Authorities in TLS

My answer: A CA issues digital certificates to websites and vets the applicants. This adds a layer of security against lookalike phishing domains.

Key point: The CA issues and signs certificates, vouching that an identity matches a public key. Clients trust the CA to validate TLS endpoints.

## 8. Tool Matching

john: offline password cracking using wordlists/hashes

hashcat: GPU-accelerated password cracking (large-scale, faster)

Social-Engineer Toolkit (SET): creating phishing campaigns

Nmap: network scanning

openstego: hiding/extracting data in images (steganography)

dirb: brute-forcing web directories

## 9. Phishing Red Flags

Scenario: An email "from IT" asks you to run an attached .exe to fix VPN issues.

1. The sender address looks like IT's but doesn't match on close inspection.

2. IT usually wouldn't reach out first unless you submitted a ticket.

3. It asks you to download and run an executable from an email.

4. It uses a generic greeting ("Dear user").

Other red flags: urgent/pressure language, mismatched URLs, poor grammar or spelling, requests for credentials.

## 10. Verifying File Integrity

My answer: Use hashing. If a site publishes a hash alongside a download, hash the downloaded file yourself. If the two match, the file wasn't altered.

## 11. Kali Defaults

Q: Bash and Python both come installed on base Kali. True or false?

A: True

## 12. HTTPS vs. HTTP

My answer: HTTPS is encrypted and HTTP isn't. With HTTP, anyone sniffing the network (e.g., with Wireshark) can see traffic in plaintext, including passwords and billing info. HTTPS encrypts that traffic, so sensitive data can be sent without being easily intercepted.

## 13. Confirmation Bias in Investigations

My answer: Confirmation bias is when preconceived beliefs shape your decisions. An analyst convinced an attack came from outside might overlook evidence pointing to an insider threat.

Key point: Analysts may favor evidence that fits their first theory and ignore contradicting data. This leads to false conclusions and missed threats.

## 14. Least-Privilege Access by Job Role

My answer: Use Role-Based Access Control (RBAC). Permissions are tied to roles, so HR can access HR resources but not Accounting's, and vice versa.

Key point: RBAC assigns permissions by role (HR, Finance, IT), which simplifies management and enforces least privilege.

## 15. Dictionary Attack Tool

My answer: Use hashcat. Example: hashcat -a 0 hashfile wordlist

## 16. Insights From Network Traffic

Who is sending and receiving traffic

What is being sent (especially if unencrypted)

How much data is being sent

## 17. Linux File Permissions

Q: A file has -rw-r--r--. Who can edit it? What command changes permissions?

My answer: The owner can read/write, and everyone else is read-only. Use chmod to change permissions (example: chmod 664 file.txt).





