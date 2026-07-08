tech@programming-lab-25:~/Desktop$ sudo apt update
[sudo] password for mtech: 
Get:1 https://dl.google.com/linux/chrome/deb stable InRelease [1,825 B]        
Err:1 https://dl.google.com/linux/chrome/deb stable InRelease                  
  The following signatures couldn't be verified because the public key is not available: NO_PUBKEY FD533C07C264648F
Get:2 https://packages.microsoft.com/repos/code stable InRelease [3,590 B]     
Get:3 https://packages.microsoft.com/repos/code stable/main arm64 Packages [26.4 kB]
Get:4 https://packages.microsoft.com/repos/code stable/main armhf Packages [26.5 kB]
Get:5 https://packages.microsoft.com/repos/code stable/main amd64 Packages [26.4 kB]
Hit:6 http://in.archive.ubuntu.com/ubuntu jammy InRelease                      
Get:7 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]
Get:8 http://in.archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]     
Hit:9 http://lenovo.archive.canonical.com jammy InRelease                      
Get:10 http://security.ubuntu.com/ubuntu jammy-security/main i386 Packages [859 kB]
Get:11 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3,355 kB]
Get:12 http://in.archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]  
Get:13 http://security.ubuntu.com/ubuntu jammy-security/main Translation-en [473 kB]
Get:14 http://security.ubuntu.com/ubuntu jammy-security/main amd64 DEP-11 Metadata [74.0 kB]
Get:15 http://security.ubuntu.com/ubuntu jammy-security/main amd64 c-n-f Metadata [14.7 kB]
Get:16 http://security.ubuntu.com/ubuntu jammy-security/restricted amd64 Packages [5,988 kB]
Get:17 http://in.archive.ubuntu.com/ubuntu jammy-updates/main amd64 Packages [3,623 kB]
Get:18 http://security.ubuntu.com/ubuntu jammy-security/restricted Translation-en [1,146 kB]
Get:19 http://security.ubuntu.com/ubuntu jammy-security/universe amd64 Packages [1,041 kB]
Get:20 http://security.ubuntu.com/ubuntu jammy-security/universe i386 Packages [703 kB]
Get:21 http://security.ubuntu.com/ubuntu jammy-security/universe Translation-en [232 kB]
Get:22 http://security.ubuntu.com/ubuntu jammy-security/universe amd64 DEP-11 Metadata [127 kB]
Get:23 http://security.ubuntu.com/ubuntu jammy-security/universe amd64 c-n-f Metadata [23.2 kB]
Get:24 http://in.archive.ubuntu.com/ubuntu jammy-updates/main i386 Packages [1,039 kB]
Get:25 http://in.archive.ubuntu.com/ubuntu jammy-updates/main Translation-en [543 kB]
Get:26 http://in.archive.ubuntu.com/ubuntu jammy-updates/main amd64 DEP-11 Metadata [117 kB]
Get:27 http://in.archive.ubuntu.com/ubuntu jammy-updates/main amd64 c-n-f Metadata [20.1 kB]
Get:28 http://in.archive.ubuntu.com/ubuntu jammy-updates/restricted i386 Packages [53.9 kB]
Get:29 http://in.archive.ubuntu.com/ubuntu jammy-updates/restricted amd64 Packages [6,206 kB]
Get:30 http://in.archive.ubuntu.com/ubuntu jammy-updates/restricted Translation-en [1,184 kB]
Get:31 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 Packages [1,277 kB]
Get:32 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe i386 Packages [813 kB]
Get:33 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe Translation-en [320 kB]
Get:34 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 DEP-11 Metadata [360 kB]
Get:35 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 c-n-f Metadata [30.8 kB]
Get:36 http://in.archive.ubuntu.com/ubuntu jammy-updates/multiverse amd64 DEP-11 Metadata [940 B]
Get:37 http://in.archive.ubuntu.com/ubuntu jammy-backports/main amd64 DEP-11 Metadata [5,780 B]
Get:38 http://in.archive.ubuntu.com/ubuntu jammy-backports/universe amd64 DEP-11 Metadata [12.4 kB]
Fetched 30.1 MB in 14s (2,203 kB/s)                                            
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
153 packages can be upgraded. Run 'apt list --upgradable' to see them.
W: An error occurred during the signature verification. The repository is not updated and the previous index files will be used. GPG error: https://dl.google.com/linux/chrome/deb stable InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY FD533C07C264648F
W: Failed to fetch https://dl.google.com/linux/chrome/deb/dists/stable/InRelease  The following signatures couldn't be verified because the public key is not available: NO_PUBKEY FD533C07C264648F
W: Some index files failed to download. They have been ignored, or old ones used instead.
mtech@programming-lab-25:~/Desktop$ whois google.com
Command 'whois' not found, but can be installed with:
sudo apt install whois
mtech@programming-lab-25:~/Desktop$ sudo apt install whois
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libffi7 libpython2-stdlib libpython2.7-minimal libpython2.7-stdlib python2
  python2-minimal python2.7 python2.7-minimal
Use 'sudo apt autoremove' to remove them.
The following NEW packages will be installed:
  whois
0 upgraded, 1 newly installed, 0 to remove and 153 not upgraded.
Need to get 53.4 kB of archives.
After this operation, 279 kB of additional disk space will be used.
Get:1 http://in.archive.ubuntu.com/ubuntu jammy/main amd64 whois amd64 5.5.13 [53.4 kB]
Fetched 53.4 kB in 1s (42.7 kB/s)
Selecting previously unselected package whois.
(Reading database ... 257312 files and directories currently installed.)
Preparing to unpack .../whois_5.5.13_amd64.deb ...
Unpacking whois (5.5.13) ...
Setting up whois (5.5.13) ...
Processing triggers for man-db (2.10.2-1) ...
mtech@programming-lab-25:~/Desktop$ whois google.com
   Domain Name: GOOGLE.COM
   Registry Domain ID: 2138514_DOMAIN_COM-VRSN
   Registrar WHOIS Server: whois.markmonitor.com
   Registrar URL: http://www.markmonitor.com
   Updated Date: 2019-09-09T15:39:04Z
   Creation Date: 1997-09-15T04:00:00Z
   Registry Expiry Date: 2028-09-14T04:00:00Z
   Registrar: MarkMonitor Inc.
   Registrar IANA ID: 292
   Registrar Abuse Contact Email: abusecomplaints@markmonitor.com
   Registrar Abuse Contact Phone: +1.2086851750
   Domain Status: clientDeleteProhibited https://icann.org/epp#clientDeleteProhibited
   Domain Status: clientTransferProhibited https://icann.org/epp#clientTransferProhibited
   Domain Status: clientUpdateProhibited https://icann.org/epp#clientUpdateProhibited
   Domain Status: serverDeleteProhibited https://icann.org/epp#serverDeleteProhibited
   Domain Status: serverTransferProhibited https://icann.org/epp#serverTransferProhibited
   Domain Status: serverUpdateProhibited https://icann.org/epp#serverUpdateProhibited
   Name Server: NS1.GOOGLE.COM
   Name Server: NS2.GOOGLE.COM
   Name Server: NS3.GOOGLE.COM
   Name Server: NS4.GOOGLE.COM
   DNSSEC: unsigned
   URL of the ICANN Whois Inaccuracy Complaint Form: https://www.icann.org/wicf/
>>> Last update of whois database: 2026-07-08T08:52:06Z <<<

For more information on Whois status codes, please visit https://icann.org/epp

NOTICE: The expiration date displayed in this record is the date the
registrar's sponsorship of the domain name registration in the registry is
currently set to expire. This date does not necessarily reflect the expiration
date of the domain name registrant's agreement with the sponsoring
registrar.  Users may consult the sponsoring registrar's Whois database to
view the registrar's reported date of expiration for this registration.

TERMS OF USE: You are not authorized to access or query our Whois
database through the use of electronic processes that are high-volume and
automated except as reasonably necessary to register domain names or
modify existing registrations; the Data in VeriSign Global Registry
Services' ("VeriSign") Whois database is provided by VeriSign for
information purposes only, and to assist persons in obtaining information
about or related to a domain name registration record. VeriSign does not
guarantee its accuracy. By submitting a Whois query, you agree to abide
by the following terms of use: You agree that you may use this Data only
for lawful purposes and that under no circumstances will you use this Data
to: (1) allow, enable, or otherwise support the transmission of mass
unsolicited, commercial advertising or solicitations via e-mail, telephone,
or facsimile; or (2) enable high volume, automated, electronic processes
that apply to VeriSign (or its computer systems). The compilation,
repackaging, dissemination or other use of this Data is expressly
prohibited without the prior written consent of VeriSign. You agree not to
use electronic processes that are automated and high-volume to access or
query the Whois database except as reasonably necessary to register
domain names or modify existing registrations. VeriSign reserves the right
to restrict your access to the Whois database in its sole discretion to ensure
operational stability.  VeriSign may restrict or terminate your access to the
Whois database for failure to abide by these terms of use. VeriSign
reserves the right to modify these terms at any time.

The Registry database contains ONLY .COM, .NET, .EDU domains and
Registrars.
Domain Name: google.com
Registry Domain ID: 2138514_DOMAIN_COM-VRSN
Registrar WHOIS Server: whois.markmonitor.com
Registrar URL: http://www.markmonitor.com
Updated Date: 2024-08-02T02:17:33+0000
Creation Date: 1997-09-15T07:00:00+0000
Registrar Registration Expiration Date: 2028-09-13T07:00:00+0000
Registrar: MarkMonitor, Inc.
Registrar IANA ID: 292
Registrar Abuse Contact: https://corp.markmonitor.com/domain/ui/abuse-report
Registrar Abuse Contact Phone: +1.2086851750
Domain Status: clientUpdateProhibited (https://www.icann.org/epp#clientUpdateProhibited)
Domain Status: clientTransferProhibited (https://www.icann.org/epp#clientTransferProhibited)
Domain Status: clientDeleteProhibited (https://www.icann.org/epp#clientDeleteProhibited)
Domain Status: serverUpdateProhibited (https://www.icann.org/epp#serverUpdateProhibited)
Domain Status: serverTransferProhibited (https://www.icann.org/epp#serverTransferProhibited)
Domain Status: serverDeleteProhibited (https://www.icann.org/epp#serverDeleteProhibited)
Registrant Organization: Google LLC
Registrant Country: US
Registrant Email: Select Request Email Form at https://domains.markmonitor.com/whois/google.com
Tech Email: Select Request Email Form at https://domains.markmonitor.com/whois/google.com
Name Server: ns3.google.com
Name Server: ns2.google.com
Name Server: ns4.google.com
Name Server: ns1.google.com
DNSSEC: unsigned
URL of the ICANN WHOIS Data Problem Reporting System: http://wdprs.internic.net/
>>> Last update of WHOIS database: 2026-07-08T08:50:50+0000 <<<

For more information on WHOIS status codes, please visit:
  https://www.icann.org/resources/pages/epp-status-codes

If you wish to contact this domain’s Registrant or Technical
contact, and such email address is not visible above, you may do so via our web
form, pursuant to ICANN’s Temporary Specification. To verify that you are not a
robot, please enter your email address to receive a link to a page that
facilitates email communication with the relevant contact(s).

Web-based WHOIS:
  https://domains.markmonitor.com/whois/contact/google.com

If you have a legitimate interest in viewing the non-public WHOIS details, send
your request and the reasons for your request to whoisrequest@markmonitor.com
and specify the domain name in the subject line. We will review that request and
may ask for supporting documentation and explanation.

The data in MarkMonitor’s WHOIS database is provided for information purposes,
and to assist persons in obtaining information about or related to a domain
name’s registration record. While MarkMonitor believes the data to be accurate,
the data is provided "as is" with no guarantee or warranties regarding its
accuracy.

By submitting a WHOIS query, you agree that you will use this data only for
lawful purposes and that, under no circumstances will you use this data to:
  (1) allow, enable, or otherwise support the transmission by email, telephone,
or facsimile of mass, unsolicited, commercial advertising, or spam; or
  (2) enable high volume, automated, or electronic processes that send queries,
data, or email to MarkMonitor (or its systems) or the domain name contacts (or
its systems).

MarkMonitor reserves the right to modify these terms at any time.

By submitting this query, you agree to abide by this policy.

MarkMonitor Domain Management(TM)
Protecting companies and consumers in a digital world.

Visit MarkMonitor at https://www.markmonitor.com
Contact us at +1.8007459229
In Europe, at +44.02032062220
--
mtech@programming-lab-25:~/Desktop$ whois 208.117.224.0/19

#
# ARIN WHOIS data and services are subject to the Terms of Use
# available at: https://www.arin.net/resources/registry/whois/tou/
#
# If you see inaccuracies in the results, please report at
# https://www.arin.net/resources/registry/whois/inaccuracy_reporting/
#
# Copyright 1997-2026, American Registry for Internet Numbers, Ltd.
#



# start

NetRange:       208.117.224.0 - 208.117.255.255
CIDR:           208.117.224.0/19
NetName:        YOUTUBE
NetHandle:      NET-208-117-224-0-1
Parent:         NET208 (NET-208-0-0-0-0)
NetType:        Direct Allocation
OriginAS:       
Organization:   YouTube, LLC (YL)
RegDate:        2007-06-05
Updated:        2021-12-14
Ref:            https://rdap.arin.net/registry/ip/208.117.224.0


OrgName:        YouTube, LLC
OrgId:          YL
Address:        Attn: EngIntegration
Address:        1600 Amphitheatre Parkway
City:           Mountain View
StateProv:      CA
PostalCode:     94043
Country:        US
RegDate:        2010-12-13
Updated:        2019-11-01
Comment:        Please note that the recommended way to file abuse complaints are located in the following links. 
Comment:        
Comment:        To report abuse and illegal activity: https://www.google.com/contact/
Comment:        
Comment:        For legal requests: http://support.google.com/legal 
Comment:        
Comment:        Regards, 
Comment:        The Google Team
Ref:            https://rdap.arin.net/registry/entity/YL


OrgAbuseHandle: ABUSE5250-ARIN
OrgAbuseName:   Abuse
OrgAbusePhone:  +1-650-253-0000 
OrgAbuseEmail:  network-abuse@google.com
OrgAbuseRef:    https://rdap.arin.net/registry/entity/ABUSE5250-ARIN

OrgTechHandle: ZG39-ARIN
OrgTechName:   Google LLC
OrgTechPhone:  +1-650-253-0000 
OrgTechEmail:  arin-contact@google.com
OrgTechRef:    https://rdap.arin.net/registry/entity/ZG39-ARIN

# end



#
# ARIN WHOIS data and services are subject to the Terms of Use
# available at: https://www.arin.net/resources/registry/whois/tou/
#
# If you see inaccuracies in the results, please report at
# https://www.arin.net/resources/registry/whois/inaccuracy_reporting/
#
# Copyright 1997-2026, American Registry for Internet Numbers, Ltd.
#

mtech@programming-lab-25:~/Desktop$ sudo apt install nmap -y
[sudo] password for mtech: 
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
The following packages were automatically installed and are no longer required:
  libffi7 libpython2-stdlib libpython2.7-minimal libpython2.7-stdlib python2
  python2-minimal python2.7 python2.7-minimal
Use 'sudo apt autoremove' to remove them.
The following additional packages will be installed:
  libblas3 liblinear4 lua-lpeg nmap-common
Suggested packages:
  liblinear-tools liblinear-dev ncat ndiff zenmap
The following NEW packages will be installed:
  libblas3 liblinear4 lua-lpeg nmap nmap-common
0 upgraded, 5 newly installed, 0 to remove and 153 not upgraded.
Need to get 5,973 kB of archives.
After this operation, 26.3 MB of additional disk space will be used.
Get:1 http://in.archive.ubuntu.com/ubuntu jammy/main amd64 libblas3 amd64 3.10.0-2ubuntu1 [228 kB]
Get:2 http://in.archive.ubuntu.com/ubuntu jammy/universe amd64 liblinear4 amd64 2.3.0+dfsg-5 [41.4 kB]
Get:3 http://in.archive.ubuntu.com/ubuntu jammy/universe amd64 lua-lpeg amd64 1.0.2-1 [31.4 kB]
Get:4 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 nmap-common all 7.91+dfsg1+really7.80+dfsg1-2ubuntu0.1 [3,940 kB]
Get:5 http://in.archive.ubuntu.com/ubuntu jammy-updates/universe amd64 nmap amd64 7.91+dfsg1+really7.80+dfsg1-2ubuntu0.1 [1,731 kB]
Fetched 5,973 kB in 3s (1,930 kB/s)
Selecting previously unselected package libblas3:amd64.
(Reading database ... 257321 files and directories currently installed.)
Preparing to unpack .../libblas3_3.10.0-2ubuntu1_amd64.deb ...
Unpacking libblas3:amd64 (3.10.0-2ubuntu1) ...
Selecting previously unselected package liblinear4:amd64.
Preparing to unpack .../liblinear4_2.3.0+dfsg-5_amd64.deb ...
Unpacking liblinear4:amd64 (2.3.0+dfsg-5) ...
Selecting previously unselected package lua-lpeg:amd64.
Preparing to unpack .../lua-lpeg_1.0.2-1_amd64.deb ...
Unpacking lua-lpeg:amd64 (1.0.2-1) ...
Selecting previously unselected package nmap-common.
Preparing to unpack .../nmap-common_7.91+dfsg1+really7.80+dfsg1-2ubuntu0.1_all.d
eb ...
Unpacking nmap-common (7.91+dfsg1+really7.80+dfsg1-2ubuntu0.1) ...
Selecting previously unselected package nmap.
Preparing to unpack .../nmap_7.91+dfsg1+really7.80+dfsg1-2ubuntu0.1_amd64.deb ..
.
Unpacking nmap (7.91+dfsg1+really7.80+dfsg1-2ubuntu0.1) ...
Setting up lua-lpeg:amd64 (1.0.2-1) ...
Setting up libblas3:amd64 (3.10.0-2ubuntu1) ...
update-alternatives: using /usr/lib/x86_64-linux-gnu/blas/libblas.so.3 to provid
e /usr/lib/x86_64-linux-gnu/libblas.so.3 (libblas.so.3-x86_64-linux-gnu) in auto
 mode
Setting up nmap-common (7.91+dfsg1+really7.80+dfsg1-2ubuntu0.1) ...
Setting up liblinear4:amd64 (2.3.0+dfsg-5) ...
Setting up nmap (7.91+dfsg1+really7.80+dfsg1-2ubuntu0.1) ...
Processing triggers for man-db (2.10.2-1) ...
Processing triggers for libc-bin (2.35-0ubuntu3.13) ...
mtech@programming-lab-25:~/Desktop$ ifconfig -a
enp2s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 10.10.1.67  netmask 255.255.0.0  broadcast 10.10.255.255
        inet6 fe80::fc48:8773:1ab6:6b12  prefixlen 64  scopeid 0x20<link>
        ether f4:6b:8c:8d:2d:9a  txqueuelen 1000  (Ethernet)
        RX packets 113617  bytes 111720202 (111.7 MB)
        RX errors 0  dropped 81  overruns 0  frame 0
        TX packets 33556  bytes 3911445 (3.9 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 7368  bytes 613181 (613.1 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 7368  bytes 613181 (613.1 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

mtech@programming-lab-25:~/Desktop$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host 
       valid_lft forever preferred_lft forever
2: enp2s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether f4:6b:8c:8d:2d:9a brd ff:ff:ff:ff:ff:ff
    inet 10.10.1.67/16 brd 10.10.255.255 scope global dynamic noprefixroute enp2s0
       valid_lft 25302sec preferred_lft 25302sec
    inet6 fe80::fc48:8773:1ab6:6b12/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
mtech@programming-lab-25:~/Desktop$ sudo nman -a 10.10.1.69/16
sudo: nman: command not found
mtech@programming-lab-25:~/Desktop$ sudo nmap -a 10.10.1.69/16
nmap: option '-a' is ambiguous; possibilities: '-append-output' '-allports' '-adler32'
See the output of nmap -h for a summary of options.
mtech@programming-lab-25:~/Desktop$ sudo nmap -A 10.10.1.69/16
Starting Nmap 7.80 ( https://nmap.org ) at 2026-07-08 14:53 IST
Stats: 0:00:25 elapsed; 305 hosts completed (64 up), 64 undergoing SYN Stealth Scan
SYN Stealth Scan Timing: About 97.41% done; ETC: 14:53 (0:00:00 remaining)
Stats: 0:00:25 elapsed; 305 hosts completed (64 up), 64 undergoing SYN Stealth Scan
SYN Stealth Scan Timing: About 97.66% done; ETC: 14:53 (0:00:00 remaining)
Stats: 0:00:26 elapsed; 305 hosts completed (64 up), 64 undergoing SYN Stealth Scan
SYN Stealth Scan Timing: About 98.25% done; ETC: 14:53 (0:00:00 remaining)
Stats: 0:00:27 elapsed; 305 hosts completed (64 up), 64 undergoing SYN Stealth Scan
SYN Stealth Scan Timing: About 98.34% done; ETC: 14:53 (0:00:00 remaining)
Stats: 0:00:43 elapsed; 305 hosts completed (64 up), 64 undergoing Service Scan
Service scan Timing: About 82.50% done; ETC: 14:53 (0:00:01 remaining)
Stats: 0:01:04 elapsed; 305 hosts completed (64 up), 64 undergoing Service Scan
Service scan Timing: About 100.00% done; ETC: 14:54 (0:00:00 remaining)
Nmap scan report for _gateway (10.10.1.2)
Host is up (0.00027s latency).
Not shown: 999 closed ports
PORT     STATE SERVICE         VERSION
8080/tcp open  ssl/http-proxy?
|_ssl-date: TLS randomness does not represent time
MAC Address: 00:90:7F:A0:BA:47 (WatchGuard Technologies)
Aggressive OS guesses: Linux 3.2 - 3.8 (95%), WatchGuard Fireware 11.8 (95%), Linux 3.8 (94%), Linux 3.5 (94%), Linux 3.1 - 3.2 (93%), Linux 2.6.32 - 2.6.39 (93%), Linux 2.6.32 (91%), Linux 2.6.32 or 3.10 (91%), Linux 3.3 (91%), Linux 2.6.36 (91%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.27 ms _gateway (10.10.1.2)

Nmap scan report for 10.10.1.50
Host is up (0.00076s latency).
All 1000 scanned ports on 10.10.1.50 are closed
MAC Address: F4:6B:8C:8D:2C:9D (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.76 ms 10.10.1.50

Nmap scan report for 10.10.1.51
Host is up (0.00027s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:4D (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.27 ms 10.10.1.51

Nmap scan report for 10.10.1.52
Host is up (0.00027s latency).
All 1000 scanned ports on 10.10.1.52 are closed
MAC Address: F4:6B:8C:81:C4:18 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.27 ms 10.10.1.52

Nmap scan report for 10.10.1.53
Host is up (0.00022s latency).
All 1000 scanned ports on 10.10.1.53 are closed
MAC Address: F4:6B:8C:81:C1:B9 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.22 ms 10.10.1.53

Nmap scan report for 10.10.1.54
Host is up (0.00022s latency).
All 1000 scanned ports on 10.10.1.54 are closed
MAC Address: D0:AD:08:55:AE:1C (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.22 ms 10.10.1.54

Nmap scan report for 10.10.1.55
Host is up (0.00048s latency).
All 1000 scanned ports on 10.10.1.55 are closed
MAC Address: F4:6B:8C:8C:EE:35 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.48 ms 10.10.1.55

Nmap scan report for 10.10.1.56
Host is up (0.00038s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:ED:A8 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (94%), Linux 3.2 (94%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 3.3 (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.38 ms 10.10.1.56

Nmap scan report for 10.10.1.57
Host is up (0.00010s latency).
All 1000 scanned ports on 10.10.1.57 are closed
MAC Address: 30:56:0F:55:64:7B (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.10 ms 10.10.1.57

Nmap scan report for 10.10.1.58
Host is up (0.00026s latency).
All 1000 scanned ports on 10.10.1.58 are closed
MAC Address: F4:8E:38:8B:67:9B (Dell)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.26 ms 10.10.1.58

Nmap scan report for 10.10.1.59
Host is up (0.00035s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:37 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.35 ms 10.10.1.59

Nmap scan report for 10.10.1.60
Host is up (0.00031s latency).
All 1000 scanned ports on 10.10.1.60 are closed
MAC Address: F4:6B:8C:8C:ED:74 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.31 ms 10.10.1.60

Nmap scan report for 10.10.1.61
Host is up (0.00015s latency).
All 1000 scanned ports on 10.10.1.61 are closed
MAC Address: 30:56:0F:52:2E:22 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.15 ms 10.10.1.61

Nmap scan report for 10.10.1.62
Host is up (0.00033s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:C0 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.33 ms 10.10.1.62

Nmap scan report for 10.10.1.63
Host is up (0.00011s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8D:2D:50 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.11 ms 10.10.1.63

Nmap scan report for 10.10.1.64
Host is up (0.00037s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:5F (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.37 ms 10.10.1.64

Nmap scan report for 10.10.1.65
Host is up (0.00036s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:05 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%), Linux 2.6.32 - 3.13 (93%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.36 ms 10.10.1.65

Nmap scan report for 10.10.1.66
Host is up (0.00033s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:21 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.33 ms 10.10.1.66

Nmap scan report for 10.10.1.68
Host is up (0.00036s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8D:21:54 (Unknown)
Aggressive OS guesses: Linux 2.6.18 (97%), Linux 2.6.18 - 2.6.22 (96%), Linux 3.2.0 (96%), Tomato 1.27 - 1.28 (Linux 2.4.20) (96%), Tomato 1.28 (Linux 2.4.20) (95%), MikroTik RouterOS 6.15 (Linux 3.3.5) (94%), DD-WRT (Linux 2.4.36) (92%), Linux 2.6.31 - 2.6.32 (91%), ZoneAlarm Z100G WAP (91%), Tomato firmware (Linux 2.6.22) (91%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.36 ms 10.10.1.68

Nmap scan report for 10.10.1.69
Host is up (0.00036s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:4E (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.37 ms 10.10.1.69

Nmap scan report for 10.10.1.70
Host is up (0.00017s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:ED:71 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.17 ms 10.10.1.70

Nmap scan report for 10.10.1.71
Host is up (0.00038s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8D:29:F4 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.38 ms 10.10.1.71

Nmap scan report for 10.10.1.72
Host is up (0.00031s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8D:2D:51 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.31 ms 10.10.1.72

Nmap scan report for 10.10.1.73
Host is up (0.00018s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:ED:52 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%), Linux 2.6.32 - 3.13 (93%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.18 ms 10.10.1.73

Nmap scan report for 10.10.1.74
Host is up (0.00021s latency).
All 1000 scanned ports on 10.10.1.74 are closed
MAC Address: F4:6B:8C:8C:ED:3F (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.21 ms 10.10.1.74

Nmap scan report for 10.10.1.75
Host is up (0.00020s latency).
All 1000 scanned ports on 10.10.1.75 are closed
MAC Address: F4:6B:8C:8C:ED:40 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.20 ms 10.10.1.75

Nmap scan report for 10.10.1.76
Host is up (0.00030s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:E9:BD (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.30 ms 10.10.1.76

Nmap scan report for 10.10.1.77
Host is up (0.00037s latency).
Not shown: 998 closed ports
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
111/tcp open  rpcbind 2-4 (RPC #100000)
| rpcinfo: 
|   program version    port/proto  service
|   100000  2,3,4        111/tcp   rpcbind
|   100000  2,3,4        111/udp   rpcbind
|   100000  3,4          111/tcp6  rpcbind
|_  100000  3,4          111/udp6  rpcbind
MAC Address: F4:6B:8C:8C:EE:16 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.37 ms 10.10.1.77

Nmap scan report for 10.10.1.78
Host is up (0.00036s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 (Ubuntu Linux; protocol 2.0)
MAC Address: 88:AE:DD:28:44:F3 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%), Linux 2.6.32 - 3.13 (93%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.36 ms 10.10.1.78

Nmap scan report for 10.10.1.79
Host is up (0.00040s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:ED:47 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.40 ms 10.10.1.79

Nmap scan report for 10.10.1.80
Host is up (0.00014s latency).
All 1000 scanned ports on 10.10.1.80 are closed
MAC Address: 88:AE:DD:28:42:0F (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.14 ms 10.10.1.80

Nmap scan report for 10.10.1.81
Host is up (0.00028s latency).
All 1000 scanned ports on 10.10.1.81 are closed
MAC Address: D0:AD:08:55:AE:31 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.28 ms 10.10.1.81

Nmap scan report for 10.10.1.82
Host is up (0.00032s latency).
All 1000 scanned ports on 10.10.1.82 are closed
MAC Address: F4:6B:8C:65:27:8C (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.32 ms 10.10.1.82

Nmap scan report for 10.10.1.83
Host is up (0.00033s latency).
All 1000 scanned ports on 10.10.1.83 are closed
MAC Address: 88:AE:DD:28:3F:23 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.33 ms 10.10.1.83

Nmap scan report for 10.10.1.84
Host is up (0.00036s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:DD:AF (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.36 ms 10.10.1.84

Nmap scan report for 10.10.1.85
Host is up (0.00022s latency).
All 1000 scanned ports on 10.10.1.85 are closed
MAC Address: D0:AD:08:55:8D:35 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.22 ms 10.10.1.85

Nmap scan report for 10.10.1.86
Host is up (0.00013s latency).
All 1000 scanned ports on 10.10.1.86 are closed
MAC Address: 30:56:0F:52:2D:2B (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.14 ms 10.10.1.86

Nmap scan report for 10.10.1.87
Host is up (0.00024s latency).
All 1000 scanned ports on 10.10.1.87 are closed
MAC Address: D0:AD:08:55:8D:A6 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.24 ms 10.10.1.87

Nmap scan report for 10.10.1.88
Host is up (0.00034s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8D:10:93 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.34 ms 10.10.1.88

Nmap scan report for 10.10.1.89
Host is up (0.00027s latency).
All 1000 scanned ports on 10.10.1.89 are closed
MAC Address: F4:6B:8C:81:C3:B6 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.27 ms 10.10.1.89

Nmap scan report for 10.10.1.90
Host is up (0.00033s latency).
All 1000 scanned ports on 10.10.1.90 are closed
MAC Address: 6C:3C:8C:08:47:E9 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.33 ms 10.10.1.90

Nmap scan report for 10.10.1.91
Host is up (0.00052s latency).
Not shown: 998 closed ports
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 (Ubuntu Linux; protocol 2.0)
3306/tcp open  mysql   MySQL (unauthorized)
MAC Address: 88:AE:DD:28:40:02 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Synology DiskStation Manager 5.2-5644 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.51 ms 10.10.1.91

Nmap scan report for 10.10.1.92
Host is up (0.00047s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 (Ubuntu Linux; protocol 2.0)
MAC Address: 08:92:04:D5:B2:37 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.47 ms 10.10.1.92

Nmap scan report for 10.10.1.93
Host is up (0.00040s latency).
All 1000 scanned ports on 10.10.1.93 are closed
MAC Address: 6C:3C:8C:02:8D:10 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.41 ms 10.10.1.93

Nmap scan report for 10.10.1.94
Host is up (0.00053s latency).
Not shown: 999 closed ports
PORT    STATE SERVICE VERSION
111/tcp open  rpcbind 2-4 (RPC #100000)
| rpcinfo: 
|   program version    port/proto  service
|   100000  2,3,4        111/tcp   rpcbind
|   100000  2,3,4        111/udp   rpcbind
|   100000  3,4          111/tcp6  rpcbind
|_  100000  3,4          111/udp6  rpcbind
MAC Address: 20:88:10:74:08:98 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.53 ms 10.10.1.94

Nmap scan report for 10.10.1.95
Host is up (0.00054s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 (Ubuntu Linux; protocol 2.0)
MAC Address: 08:92:04:D5:B7:72 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%), Linux 2.6.32 - 3.13 (93%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.54 ms 10.10.1.95

Nmap scan report for 10.10.1.96
Host is up (0.00029s latency).
All 1000 scanned ports on 10.10.1.96 are filtered
MAC Address: 40:86:CB:30:9E:9B (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.29 ms 10.10.1.96

Nmap scan report for 10.10.1.97
Host is up (0.00032s latency).
Not shown: 997 closed ports
PORT     STATE SERVICE VERSION
80/tcp   open  http    nginx 1.14.0 (Ubuntu)
|_http-server-header: nginx/1.14.0 (Ubuntu)
|_http-title: Apache2 Ubuntu Default Page: It works
111/tcp  open  rpcbind 2-4 (RPC #100000)
| rpcinfo: 
|   program version    port/proto  service
|   100000  2,3,4        111/tcp   rpcbind
|   100000  2,3,4        111/udp   rpcbind
|   100000  3,4          111/tcp6  rpcbind
|   100000  3,4          111/udp6  rpcbind
|   100003  3           2049/udp   nfs
|   100003  3           2049/udp6  nfs
|   100003  3,4         2049/tcp   nfs
|   100003  3,4         2049/tcp6  nfs
|   100005  1,2,3      35341/tcp   mountd
|   100005  1,2,3      38825/tcp6  mountd
|   100005  1,2,3      59515/udp6  mountd
|   100005  1,2,3      59977/udp   mountd
|   100021  1,3,4      36961/udp   nlockmgr
|   100021  1,3,4      38231/tcp6  nlockmgr
|   100021  1,3,4      39595/tcp   nlockmgr
|   100021  1,3,4      43422/udp6  nlockmgr
|   100227  3           2049/tcp   nfs_acl
|   100227  3           2049/tcp6  nfs_acl
|   100227  3           2049/udp   nfs_acl
|_  100227  3           2049/udp6  nfs_acl
2049/tcp open  nfs_acl 3 (RPC #100227)
MAC Address: E0:D5:5E:DA:67:D0 (Giga-byte Technology)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.32 ms 10.10.1.97

Nmap scan report for 10.10.1.98
Host is up (0.00020s latency).
All 1000 scanned ports on 10.10.1.98 are closed
MAC Address: 0A:E0:AF:CA:08:88 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.20 ms 10.10.1.98

Nmap scan report for 10.10.1.99
Host is up (0.00021s latency).
All 1000 scanned ports on 10.10.1.99 are closed
MAC Address: 0A:E0:AF:AA:20:33 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.21 ms 10.10.1.99

Nmap scan report for 10.10.1.100
Host is up (0.00015s latency).
All 1000 scanned ports on 10.10.1.100 are closed
MAC Address: 00:E0:4C:64:9B:AD (Realtek Semiconductor)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.15 ms 10.10.1.100

Nmap scan report for 10.10.1.101
Host is up (0.00036s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:1C (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.36 ms 10.10.1.101

Nmap scan report for 10.10.1.102
Host is up (0.00030s latency).
All 1000 scanned ports on 10.10.1.102 are closed
MAC Address: F4:6B:8C:67:C0:85 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.30 ms 10.10.1.102

Nmap scan report for 10.10.1.103
Host is up (0.00034s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:28 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.34 ms 10.10.1.103

Nmap scan report for 10.10.1.104
Host is up (0.00038s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:C6 (Unknown)
Aggressive OS guesses: Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 2.6.32 (96%), Synology DiskStation Manager 5.2-5644 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 3.4 - 3.10 (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.38 ms 10.10.1.104

Nmap scan report for 10.10.1.105
Host is up (0.000099s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:1F (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.10 ms 10.10.1.105

Nmap scan report for 10.10.1.106
Host is up (0.00027s latency).
All 1000 scanned ports on 10.10.1.106 are closed
MAC Address: 88:AE:DD:28:40:4A (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.27 ms 10.10.1.106

Nmap scan report for 10.10.1.107
Host is up (0.00020s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
80/tcp open  http    nginx 1.14.0 (Ubuntu)
|_http-server-header: nginx/1.14.0 (Ubuntu)
|_http-title: Welcome to nginx!
MAC Address: B4:2E:99:79:3B:AE (Giga-byte Technology)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.20 ms 10.10.1.107

Nmap scan report for 10.10.1.108
Host is up (0.00034s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:00 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Synology DiskStation Manager 5.2-5644 (94%), Netgear RAIDiator 4.2.28 (94%), Linux 2.6.32 - 2.6.35 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.34 ms 10.10.1.108

Nmap scan report for 10.10.1.109
Host is up (0.00040s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:39 (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Synology DiskStation Manager 5.2-5644 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.40 ms 10.10.1.109

Nmap scan report for 10.10.1.110
Host is up (0.00039s latency).
All 1000 scanned ports on 10.10.1.110 are closed
MAC Address: 88:AE:DD:28:3A:E4 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.39 ms 10.10.1.110

Nmap scan report for 10.10.1.111
Host is up (0.00032s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.11 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8D:1E:EB (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%), Linux 2.6.32 - 3.13 (93%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.32 ms 10.10.1.111

Nmap scan report for 10.10.1.112
Host is up (0.00038s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:ED:8C (Unknown)
Aggressive OS guesses: Linux 2.6.32 (96%), Linux 3.2 - 4.9 (96%), Linux 2.6.32 - 3.10 (96%), Linux 3.4 - 3.10 (95%), Linux 3.1 (95%), Linux 3.2 (95%), AXIS 210A or 211 Network Camera (Linux 2.6.17) (94%), Linux 2.6.32 - 2.6.35 (94%), Linux 2.6.32 - 3.5 (94%), Linux 2.6.32 - 3.13 (93%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.38 ms 10.10.1.112

Nmap scan report for 10.10.1.113
Host is up (0.00026s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:2D (Unknown)
Device type: general purpose
Running: Linux 2.6.X
OS CPE: cpe:/o:linux:linux_kernel:2.6
OS details: Linux 2.6.18 - 2.6.22
Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.26 ms 10.10.1.113

Stats: 0:03:17 elapsed; 4083 hosts completed (77 up), 13 undergoing Service Scan
Service scan Timing: About 61.90% done; ETC: 14:56 (0:00:07 remaining)
Interactive keyboard commands:
?               Display this information
v/V             Increase/decrease verbosity
d/D             Increase/decrease debugging
p/P             Enable/disable packet tracing
anything else   Print status
More help: https://nmap.org/book/man-runtime-interaction.html
Stats: 0:04:32 elapsed; 4083 hosts completed (77 up), 13 undergoing Service Scan
Service scan Timing: About 85.71% done; ETC: 14:57 (0:00:14 remaining)
Nmap scan report for 10.10.1.114
Host is up (0.00029s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:67:BF:FC (Unknown)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.80%E=4%D=7/8%OT=22%CT=1%CU=33325%PV=Y%DS=1%DC=D%G=Y%M=F46B8C%TM
OS:=6A4E186B%P=x86_64-pc-linux-gnu)SEQ(SP=101%GCD=1%ISR=107%TI=Z%CI=Z%II=I%
OS:TS=A)OPS(O1=M5B4ST11NW7%O2=M5B4ST11NW7%O3=M5B4NNT11NW7%O4=M5B4ST11NW7%O5
OS:=M5B4ST11NW7%O6=M5B4ST11)WIN(W1=FE88%W2=FE88%W3=FE88%W4=FE88%W5=FE88%W6=
OS:FE88)ECN(R=Y%DF=Y%T=40%W=FAF0%O=M5B4NNSNW7%CC=Y%Q=)T1(R=Y%DF=Y%T=40%S=O%
OS:A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0
OS:%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S
OS:=A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R
OS:=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DFI=N
OS:%T=40%CD=S)

Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.29 ms 10.10.1.114

Nmap scan report for 10.10.1.115
Host is up (0.00016s latency).
All 1000 scanned ports on 10.10.1.115 are closed
MAC Address: 30:56:0F:55:66:04 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.16 ms 10.10.1.115

Nmap scan report for 10.10.1.116
Host is up (0.00021s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8D:2E:12 (Unknown)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.80%E=4%D=7/8%OT=22%CT=1%CU=33474%PV=Y%DS=1%DC=D%G=Y%M=F46B8C%TM
OS:=6A4E186B%P=x86_64-pc-linux-gnu)SEQ(SP=FC%GCD=1%ISR=10E%TI=Z%CI=Z%II=I%T
OS:S=A)OPS(O1=M5B4ST11NW7%O2=M5B4ST11NW7%O3=M5B4NNT11NW7%O4=M5B4ST11NW7%O5=
OS:M5B4ST11NW7%O6=M5B4ST11)WIN(W1=FE88%W2=FE88%W3=FE88%W4=FE88%W5=FE88%W6=F
OS:E88)ECN(R=Y%DF=Y%T=40%W=FAF0%O=M5B4NNSNW7%CC=Y%Q=)T1(R=Y%DF=Y%T=40%S=O%A
OS:=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%
OS:Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S=
OS:A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R=
OS:Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DFI=N%
OS:T=40%CD=S)

Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.21 ms 10.10.1.116

Nmap scan report for 10.10.1.117
Host is up (0.00040s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.15 (Ubuntu Linux; protocol 2.0)
MAC Address: F4:6B:8C:8C:EE:6F (Unknown)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.80%E=4%D=7/8%OT=22%CT=1%CU=32747%PV=Y%DS=1%DC=D%G=Y%M=F46B8C%TM
OS:=6A4E186B%P=x86_64-pc-linux-gnu)SEQ(SP=107%GCD=2%ISR=10A%TI=Z%CI=Z%TS=A)
OS:SEQ(SP=107%GCD=1%ISR=10A%TI=Z%CI=Z%II=I%TS=A)OPS(O1=M5B4ST11NW7%O2=M5B4S
OS:T11NW7%O3=M5B4NNT11NW7%O4=M5B4ST11NW7%O5=M5B4ST11NW7%O6=M5B4ST11)WIN(W1=
OS:FE88%W2=FE88%W3=FE88%W4=FE88%W5=FE88%W6=FE88)ECN(R=Y%DF=Y%T=40%W=FAF0%O=
OS:M5B4NNSNW7%CC=Y%Q=)T1(R=Y%DF=Y%T=40%S=O%A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)
OS:T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S
OS:+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=
OS:Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G
OS:%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DFI=N%T=40%CD=S)

Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.40 ms 10.10.1.117

Nmap scan report for 10.10.1.118
Host is up (0.00020s latency).
All 1000 scanned ports on 10.10.1.118 are closed
MAC Address: F4:8E:38:8B:65:6B (Dell)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.20 ms 10.10.1.118

Nmap scan report for 10.10.1.119
Host is up (0.00058s latency).
Not shown: 996 closed ports
PORT    STATE SERVICE    VERSION
22/tcp  open  tcpwrapped
|_ssh-hostkey: ERROR: Script execution failed (use -d to debug)
23/tcp  open  telnet     TP-LINK TL-SG2008 telnetd
80/tcp  open  http       Web Switch
| fingerprint-strings: 
|   DNSStatusRequestTCP: 
|     HTTP/1.0 504 Gateway Time-out
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Server Error Report:<HR>
|     <H2>Server Error: 504 Gateway Time-out</H2><HR>
|     <H2></H2><HR>
|     <HR>please mail problems to support@tp-link.com
|   FourOhFourRequest: 
|     HTTP/1.0 501 Not Implemented
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Server Error Report:<HR>
|     <H2>Server Error: 501 Not Implemented</H2><HR>
|     <H2>File not found</H2><HR>
|     <H2>/nice</H2><HR>
|     <HR>please mail problems to support@tp-link.com
|   GenericLines: 
|     HTTP/1.0 400 Bad Request
|   GetRequest: 
|     HTTP/1.0 200 OK
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Content-Length: 2074
|     Date: Sun, 31 Jan 2021 05:05:44 GMT
|     Last-Modified: Sun, 31 Jan 2021 05:05:44 GMT
|     <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
|     <html xmlns="http://www.w3.org/1999/xhtml" >
|     <head>
|     <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
|     <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1" />
|     <meta name="format-detection" content="telephone=no">
|     <link rel="shortcut icon" href="favicon.ico"/>
|     <link type="text/css" href="css/widget.css" rel="stylesheet" />
|     <link type="text/css" href="themes/steel_gray/css/layout.css" rel="stylesheet" />
|     <link type="text/css" href="themes/steel_gray/css/style.css" rel="stylesheet" />
|     <!--[if lte IE 8]>
|     <link type="text/css" href="themes/steel_gra
|   RTSPRequest: 
|     HTTP/1.0 501 Not Implemented
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Server Error Report:<HR>
|     <H2>Server Error: 501 Not Implemented</H2><HR>
|     <H2>File not found</H2><HR>
|     <H2>/fs/index.html</H2><HR>
|_    <HR>please mail problems to support@tp-link.com
|_http-server-header: Web Switch
|_http-title: Loading...
443/tcp open  ssl/http   Liaison Exchange Commerce Suite
|_http-title: Loading...
| ssl-cert: Subject: commonName=TP-LINK CA/organizationName=TP-LINK Technologies CO., LTD./stateOrProvinceName=Guangdong/countryName=CN
| Not valid before: 2019-03-20T00:59:24
|_Not valid after:  2039-03-15T00:59:24
|_ssl-date: TLS randomness does not represent time
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port80-TCP:V=7.80%I=7%D=7/8%Time=6A4E17BD%P=x86_64-pc-linux-gnu%r(GetRe
SF:quest,8D6,"HTTP/1\.0\x20200\x20OK\r\nServer:\x20Web\x20Switch\r\nConnec
SF:tion:\x20close\r\nContent-Type:\x20text/html\r\nContent-Length:\x202074
SF:\r\nDate:\x20Sun,\x2031\x20Jan\x202021\x2005:05:44\x20GMT\r\nLast-Modif
SF:ied:\x20Sun,\x2031\x20Jan\x202021\x2005:05:44\x20GMT\r\n\r\n<!DOCTYPE\x
SF:20html\x20PUBLIC\x20\"-//W3C//DTD\x20XHTML\x201\.0\x20Transitional//EN\
SF:"\x20\"http://www\.w3\.org/TR/xhtml1/DTD/xhtml1-transitional\.dtd\">\r\
SF:n<html\x20xmlns=\"http://www\.w3\.org/1999/xhtml\"\x20>\r\n<head>\r\n<m
SF:eta\x20http-equiv=\"Content-Type\"\x20content=\"text/html;\x20charset=u
SF:tf-8\"\x20/>\r\n<meta\x20http-equiv=\"X-UA-Compatible\"\x20content=\"IE
SF:=edge,chrome=1\"\x20/>\r\n<meta\x20name=\"format-detection\"\x20content
SF:=\"telephone=no\">\r\n<link\x20rel=\"shortcut\x20icon\"\x20href=\"favic
SF:on\.ico\"/>\r\n<link\x20type=\"text/css\"\x20href=\"css/widget\.css\"\x
SF:20rel=\"stylesheet\"\x20/>\r\n<link\x20type=\"text/css\"\x20href=\"them
SF:es/steel_gray/css/layout\.css\"\x20rel=\"stylesheet\"\x20/>\r\n<link\x2
SF:0type=\"text/css\"\x20href=\"themes/steel_gray/css/style\.css\"\x20rel=
SF:\"stylesheet\"\x20/>\r\n<!--\[if\x20lte\x20IE\x208\]>\r\n\t<link\x20typ
SF:e=\"text/css\"\x20href=\"themes/steel_gra")%r(RTSPRequest,116,"HTTP/1\.
SF:0\x20501\x20Not\x20Implemented\r\nServer:\x20Web\x20Switch\r\nConnectio
SF:n:\x20close\r\nContent-Type:\x20text/html\r\n\r\nWeb\x20Server\x20Error
SF:\x20Report:<HR>\n<H2>Server\x20Error:\x20501\x20Not\x20Implemented</H2>
SF:<HR>\r\n<H2>File\x20not\x20found</H2><HR>\r\n<H2>/fs/index\.html</H2><H
SF:R>\r\n<HR>please\x20mail\x20problems\x20to\x20support@tp-link\.com")%r(
SF:FourOhFourRequest,10D,"HTTP/1\.0\x20501\x20Not\x20Implemented\r\nServer
SF::\x20Web\x20Switch\r\nConnection:\x20close\r\nContent-Type:\x20text/htm
SF:l\r\n\r\nWeb\x20Server\x20Error\x20Report:<HR>\n<H2>Server\x20Error:\x2
SF:0501\x20Not\x20Implemented</H2><HR>\r\n<H2>File\x20not\x20found</H2><HR
SF:>\r\n<H2>/nice</H2><HR>\r\n<HR>please\x20mail\x20problems\x20to\x20supp
SF:ort@tp-link\.com")%r(GenericLines,1A,"HTTP/1\.0\x20400\x20Bad\x20Reques
SF:t\r\n")%r(DNSStatusRequestTCP,ED,"HTTP/1\.0\x20504\x20Gateway\x20Time-o
SF:ut\r\nServer:\x20Web\x20Switch\r\nConnection:\x20close\r\nContent-Type:
SF:\x20text/html\r\n\r\nWeb\x20Server\x20Error\x20Report:<HR>\n<H2>Server\
SF:x20Error:\x20504\x20Gateway\x20Time-out</H2><HR>\r\n<H2></H2><HR>\r\n<H
SF:R>please\x20mail\x20problems\x20to\x20support@tp-link\.com");
MAC Address: 34:60:F9:DA:D7:36 (Unknown)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: Device: switch; CPE: cpe:/h:tp-link:tl-sg2008

TRACEROUTE
HOP RTT     ADDRESS
1   0.58 ms 10.10.1.119

Nmap scan report for 10.10.1.120
Host is up (0.00050s latency).
Not shown: 996 closed ports
PORT    STATE SERVICE    VERSION
22/tcp  open  tcpwrapped
|_ssh-hostkey: ERROR: Script execution failed (use -d to debug)
23/tcp  open  telnet     TP-LINK TL-SG2008 telnetd
80/tcp  open  http       Web Switch
| fingerprint-strings: 
|   FourOhFourRequest: 
|     HTTP/1.0 501 Not Implemented
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Server Error Report:<HR>
|     <H2>Server Error: 501 Not Implemented</H2><HR>
|     <H2>File not found</H2><HR>
|     <H2>/nice</H2><HR>
|     <HR>please mail problems to support@tp-link.com
|   GetRequest: 
|     HTTP/1.0 200 OK
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Content-Length: 2074
|     Date: Sun, 31 Jan 2021 05:05:44 GMT
|     Last-Modified: Sun, 31 Jan 2021 05:05:44 GMT
|     <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
|     <html xmlns="http://www.w3.org/1999/xhtml" >
|     <head>
|     <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
|     <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1" />
|     <meta name="format-detection" content="telephone=no">
|     <link rel="shortcut icon" href="favicon.ico"/>
|     <link type="text/css" href="css/widget.css" rel="stylesheet" />
|     <link type="text/css" href="themes/steel_gray/css/layout.css" rel="stylesheet" />
|     <link type="text/css" href="themes/steel_gray/css/style.css" rel="stylesheet" />
|     <!--[if lte IE 8]>
|     <link type="text/css" href="themes/steel_gra
|   HTTPOptions: 
|     HTTP/1.0 501 Not Implemented
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Server Error Report:<HR>
|     <H2>Server Error: 501 Not Implemented</H2><HR>
|     <H2>File not found</H2><HR>
|     <H2>/fs/index.html</H2><HR>
|     <HR>please mail problems to support@tp-link.com
|   Help: 
|     HTTP/1.0 501 Not Implemented
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Server Error Report:<HR>
|     <H2>Server Error: 501 Not Implemented</H2><HR>
|     <H2>URL parsing error</H2><HR>
|     <H2>HELP</H2><HR>
|_    <HR>please mail problems to support@tp-link.com
|_http-server-header: Web Switch
|_http-title: Loading...
443/tcp open  ssl/http   Liaison Exchange Commerce Suite
|_http-title: Loading...
| ssl-cert: Subject: commonName=TP-LINK CA/organizationName=TP-LINK Technologies CO., LTD./stateOrProvinceName=Guangdong/countryName=CN
| Not valid before: 2019-03-20T00:59:24
|_Not valid after:  2039-03-15T00:59:24
|_ssl-date: TLS randomness does not represent time
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port80-TCP:V=7.80%I=7%D=7/8%Time=6A4E17BD%P=x86_64-pc-linux-gnu%r(GetRe
SF:quest,8D6,"HTTP/1\.0\x20200\x20OK\r\nServer:\x20Web\x20Switch\r\nConnec
SF:tion:\x20close\r\nContent-Type:\x20text/html\r\nContent-Length:\x202074
SF:\r\nDate:\x20Sun,\x2031\x20Jan\x202021\x2005:05:44\x20GMT\r\nLast-Modif
SF:ied:\x20Sun,\x2031\x20Jan\x202021\x2005:05:44\x20GMT\r\n\r\n<!DOCTYPE\x
SF:20html\x20PUBLIC\x20\"-//W3C//DTD\x20XHTML\x201\.0\x20Transitional//EN\
SF:"\x20\"http://www\.w3\.org/TR/xhtml1/DTD/xhtml1-transitional\.dtd\">\r\
SF:n<html\x20xmlns=\"http://www\.w3\.org/1999/xhtml\"\x20>\r\n<head>\r\n<m
SF:eta\x20http-equiv=\"Content-Type\"\x20content=\"text/html;\x20charset=u
SF:tf-8\"\x20/>\r\n<meta\x20http-equiv=\"X-UA-Compatible\"\x20content=\"IE
SF:=edge,chrome=1\"\x20/>\r\n<meta\x20name=\"format-detection\"\x20content
SF:=\"telephone=no\">\r\n<link\x20rel=\"shortcut\x20icon\"\x20href=\"favic
SF:on\.ico\"/>\r\n<link\x20type=\"text/css\"\x20href=\"css/widget\.css\"\x
SF:20rel=\"stylesheet\"\x20/>\r\n<link\x20type=\"text/css\"\x20href=\"them
SF:es/steel_gray/css/layout\.css\"\x20rel=\"stylesheet\"\x20/>\r\n<link\x2
SF:0type=\"text/css\"\x20href=\"themes/steel_gray/css/style\.css\"\x20rel=
SF:\"stylesheet\"\x20/>\r\n<!--\[if\x20lte\x20IE\x208\]>\r\n\t<link\x20typ
SF:e=\"text/css\"\x20href=\"themes/steel_gra")%r(HTTPOptions,116,"HTTP/1\.
SF:0\x20501\x20Not\x20Implemented\r\nServer:\x20Web\x20Switch\r\nConnectio
SF:n:\x20close\r\nContent-Type:\x20text/html\r\n\r\nWeb\x20Server\x20Error
SF:\x20Report:<HR>\n<H2>Server\x20Error:\x20501\x20Not\x20Implemented</H2>
SF:<HR>\r\n<H2>File\x20not\x20found</H2><HR>\r\n<H2>/fs/index\.html</H2><H
SF:R>\r\n<HR>please\x20mail\x20problems\x20to\x20support@tp-link\.com")%r(
SF:FourOhFourRequest,10D,"HTTP/1\.0\x20501\x20Not\x20Implemented\r\nServer
SF::\x20Web\x20Switch\r\nConnection:\x20close\r\nContent-Type:\x20text/htm
SF:l\r\n\r\nWeb\x20Server\x20Error\x20Report:<HR>\n<H2>Server\x20Error:\x2
SF:0501\x20Not\x20Implemented</H2><HR>\r\n<H2>File\x20not\x20found</H2><HR
SF:>\r\n<H2>/nice</H2><HR>\r\n<HR>please\x20mail\x20problems\x20to\x20supp
SF:ort@tp-link\.com")%r(Help,10F,"HTTP/1\.0\x20501\x20Not\x20Implemented\r
SF:\nServer:\x20Web\x20Switch\r\nConnection:\x20close\r\nContent-Type:\x20
SF:text/html\r\n\r\nWeb\x20Server\x20Error\x20Report:<HR>\n<H2>Server\x20E
SF:rror:\x20501\x20Not\x20Implemented</H2><HR>\r\n<H2>URL\x20parsing\x20er
SF:ror</H2><HR>\r\n<H2>HELP</H2><HR>\r\n<HR>please\x20mail\x20problems\x20
SF:to\x20support@tp-link\.com");
MAC Address: 34:60:F9:DA:D7:3B (Unknown)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: Device: switch; CPE: cpe:/h:tp-link:tl-sg2008

TRACEROUTE
HOP RTT     ADDRESS
1   0.50 ms 10.10.1.120

Nmap scan report for 10.10.1.121
Host is up (0.00059s latency).
Not shown: 996 closed ports
PORT    STATE SERVICE    VERSION
22/tcp  open  tcpwrapped
|_ssh-hostkey: ERROR: Script execution failed (use -d to debug)
23/tcp  open  telnet     TP-LINK TL-SG2008 telnetd
80/tcp  open  http       Liaison Exchange Commerce Suite
|_http-server-header: Web Switch
|_http-title: Loading...
443/tcp open  ssl/http   Liaison Exchange Commerce Suite
|_http-title: Loading...
| ssl-cert: Subject: commonName=TP-LINK CA/organizationName=TP-LINK Technologies CO., LTD./stateOrProvinceName=Guangdong/countryName=CN
| Not valid before: 2019-03-20T00:59:24
|_Not valid after:  2039-03-15T00:59:24
|_ssl-date: TLS randomness does not represent time
MAC Address: 34:60:F9:DA:D7:48 (Unknown)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: Device: switch; CPE: cpe:/h:tp-link:tl-sg2008

TRACEROUTE
HOP RTT     ADDRESS
1   0.59 ms 10.10.1.121

Nmap scan report for 10.10.1.122
Host is up (0.00072s latency).
Not shown: 996 closed ports
PORT    STATE SERVICE    VERSION
22/tcp  open  tcpwrapped
|_ssh-hostkey: ERROR: Script execution failed (use -d to debug)
23/tcp  open  telnet     TP-LINK TL-SG2008 telnetd
80/tcp  open  http       Web Switch
| fingerprint-strings: 
|   FourOhFourRequest: 
|     HTTP/1.0 501 Not Implemented
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Server Error Report:<HR>
|     <H2>Server Error: 501 Not Implemented</H2><HR>
|     <H2>File not found</H2><HR>
|     <H2>/nice</H2><HR>
|     <HR>please mail problems to support@tp-link.com
|   GetRequest: 
|     HTTP/1.0 200 OK
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Content-Length: 2074
|     Date: Sun, 31 Jan 2021 05:05:44 GMT
|     Last-Modified: Sun, 31 Jan 2021 05:05:44 GMT
|     <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
|     <html xmlns="http://www.w3.org/1999/xhtml" >
|     <head>
|     <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
|     <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1" />
|     <meta name="format-detection" content="telephone=no">
|     <link rel="shortcut icon" href="favicon.ico"/>
|     <link type="text/css" href="css/widget.css" rel="stylesheet" />
|     <link type="text/css" href="themes/steel_gray/css/layout.css" rel="stylesheet" />
|     <link type="text/css" href="themes/steel_gray/css/style.css" rel="stylesheet" />
|     <!--[if lte IE 8]>
|     <link type="text/css" href="themes/steel_gra
|   HTTPOptions: 
|     HTTP/1.0 501 Not Implemented
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Server Error Report:<HR>
|     <H2>Server Error: 501 Not Implemented</H2><HR>
|     <H2>File not found</H2><HR>
|     <H2>/fs/index.html</H2><HR>
|     <HR>please mail problems to support@tp-link.com
|   RPCCheck: 
|     HTTP/1.0 504 Gateway Time-out
|     Server: Web Switch
|     Connection: close
|     Content-Type: text/html
|     Server Error Report:<HR>
|     <H2>Server Error: 504 Gateway Time-out</H2><HR>
|     <H2>
|     </H2><HR>
|_    <HR>please mail problems to support@tp-link.com
|_http-server-header: Web Switch
|_http-title: Loading...
443/tcp open  ssl/http   Liaison Exchange Commerce Suite
|_http-title: Loading...
| ssl-cert: Subject: commonName=TP-LINK CA/organizationName=TP-LINK Technologies CO., LTD./stateOrProvinceName=Guangdong/countryName=CN
| Not valid before: 2019-03-20T00:59:24
|_Not valid after:  2039-03-15T00:59:24
|_ssl-date: TLS randomness does not represent time
1 service unrecognized despite returning data. If you know the service/version, please submit the following fingerprint at https://nmap.org/cgi-bin/submit.cgi?new-service :
SF-Port80-TCP:V=7.80%I=7%D=7/8%Time=6A4E17BD%P=x86_64-pc-linux-gnu%r(GetRe
SF:quest,8D6,"HTTP/1\.0\x20200\x20OK\r\nServer:\x20Web\x20Switch\r\nConnec
SF:tion:\x20close\r\nContent-Type:\x20text/html\r\nContent-Length:\x202074
SF:\r\nDate:\x20Sun,\x2031\x20Jan\x202021\x2005:05:44\x20GMT\r\nLast-Modif
SF:ied:\x20Sun,\x2031\x20Jan\x202021\x2005:05:44\x20GMT\r\n\r\n<!DOCTYPE\x
SF:20html\x20PUBLIC\x20\"-//W3C//DTD\x20XHTML\x201\.0\x20Transitional//EN\
SF:"\x20\"http://www\.w3\.org/TR/xhtml1/DTD/xhtml1-transitional\.dtd\">\r\
SF:n<html\x20xmlns=\"http://www\.w3\.org/1999/xhtml\"\x20>\r\n<head>\r\n<m
SF:eta\x20http-equiv=\"Content-Type\"\x20content=\"text/html;\x20charset=u
SF:tf-8\"\x20/>\r\n<meta\x20http-equiv=\"X-UA-Compatible\"\x20content=\"IE
SF:=edge,chrome=1\"\x20/>\r\n<meta\x20name=\"format-detection\"\x20content
SF:=\"telephone=no\">\r\n<link\x20rel=\"shortcut\x20icon\"\x20href=\"favic
SF:on\.ico\"/>\r\n<link\x20type=\"text/css\"\x20href=\"css/widget\.css\"\x
SF:20rel=\"stylesheet\"\x20/>\r\n<link\x20type=\"text/css\"\x20href=\"them
SF:es/steel_gray/css/layout\.css\"\x20rel=\"stylesheet\"\x20/>\r\n<link\x2
SF:0type=\"text/css\"\x20href=\"themes/steel_gray/css/style\.css\"\x20rel=
SF:\"stylesheet\"\x20/>\r\n<!--\[if\x20lte\x20IE\x208\]>\r\n\t<link\x20typ
SF:e=\"text/css\"\x20href=\"themes/steel_gra")%r(HTTPOptions,116,"HTTP/1\.
SF:0\x20501\x20Not\x20Implemented\r\nServer:\x20Web\x20Switch\r\nConnectio
SF:n:\x20close\r\nContent-Type:\x20text/html\r\n\r\nWeb\x20Server\x20Error
SF:\x20Report:<HR>\n<H2>Server\x20Error:\x20501\x20Not\x20Implemented</H2>
SF:<HR>\r\n<H2>File\x20not\x20found</H2><HR>\r\n<H2>/fs/index\.html</H2><H
SF:R>\r\n<HR>please\x20mail\x20problems\x20to\x20support@tp-link\.com")%r(
SF:FourOhFourRequest,10D,"HTTP/1\.0\x20501\x20Not\x20Implemented\r\nServer
SF::\x20Web\x20Switch\r\nConnection:\x20close\r\nContent-Type:\x20text/htm
SF:l\r\n\r\nWeb\x20Server\x20Error\x20Report:<HR>\n<H2>Server\x20Error:\x2
SF:0501\x20Not\x20Implemented</H2><HR>\r\n<H2>File\x20not\x20found</H2><HR
SF:>\r\n<H2>/nice</H2><HR>\r\n<HR>please\x20mail\x20problems\x20to\x20supp
SF:ort@tp-link\.com")%r(RPCCheck,EE,"HTTP/1\.0\x20504\x20Gateway\x20Time-o
SF:ut\r\nServer:\x20Web\x20Switch\r\nConnection:\x20close\r\nContent-Type:
SF:\x20text/html\r\n\r\nWeb\x20Server\x20Error\x20Report:<HR>\n<H2>Server\
SF:x20Error:\x20504\x20Gateway\x20Time-out</H2><HR>\r\n<H2>\x80</H2><HR>\r
SF:\n<HR>please\x20mail\x20problems\x20to\x20support@tp-link\.com");
MAC Address: 34:60:F9:DA:D7:47 (Unknown)
Device type: general purpose
Running: Linux 3.X|4.X
OS CPE: cpe:/o:linux:linux_kernel:3 cpe:/o:linux:linux_kernel:4
OS details: Linux 3.2 - 4.9
Network Distance: 1 hop
Service Info: Device: switch; CPE: cpe:/h:tp-link:tl-sg2008

TRACEROUTE
HOP RTT     ADDRESS
1   0.71 ms 10.10.1.122

Nmap scan report for 10.10.1.124
Host is up (0.00042s latency).
Not shown: 999 filtered ports
PORT     STATE SERVICE VERSION
9009/tcp open  http    Microsoft HTTPAPI httpd 2.0 (SSDP/UPnP)
|_http-server-header: Microsoft-HTTPAPI/2.0
|_http-title: Site doesn't have a title.
MAC Address: 30:56:0F:53:06:B1 (Unknown)
Warning: OSScan results may be unreliable because we could not find at least 1 open and 1 closed port
Aggressive OS guesses: FreeBSD 6.2-RELEASE (95%), Microsoft Windows 10 (92%), Microsoft Windows Server 2008 or 2008 Beta 3 (92%), Microsoft Windows Server 2008 SP1 (89%), m0n0wall 1.3b11 - 1.3b15 (FreeBSD 6.3) (87%), Juniper SRX-series firewall (JUNOS 12.1) (87%), Juniper Networks JUNOS 9.0R2.10 (87%), Juniper SRX100-series or SRX200-series firewall (JUNOS 10.4 - 12.1) (87%), Netasq U70 firewall (87%), Microsoft Windows 10 1511 - 1607 (86%)
No exact OS matches for host (test conditions non-ideal).
Network Distance: 1 hop
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

TRACEROUTE
HOP RTT     ADDRESS
1   0.42 ms 10.10.1.124

Nmap scan report for 10.10.1.125
Host is up (0.00014s latency).
All 1000 scanned ports on 10.10.1.125 are closed
MAC Address: 30:56:0F:55:64:74 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.14 ms 10.10.1.125

Nmap scan report for 10.10.1.126
Host is up (0.00016s latency).
All 1000 scanned ports on 10.10.1.126 are closed
MAC Address: 30:56:0F:52:30:55 (Unknown)
Too many fingerprints match this host to give specific OS details
Network Distance: 1 hop

TRACEROUTE
HOP RTT     ADDRESS
1   0.16 ms 10.10.1.126

Nmap scan report for 10.10.2.1
Host is up (0.00033s latency).
Not shown: 999 closed ports
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.13 (Ubuntu Linux; protocol 2.0)
MAC Address: 6C:3C:8C:08:4D:56 (Unknown)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).
TCP/IP fingerprint:
OS:SCAN(V=7.80%E=4%D=7/8%OT=22%CT=1%CU=43230%PV=Y%DS=1%DC=D%G=Y%M=6C3C8C%TM
OS:=6A4E186B%P=x86_64-pc-linux-gnu)SEQ(SP=102%GCD=1%ISR=10F%TI=Z%CI=Z%II=I%
OS:TS=A)OPS(O1=M5B4ST11NW7%O2=M5B4ST11NW7%O3=M5B4NNT11NW7%O4=M5B4ST11NW7%O5
OS:=M5B4ST11NW7%O6=M5B4ST11)WIN(W1=FE88%W2=FE88%W3=FE88%W4=FE88%W5=FE88%W6=
OS:FE88)ECN(R=Y%DF=Y%T=40%W=FAF0%O=M5B4NNSNW7%CC=Y%Q=)T1(R=Y%DF=Y%T=40%S=O%
OS:A=S+%F=AS%RD=0%Q=)T2(R=N)T3(R=N)T4(R=Y%DF=Y%T=40%W=0%S=A%A=Z%F=R%O=%RD=0
OS:%Q=)T5(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)T6(R=Y%DF=Y%T=40%W=0%S
OS:=A%A=Z%F=R%O=%RD=0%Q=)T7(R=Y%DF=Y%T=40%W=0%S=Z%A=S+%F=AR%O=%RD=0%Q=)U1(R
OS:=Y%DF=N%T=40%IPL=164%UN=0%RIPL=G%RID=G%RIPCK=G%RUCK=G%RUD=G)IE(R=Y%DFI=N
OS:%T=40%CD=S)

Network Distance: 1 hop
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE
HOP RTT     ADDRESS
1   0.33 ms 10.10.2.1


mtech@programming-lab-25:~/Desktop$ man nmap
mtech@programming-lab-25:~/Desktop$ sudo apt install tcpdump
[sudo] password for mtech: 
Reading package lists... Done
Building dependency tree... Done
Reading state information... Done
tcpdump is already the newest version (4.99.1-3ubuntu0.2).
tcpdump set to manually installed.
The following packages were automatically installed and are no longer required:
  libffi7 libpython2-stdlib libpython2.7-minimal libpython2.7-stdlib python2 python2-minimal python2.7 python2.7-minimal
Use 'sudo apt autoremove' to remove them.
0 upgraded, 0 newly installed, 0 to remove and 153 not upgraded.

mtech@programming-lab-25:~/Desktop$ sudo tcpdump -A tcp
[sudo] password for mtech: 
Sorry, try again.
[sudo] password for mtech: 
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on enp2s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
^[[^C   
0 packets captured
1 packet received by filter
0 packets dropped by kernel
mtech@programming-lab-25:~/Desktop$ sudo tcpdump -A tcp
tcpdump: verbose output suppressed, use -v[v]... for full protocol decode
listening on enp2s0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
15:39:29.946854 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [P.], seq 2002626092:2002626117, ack 896572643, win 1540, options [nop,nop,TS val 1875845 ecr 1594263330], length 25
E..M.\@.@. ..Rp.

.C....w].,5p......V\.....
...._..".......T.....i
NGD..T.,X.
15:39:29.947132 IP programming-lab-25.35980 > lb-140-82-112-25-iad.github.com.https: Flags [P.], seq 1:30, ack 25, win 595, options [nop,nop,TS val 1594323331 ecr 1875845], length 29
E..Q8.@.@...

.C.Rp.....5p..w].E...S.......
_.q..........y.....2z.:Z.......x.m..J
15:39:29.947262 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [.], ack 30, win 1540, options [nop,nop,TS val 1875845 ecr 1594323331], length 0
E..4.]@.@. ..Rp.

.C....w].E5p......zy.....
...._.q.
15:39:36.506200 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [P.], seq 207343249:207343275, ack 3843062729, win 1540, options [nop,nop,TS val 1877813 ecr 2765614526], length 26
E..N.s@.@.N}.Rp.

.C.....[....{............
...5..........,.W..x.....i.5......
15:39:36.506431 IP programming-lab-25.43950 > lb-140-82-112-26-iad.github.com.https: Flags [P.], seq 1:31, ack 26, win 595, options [nop,nop,TS val 2765674526 ecr 1877813], length 30
E..R.<@.@...

.C.Rp.......{..[.....S.......
.......5......I....N.(........./.W...N
15:39:36.506551 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [.], ack 31, win 1540, options [nop,nop,TS val 1877813 ecr 2765674526], length 0
E..4.t@.@.N..Rp.

.C.....[....{.....[N.....
...5....
15:40:25.847366 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [S], seq 1493097599, win 64240, options [mss 1460,sackOK,TS val 3236529782 ecr 0,nop,wscale 7], length 0
E..<..@.@...

.C.e.[....X............;.........
...v........
15:40:25.847693 IP 151.101.1.91.https > programming-lab-25.37128: Flags [S.], seq 1707965010, ack 1493097600, win 32768, options [mss 1400,sackOK,TS val 1892615 ecr 3236529782,nop,wscale 5], length 0
E..<..@.@....e.[

.C....e.zRX.......S:.....x...
.......v....
15:40:25.847723 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [.], ack 1, win 502, options [nop,nop,TS val 3236529782 ecr 1892615], length 0
E..4..@.@...

.C.e.[....X...e.zS.....3.....
...v....
15:40:25.849222 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [.], seq 1:1389, ack 1, win 502, options [nop,nop,TS val 3236529784 ecr 1892615], length 1388
E.....@.@...

.C.e.[....X...e.zS...........
...x.......	$..	 .......c...........&.E.(.<!tG....] .....5PS.X*.]..W[./t..h..9....S.. .......+./.....,.0.
........./.5.............ads.mozilla.org..........
...............................h2.http/1.1..........".
...............3./.-.....$....w8@..8.6R..5....G.(.....F.>?.f[6.MP4q.-.T:......8Q.	...h..I..l4;vFgq...v.aH}V0R.*{.7...M...e....3....x}...k{ .8B....X..c.3C..Z...!l,..u^.'c.L5.NF.<L.4....2.<......%}..._.0)).X$|1i,....d'..(......4Zh.L.:..$ ..I@y[e..MRQ.....w_!.q..e(.<+...lyX........3........W..3..........e.S....6.^#.....?S.iXK..=.{..e+.a...P.8....z'X.w./...1kh8>8...g .	....i6..r.\......$...j..>U!'....;X.W%1.Q.S...<.$.l...{!.;...&......wI{*.....n..%.i..Z..d.R.!..v......X/.z	..G..E...Ep..._.26....rt.4H.........F.{.e.(.W)C.KL..DxQf...u.5T:....4...v....T..I..b8.}U...WU........%.......U$.)G....H......0....@.mv.kX...k	.	1....'&..@......I...<.aW.|W...>...u...O*(.......r......\.k....4.....G`I.mP.3%w/.....8.D....s.V#}\..zyu.1!8....Pn.C..I..Q.w..9....o.9..U.1w..G...}!.-...JX.7$..}B...6..c,......@0L..X..?..6..$.....j}._..pg...
.Ox.........s..-"h..<..B]. ...i.......4. ...U......g ......RF..bo	g..F.y...5F.O..q..#	.
.T...)I..G...'k.x..G.....h...,..g|.$.2..9.....7+.@y>R0h.+M|..a.O.~..[..vVQ.&.Sz.n.q.........|M*v.e..3...`...G..D.z..{.5..D.....QT..t..%..`.%..| .V..d4.|..43..0LV.G.h(.$y.)j)....[.
.G
l.?Cfj......l.:.F.9....j..=ifU..2..J...p.Pd$L..5Y.X1ZO.....
.t.L......s.....p&.....b.....
15:40:25.849231 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [P.], seq 1389:2346, ack 1, win 502, options [nop,nop,TS val 3236529784 ecr 1892615], length 957
E.....@.@..`

.C.e.[....X...e.zS...........
...x.... .}]...U...Z......v...Qb.../...D./...)B...<-..G<.......%... .../...D./...)B...<-..G<.......%...A....-!..6..../.v..mt.....T..o.?ivB......B9(q.-..1e...J.......L.x..*...+....................................-........@....................... .......B.cO......?.b-...9.V2!.]........u.C.T}_E...;p..!..9...6>..!......rB:...T...i......I.B.Y.I.K.B..I*...k...4....'...+...........p..,Y.c}.L..d.(+.m.....g.......6.......r...".?..<{.7Q.2p..S6..'c...O3.q..D......+.....x...:......3.....[....d...b	r[......8......*..~{.......x...i...M=..v..}H..c....UE6.....X..._..!...z.............f.k.S.g....[.*ns...u[...Z.....&|5.....q.4=....QN~.....~.I9..aC.#..!...Y!..Z..,..	...f..../.../ZF..a..;W-.-
..Hf....y.y......4y....e..Fl....abD?.:...;.=U...4	....
....~.)..........Rue......1..3.A@.....S.8...#z.1.6.T.....r.I....y.1zu[;.f.......X.k..8I.~....F...........JIo..|^.Gyh....iU...26....jr...gY.....Cb..i......sp*$...hJ.o.CV...y./...)...6.Q...J..GY..! w.;.uBF..K.^..^(....{.......9.b]
15:40:25.849366 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [P.], seq 2346:2352, ack 1, win 502, options [nop,nop,TS val 3236529784 ecr 1892615], length 6
E..:..@.@...

.C.e.[....X...e.zS.....9.....
...x..........
15:40:25.849380 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [P.], seq 2352:2444, ack 1, win 502, options [nop,nop,TS val 3236529784 ecr 1892615], length 92
E.....@.@...

.C.e.[....X...e.zS...........
...x........W.......h.%..Nj.z....&...H.Fb.#P...<x...8..Ol...n...\aG....J..W.!.mjYn$k.'c....-.WN..Z.|
15:40:25.849443 IP 151.101.1.91.https > programming-lab-25.37128: Flags [.], ack 1389, win 1540, options [nop,nop,TS val 1892616 ecr 3236529784], length 0
E..4.T@.@..b.e.[

.C....e.zSX........U.....
.......x
15:40:25.849451 IP 151.101.1.91.https > programming-lab-25.37128: Flags [.], ack 2346, win 1540, options [nop,nop,TS val 1892616 ecr 3236529784], length 0
E..4.U@.@..a.e.[

.C....e.zSX..............
.......x
15:40:25.849530 IP 151.101.1.91.https > programming-lab-25.37128: Flags [.], ack 2352, win 1540, options [nop,nop,TS val 1892616 ecr 3236529784], length 0
E..4.V@.@..`.e.[

.C....e.zSX..............
.......x
15:40:25.849533 IP 151.101.1.91.https > programming-lab-25.37128: Flags [.], ack 2444, win 1540, options [nop,nop,TS val 1892616 ecr 3236529784], length 0
E..4.W@.@.._.e.[

.C....e.zSX........6.....
.......x
15:40:25.851506 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [S], seq 876273415, win 64240, options [mss 1460,sackOK,TS val 3236529786 ecr 0,nop,wscale 7], length 0
E..<..@.@...

.C.e.[....4:...........;.........
...z........
15:40:25.851738 IP 151.101.1.91.https > programming-lab-25.37140: Flags [S.], seq 3483691154, ack 876273416, win 32768, options [mss 1400,sackOK,TS val 1892616 ecr 3236529786,nop,wscale 5], length 0
E..<..@.@....e.[

.C........4:.......M.....x...
.......z....
15:40:25.851747 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [.], ack 1, win 502, options [nop,nop,TS val 3236529786 ecr 1892616], length 0
E..4..@.@...

.C.e.[....4:...........3.....
...z....
15:40:25.853152 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [.], seq 1:1389, ack 1, win 502, options [nop,nop,TS val 3236529788 ecr 1892616], length 1388
E.....@.@..V

.C.e.[....4:.................
...|.......	2..	....g.P.....~.....%.?.M._l..e.S..c9 H.....g<.:..U......]A.......
.
C. .......+./.....,.0.
........./.5.......". ...mozilla-ohttp.fastly-edge.com..........
...............................h2.http/1.1..........".
...............3./.-.....uW....R.].1.7..p...+=$Aw.2D.=*9`.....p......q*{.{......G
.U..m..e.s...r....h.	.>.'.E.........7FS[...J...=.,.'M.gJ....@{..~..A....q@t..`.....a.I..(.A.....|.!.....iU...Y$.'..l.....Ux
...z....x............s.....}....s]Zq.?.o...L..l..r.G..fmq.../D.<..g4+S..p..Uz.O...(Zu.fUQ.^...X..*...g.%.. ...Q..dC.U...7u...[}.a.7...Imlt.Ce.<CY.."..Nf$.5.z{cH4..EG..W_.w..Cbq,I_..........y.c.....U.....#u7...@E..1v..A.0.TD..>Su......i...v.-ny}&.b...M...Z{.......Gf..[..U.2.|.2.....Q.@.e0.x.....c.j:.....j.B6.....Uv.....<..*<.rh....0tb......g.)e...W.,..PMRf..&_...'.2.g..sC\../..LF.4)..h.....`7..	..t[ah.7....e.x.7~.....jb7.X...U>.w...r........g../..zj...C{..|(.x.IG.e......cU....tw.nL..Zwh3cR..}..a..OD.U...c..7. ..G.......V.FxX*.PRs
F.~?9...Q...5....P+..3.B>B;a....{........P.D...K~U%......y11).Ns...cM......Qjf!.!.......T.7...a%..E..6e..a...:yr...J./`(.#u..X.F._I96.......yp.z..VQ..C......z..L..)....[..t.x...2..^a|#.x.{.G5;.f.T"H........f..p-..hf...z....7..l(Q....v2..
.Ph*..haz..5.O.7I..Q.2[......W73...."...XE."....9..5H7..|.........(s..L5..m.....P.*....P......4p.!4.V..*(.`..c.uh..{&'.4U ^......*|.1>.2..3.......<...L.J._.8;..nE"...%.)~.3.K.m. *.p..Gv..0..5
15:40:25.853160 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 1389:2360, ack 1, win 502, options [nop,nop,TS val 3236529788 ecr 1892616], length 971
E.....@.@...

.C.e.[....4:.t...............
...|....,..R..\f.$..J..L&	.}Z..}/'........O...I.M....o+.....Hi.G...&.......F5M... I.M....o+.....Hi.G...&.......F5M...A...V...2...B1&........S. ..(...n.....,...Cok.G.cv....u.$..[.......*...+....................................-........@....................... i....o....kH....j..F.\}........e...^eP.../...v.aq.{.{Ms.U..\.............w]~fQ.P...D..CCa....%oi.....w:..<....y....P....Ke2T..a.(...w.~.[....U.)..T..e.b..p.	.,.............d.B.$.E.%h... ....p0..Q|Q..n.:N.S;......m.(.-._)3,..7.....e....?D....SY"0....7.P...B..$qv#}.4..NFC..1..`....|..5...).X.../..n..C...p......@.._..0h........m,`.m8F..%	.*:G....=B.m..).]..{ ........$...7..M.e....	..._Hf.........7E.].d.nETh..Q...1..e......z.b...S........2%....o_.1....x....x..29.Lh.?=..jf.."!q
.I.........N...'.p..)..........Rue......1.....H.F..........9.w....{o....Y.8.......?";........h
...5.*3B%..,~... ....W5......"./...f......4...EJ.....f;.mw=..iQl.C...,).pJN....+o...SVl....}.y..3.....[b%xp....I.! 9..E..F...Q.g...=.	........7:...
15:40:25.853269 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 2360:2366, ack 1, win 502, options [nop,nop,TS val 3236529788 ecr 1892616], length 6
E..:..@.@...

.C.e.[....4:.?.........9.....
...|..........
15:40:25.853394 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 2366:2458, ack 1, win 502, options [nop,nop,TS val 3236529788 ecr 1892616], length 92
E.....@.@..c

.C.e.[....4:.E...............
...|........W....?.P.4.WJ.S.T....A{...o....:..A..%....V.v......pR.u+.....C.z.h..H..T.M..^.(.:.......
15:40:25.853410 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 1389, win 1540, options [nop,nop,TS val 1892617 ecr 3236529788], length 0
E..4	.@.@....e.[

.C........4:.t....@i.....
...	...|
15:40:25.853414 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 2360, win 1540, options [nop,nop,TS val 1892617 ecr 3236529788], length 0
E..4	.@.@....e.[

.C........4:.?....<......
...	...|
15:40:25.853416 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 2366, win 1540, options [nop,nop,TS val 1892617 ecr 3236529788], length 0
E..4	.@.@....e.[

.C........4:.E....<......
...	...|
15:40:25.853498 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 2458, win 1540, options [nop,nop,TS val 1892617 ecr 3236529788], length 0
E..4	.@.@....e.[

.C........4:......<<.....
...	...|
15:40:25.907864 IP 151.101.1.91.https > programming-lab-25.37140: Flags [P.], seq 1:1619, ack 2458, win 1540, options [nop,nop,TS val 1892633 ecr 3236529788], length 1618
E...	.@.@....e.[

.C........4:.............
.......|...........J.._d....P.......:..qv......i... H.....g<.:..U......]A.......
.
C....t.+.....3.d...`jLb.<X...g..k....... ..+...w..(k...v...Kn..j....&K$.z.$...e........>...D..{%..b.cd.w0..\.......+?i...E...37.2.S.`"..n	#...\P>.x.U..7.......!..L(;..8,pL..(f......_2...6......U........3l..X4.v......>.#b.N.& 7..@-..J.p.....A.. h-.t...pX.....x*...pmt.z.z...M......lKM.8..C......P1.n.j..d/T....
..... V.	........u.Q.Oj..2d_........ViDq.za...Q.ug.....'..v.. ..Q.............9......I...D.1w	j.;..a...&.9..<.o..taW.V..2.Q.......2..
.........+&.K....r.Ffx#..Q..}wjo.2..E5.oe.....h.....s.....	..~m%04Cg~....X..g..-NX....k_..%xNg..4..o.....-..Ey.K.....c.d..>..\.....U....J ...].q..<g}.....:.....l....6%q.^s......J.,.....o...!.l..EmP]...1E......]...k..G..}....6..k ."..a.e.t....'...._.Y.P....X.....<.@....M<.".).:F...!Q........|.$9....O .!x0....Y..._..)}6I.$.q.L..yN@.6..*....i...X..$..9..7q8.@Bt...4..Qbw:.....	:.Jh.c'.3(.H.S.a...,.B..".G..G.p... .....P...B:~..='N.;`a..Q.F.K.u....M....h......9.Ag..^..".....l.6iv.I&.?-..I_B...r.'.F..}.:......C..c.%!..0.*...eP..]...^8...%AR..!...[:.i..h#.fo.4.0.X|.....	o.i.....'....C?..a..W.o$e.A..-....z.......S@x...@..5......Q.....w..}........tZb.gv......(~.,.K........o.Ck.....[..q[O@,i.....u..)..............(<<.......&..g..['&.9......}g..(...L..ZS.....5.'..2h....X..N.3x...=.=h.+^3.....1...GI.....V<8....xG.....A....g..:.....
......../P.y....s2....._".#i..ES..>I%It.%...Iq.2o..S.......c.......}u..U...Z.[j....l..~.QYr..`...6......<.%a............c.#.>rZ...T..;..0Dx/..m.J..).e.......2.	...!.<i..hB....7...&[.5eQ..s..=.+AUq...B.).....<........xZu.dN.......0..i...*...6<........-...Y..M<>.....u.P
15:40:25.907900 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [.], ack 1619, win 516, options [nop,nop,TS val 3236529842 ecr 1892633], length 0
E..4..@.@...

.C.e.[....4:...........3.....
........
15:40:25.909553 IP 151.101.1.91.https > programming-lab-25.37128: Flags [P.], seq 1:1619, ack 2444, win 1540, options [nop,nop,TS val 1892634 ecr 3236529784], length 1618
E....X@.@....e.[

.C....e.zSX..............
.......x...........p..%..[j............*.J.J.~?.... .....5PS.X*.]..W[./t..h..9....S.....t.+.....3.d...`.r..3...}.e.......r............l.\.Y.W$.ov..)....@..UVG.u.`:.....[...........$e..G.`%{.q.....W........i.,..$M.OiI..0.........1......v.. f3...?....$u...(...`..$.B.....S..^..m.QK.....-...6.ju.b..............?.Hy6.2...j9.EB7i$,d..A...O...
..!.......e.=.........$.....+.(.-.A.(I..p...b.2.	..v9..6.^
...3j<.{t4-..s..Z......!..\......E....3..G.w..a.<....9~.B.....fuWn.....|._..f..{....xX..B...u!..D.m..?........t]S....G...]..|..D..-.~G....)z}0_N..k`.i.jX...?U.S.(_.vT........I....g...R...............0W....]...........Y..jR.&....q[y!X
...1^J..2....]...1{/....zY.G.*..%`......{$....[.2.Q......)......D......y'.J..'....*4....A...$......./u.,.7..G........h..=. ._X....o.(..>.!....u%J...t..]mM.`\.....$_h..M!...}
qh.A.....dy*?.\....C.3..m9F.E\...U.|;w.z.....H]e|..
w5..)Kc..$p...f...;z1{.Cr.&.m3..hAt.Vb_Jq-.r.......MsAty.6.C..iS[.....Jfo.{"..
.A.
..i.;.H+2{....9.%..1.2....$..i....D...+..Q.`.K i.........O.`.q.]vt.G.....9.L..9;W	;..........H$.|S....X.	....&....l} GMn..39...Y.bG|.hb....z.|.....D..4...^.......j^.e.~....8,7'.z.G....5|..}6..A.(.....O.J.YD......./...#\...........A;/.....b.k.......R...t.*5.>zfZN...:.+%}K.S.v!...g.X.)..............(`RG~b.>...j.0.3....N.Z.R..!048......sng.....5.s)'.&.....7k..gN.S...^.(.)J..l@..<.8...c...*[.`..L........W....c.....kG^..k...M./O...x~?...@..........\t..q.t.X....../i.f".o.A...a.KA....'..`./S. ....F...(.....I......f...U.`5}...~......	....M...-Z...af
.7...]....r...N9.	q..B...n	...a.............m...\v.%..N<..a..*..dw'...._....<......s....wZ..........H...\.....xN...........*....S..n.....
15:40:25.909571 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [.], ack 1619, win 516, options [nop,nop,TS val 3236529844 ecr 1892634], length 0
E..4..@.@...

.C.e.[....X...e........3.....
........
15:40:25.909634 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 2458:2542, ack 1619, win 516, options [nop,nop,TS val 3236529844 ecr 1892633], length 84
E.....@.@..i

.C.e.[....4:.................
.............b..2r.N.
.......>hO......5!.k..x.sHX.8.nij4.
......dfC.3U..j..bn,b..!A..-....Q.
15:40:25.909847 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 2542, win 1540, options [nop,nop,TS val 1892634 ecr 3236529844], length 0
E..4	.@.@....e.[

.C........4:......5M.....
........
15:40:25.910211 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 2542:2573, ack 1619, win 516, options [nop,nop,TS val 3236529845 ecr 1892634], length 31
E..S..@.@...

.C.e.[....4:...........R.....
..............$..
....O1.o........$.=..
15:40:25.910422 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 2573, win 1540, options [nop,nop,TS val 1892634 ecr 3236529845], length 0
E..4	.@.@....e.[

.C........4:......5-.....
........
15:40:25.911698 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [P.], seq 2444:2528, ack 1619, win 516, options [nop,nop,TS val 3236529846 ecr 1892634], length 84
E.....@.@...

.C.e.[....X...e..............
................ ...{...FV.......o....5....|-'....'.......i&..........6...Qf...w+.....P= .`y
15:40:25.911830 IP 151.101.1.91.https > programming-lab-25.37128: Flags [.], ack 2528, win 1540, options [nop,nop,TS val 1892634 ecr 3236529846], length 0
E..4.Z@.@..\.e.[

.C....e...X.._.....@.....
........
15:40:25.911893 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 2573:2842, ack 1619, win 516, options [nop,nop,TS val 3236529846 ecr 1892634], length 269
E..A..@.@...

.C.e.[....4:...........@.....
.............@g.;.......7,O.g`%.3M....}.....Z...&K	.......Yn.YC.?D..u.V..C..W._.=.x...U.a....M.g.Jc...v..K._...Sk+.]0....A.-..[).....!0.M.;...__{$...B...C....6.y..s._z.;...4D..s.{|.p,..K.....X.9{.~.......*....k...H.`.]T..5Z.j.....j.../.M... .........>9...@...&@F........b{_?...
15:40:25.911905 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 2842:3333, ack 1619, win 516, options [nop,nop,TS val 3236529846 ecr 1892634], length 491
E.....@.@...

.C.e.[....4:.!...............
..............*...ix".._.....1...G;..0'F.H&......8...;...%Wv...e5i.k..E2;....Ut|qu...y...|...|.......).
U...........Ys.E..3..m..6......nf....H..%I...}.O0 }..Qb.Ak.D&.l.j....G3.TI...,....w.t@........X...\..K,..M.R.>.......@..
.....'.}......1......V..@.Q.&...S....G,..hF[$.M............4..P...;....7dt..C....$..7.kc'..V....H...!.^L..E.u@.......-...R?.~...N.*....U......`P.....[.#...4h4.'..w.{......#....].`..1.9.*"...N{............?j....#..w..z......r......."re.:.qo.p.HW?..=..W!......D....n..T.A[:...
15:40:25.912014 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 2842, win 1540, options [nop,nop,TS val 1892634 ecr 3236529846], length 0
E..4	.@.@....e.[

.C........4:.!....4......
........
15:40:25.912050 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 3333, win 1540, options [nop,nop,TS val 1892634 ecr 3236529846], length 0
E..4	.@.@....e.[

.C........4:......24.....
........
15:40:25.912183 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [P.], seq 2528:2559, ack 1619, win 516, options [nop,nop,TS val 3236529847 ecr 1892634], length 31
E..S..@.@...

.C.e.[....X.._e........R.....
................"r...x..mI.....v.....K.
15:40:25.912296 IP 151.101.1.91.https > programming-lab-25.37128: Flags [.], ack 2559, win 1540, options [nop,nop,TS val 1892634 ecr 3236529847], length 0
E..4.[@.@..[.e.[

.C....e...X..~..... .....
........
15:40:26.251731 IP 151.101.1.91.https > programming-lab-25.37140: Flags [P.], seq 1619:3007, ack 3333, win 1540, options [nop,nop,TS val 1892736 ecr 3236529846], length 1388
E...	.@.@....e.[

.C........4:.............
............s..q.).P..c7[I.....W?.R...)...[E.`w..w...@z..A.V0.p.sl.A.........{Q*.*?.6...x.D.FP....6..*).<.T...#...xW.#...^.]a....-.....`..$..D...4..O.t.....p.2...f.`..........}.!.pv.e.M...p./)yEV.S..Z1...{.q... fURX.6".,-..}....)s.m....i.....a.h...4...<B.....:.phk...3b...U.......|...z..E.#..^Q....r...G...{...@...z......E.8...[..PUINF..m.Vi.O
]...X...w......_.Eb.J...5..#.cHL....6T8........*g1....5..17.
~......)..."u...l:b.6..2.pN..c...9..vk.)...^.8..Y.y..L....` .c^.B.Bd.X. C.9...[......X....*[..\......%.ub.xpD..P.h0.,....h.....e..y......K.ae..
-.z4?...(.5s0'T.....f
........M.F......<^....J.(.....+...H...0.].4....=tXL.......1..T~...9'g>..He..P.'...............X.EP........}b.....'x..}....r...\s.-..O/#.T..@.3.^4F.n.Xd....MH.x..+.......I....)........AS....%...o..i.b.~..._Z...H.....R.+.....,&^..Hh.Ed...B.|.aC...r&.(j3......Y.R.Ikw ....d\.....<Nn.......#N.kM..D..M@.	..@.G$|..~.'..`.N..hXx ....2....o....Tj....N...%.e.Db.3\F......V'..}..\O.s.&.!\|K..".....J.WL....Q}.JD...."1....4....y._..).;..&.?...	l.\.S..!.;.U...W..E.2El/y..T...F'....l....k..(....w.._.........qo.d.T....r.9.wr..hr..R.ojSb......._..;....b..m.&.J....!Ni..J....,.w...6Z...:...,..	w.k..MM.b.yF..N..D.wZ.....Z;....k....`A..........)N.&Z.n...g.U.XL0u..
c4..`0.Q...}lQ...bv.,.,..@.|.,....>..........>j....j....vA.Tp.........0.....c.Va....	.............<....P^.. ......Yn.FN...o+$.8ee....^HU..@...Z_so.0.V]...
]...kJ.`...lS....
15:40:26.251764 IP 151.101.1.91.https > programming-lab-25.37140: Flags [P.], seq 3007:5758, ack 3333, win 1540, options [nop,nop,TS val 1892736 ecr 3236529846], length 2751
E.
.	.@.@..R.e.[

.C.......Q4:.............
........]Fc.......h.....s.c...>m..R].D.....%Sb.0J...;dy....v..X..%..1m...|EaKn}.;K8...a...X.R.kZ.!d...H.......qV.A{.zs.H..........32......v....u.5W.......Nbw.....wk....=..
.....#...C,4.3p....>.>...y..[&......%...8.Q4.`=..p....H...%^1d..[-........./h-B.:.+..N.......`......%.a/.k.......OD|.......C..)..V..o^1...k.5....j...*5..n{..
.j;,>....r2Q...R.Z...+.DbI8....M.z...m;...=......~.....C..s....q4........ .a'...S/........dw.'..w..e.Q....2........x...........:/....G......m.....
X...<f...3..*... .r.x.ux........@.E.."K.../.`U.O.
........{..E..c....vh}. ..Y....F..E..M....%..I+{...&..Y`..N.18Ur.5.......s'.%...L..Y...u...z.Ckx.,.j+.1.\...,....2C..!..Vi......K.\V.8\f.h.....%U~./w&.d.K"~.75.G.......~...M!...zIR...?....'.3.i1=..N`6.X....L...'2d.u..I.....f.,|.....yC.	+.|.|.2486./.2....e..u...[G..[..... "1i..r..DI2.......a.(...:..|~7....h..)..2.....i.ND..U..%........0k....vHy...^|...?.Y.....@}.&O..A'..u..,:.....K....S|o..]..t<......Y!L.#.2...1i...f..(...jC...<IlB..|.5....S.....|nMW......2)...j.h...A.<\m...P"\...d.......D5.V*..2 .w..}.........v.....P......'..T..]...<.Q.........(.....l..>.X.@....D.?.b.....^...;......;8...."_.l.8..d..G....E.	:.,....v......N.y.........|......./.V.....1..E......~nt....o.|I.".w.......G.(.H..K.Xp......K9...7dv.W...2\.Y...3.C9t)dL...co
7....)".st$.j`..F.	.=M..c7..%.RY..S...R0......
...A......G...e.N..i.....UK....A?W.h2.."e...}.....^.x~E.q.Q.$.Yu....>.........P!.<.,.4y..6..I......6F..'.;.....6j.....}....I....k...?M..Y...3[.....9..0G.4 ....:R.M..o.......Q.....B.9...R.....R.)w..Q./T.UEur.!............pC...;S.........Ta....X.1.L.p....6.....k.........X.p..Rw.......g!.h...x....).I..z....d.....w.^'.j.a(i...8...j..~7.Y..z.e(r......&c).P..X......%q.8D1....a..s.}.'.h;..C	.uF..\B/Z....C6#.....L.......+V.u.
\W.....)..
.h...u...#....#p.F.^...~..Pr6...7FL......e.".&.XH.~.mC.....ae1...'UH#|1."H.......Zo$q....u..P.......Vvju.*,...s.....d...'..X.w...f.IGl.O	...s..I...B....'.Q..h....R.
[n..!..A.Qq.,.he..A....e.......sR-......?.9..........$ hUfL..w_.@.T0!......jO.~a.....F.....h.n.3....C..9^..S...`+...3.#e.g`.p....lL....)...8..n......i+..bV.k.m....l.\....
....R).....-I."..Q.P5........6.6..C8......N.[...DZ..*..t+.}.p....s..#.....}.g.......(~!..{.v..V.p2]!..........Kho....m....%y}....X...Qn.P.f...*..KU&..
9...6$j..Cw.......1)......!.u.f.n..-L...;....*...Zdd.e.......N........Z.D~..p..8....A|........}n.
..%..?........fD<.......	...K..........u..E..D!r.U...8sd...m.....y....rr..tV/.ng<&...X...	.....T....*n..%K.....s....R.K.B...F$...k.....\p..6z?g=.D.Qhu.[>}...6s.@N....5..p..B.s@.Q.......cb....t.f..-....%:x.
.=.......O.....A?...5...L..IhR.4o.E.....KQ.|...W.....q.K;..i....P.8..^bSS&....(..-..@(-.w[.B......&...#........v..ek....ve.../.M....+._.............;...-.........'...^..H....4............w%.4....[....$..\$.....-.....\.J.?.
15:40:26.251903 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [.], ack 5758, win 504, options [nop,nop,TS val 3236530186 ecr 1892736], length 0
E..4..@.@...

.C.e.[....4:...........3.....
...
....
15:40:29.946085 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [P.], seq 25:50, ack 30, win 1540, options [nop,nop,TS val 1893844 ecr 1594323331], length 25
E..M.^@.@. ..Rp.

.C....w].E5p......a......
...._.q........Tyr..?Xr....1.....
15:40:29.946288 IP programming-lab-25.35980 > lb-140-82-112-25-iad.github.com.https: Flags [P.], seq 30:59, ack 50, win 595, options [nop,nop,TS val 1594383330 ecr 1893844], length 29
E..Q8.@.@...

.C.Rp.....5p..w].^...S.......
_.[...........+........_d$..a..m.....
15:40:29.946404 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [.], ack 59, win 1540, options [nop,nop,TS val 1893845 ecr 1594383330], length 0
E..4._@.@. ..Rp.

.C....w].^5p......I......
...._.[.
15:40:36.506018 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [P.], seq 26:52, ack 31, win 1540, options [nop,nop,TS val 1895812 ecr 2765674526], length 26
E..N.u@.@.N{.Rp.

.C.....[....{.....3......
.............<................:...
15:40:36.506217 IP programming-lab-25.43950 > lb-140-82-112-26-iad.github.com.https: Flags [P.], seq 31:61, ack 52, win 595, options [nop,nop,TS val 2765734526 ecr 1895812], length 30
E..R.=@.@...

.C.Rp.......{..[.....S.......
...~..........d..."W.Nt1...........`..
15:40:36.506430 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [.], ack 61, win 1540, options [nop,nop,TS val 1895813 ecr 2765734526], length 0
E..4.v@.@.N..Rp.

.C.....[....|.....*e.....
.......~
15:40:46.034366 IP 93.243.107.34.bc.googleusercontent.com.https > programming-lab-25.41984: Flags [P.], seq 233592325:233592349, ack 4005198856, win 1540, options [nop,nop,TS val 1898671 ecr 3726569833], length 24
E..L.w@.@.P."k.]

.C......V...|.....B......
.......i....."...}+.sg&.........
15:40:46.034410 IP programming-lab-25.41984 > 93.243.107.34.bc.googleusercontent.com.https: Flags [.], ack 24, win 527, options [nop,nop,TS val 3726869792 ecr 1898671], length 0
E..4..@.@.a.

.C"k.]......|...V.....!<.....
.#. ....
15:40:46.034566 IP programming-lab-25.41984 > 93.243.107.34.bc.googleusercontent.com.https: Flags [P.], seq 1:29, ack 24, win 527, options [nop,nop,TS val 3726869792 ecr 1898671], length 28
E..P..@.@.a.

.C"k.]......|...V.....!X.....
.#. .........W?}.Ni.
..#..e......JGM
15:40:46.034776 IP 93.243.107.34.bc.googleusercontent.com.https > programming-lab-25.41984: Flags [.], ack 29, win 1540, options [nop,nop,TS val 1898671 ecr 3726869792], length 0
E..4.x@.@.P6"k.]

.C......V...|$....~......
.....#. 
15:40:53.905937 IP programming-lab-25.34922 > 185.125.190.100.http: Flags [S], seq 3612658233, win 64240, options [mss 1460,sackOK,TS val 2749143034 ecr 0,nop,wscale 7], length 0
E..<n.@.@.I.

.C.}.d.j.P.T.9.........].........
............
15:40:53.906388 IP 185.125.190.100.http > programming-lab-25.34922: Flags [S.], seq 1959595162, ack 3612658234, win 32768, options [mss 1400,sackOK,TS val 1901033 ecr 2749143034,nop,wscale 5], length 0
E..<..@.@....}.d

.C.P.jt....T.:....[p.....x...
............
15:40:53.906423 IP programming-lab-25.34922 > 185.125.190.100.http: Flags [.], ack 1, win 502, options [nop,nop,TS val 2749143035 ecr 1901033], length 0
E..4n.@.@.I.

.C.}.d.j.P.T.:t........U.....
........
15:40:53.906574 IP programming-lab-25.34922 > 185.125.190.100.http: Flags [P.], seq 1:88, ack 1, win 502, options [nop,nop,TS val 2749143035 ecr 1901033], length 87: HTTP: GET / HTTP/1.1
E...n.@.@.I0

.C.}.d.j.P.T.:t..............
........GET / HTTP/1.1
Host: connectivity-check.ubuntu.com
Accept: */*
Connection: close


15:40:53.906787 IP 185.125.190.100.http > programming-lab-25.34922: Flags [.], ack 88, win 1024, options [nop,nop,TS val 1901033 ecr 2749143035], length 0
E..4.r@.@..#.}.d

.C.P.jt....T.............
........
15:40:54.233949 IP 185.125.190.100.http > programming-lab-25.34922: Flags [P.], seq 1:115, ack 88, win 1024, options [nop,nop,TS val 1901131 ecr 2749143035], length 114: HTTP: HTTP/1.1 204 No Content
E....s@.@....}.d

.C.P.jt....T.............
...K....HTTP/1.1 204 No Content
server: nginx/1.18.0 (Ubuntu)
date: Wed, 08 Jul 2026 10:10:54 GMT
connection: close


15:40:54.233984 IP programming-lab-25.34922 > 185.125.190.100.http: Flags [.], ack 115, win 502, options [nop,nop,TS val 2749143362 ecr 1901131], length 0
E..4n.@.@.I.

.C.}.d.j.P.T..t........U.....
...B...K
15:40:54.233997 IP 185.125.190.100.http > programming-lab-25.34922: Flags [F.], seq 115, ack 88, win 1024, options [nop,nop,TS val 1901131 ecr 2749143035], length 0
E..4.t@.@..!.}.d

.C.P.jt....T.............
...K....
15:40:54.234176 IP programming-lab-25.34922 > 185.125.190.100.http: Flags [F.], seq 88, ack 116, win 502, options [nop,nop,TS val 2749143363 ecr 1901131], length 0
E..4n.@.@.I.

.C.}.d.j.P.T..t........U.....
...C...K
15:40:54.234422 IP 185.125.190.100.http > programming-lab-25.34922: Flags [.], ack 89, win 1024, options [nop,nop,TS val 1901131 ecr 2749143363], length 0
E..4.u@.@.. .}.d

.C.P.jt....T.............
...K...C
15:41:26.805521 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 3333:3372, ack 5758, win 520, options [nop,nop,TS val 3236590740 ecr 1892736], length 39
E..[..@.@...

.C.e.[....4:...........Z.....
..t........."[8...f.#h..-.=.\-..._.!.N...qT0%..
15:41:26.805562 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [P.], seq 2559:2598, ack 1619, win 516, options [nop,nop,TS val 3236590740 ecr 1892634], length 39
E..[..@.@...

.C.e.[....X..~e........Z.....
..t........."...j..@..ZP..d...c.-..
.`.(u.T.@..
15:41:26.805716 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 3372, win 1540, options [nop,nop,TS val 1910902 ecr 3236590740], length 0
E..4	.@.@....e.[

.C........4:.3...........
..(v..t.
15:41:26.805737 IP 151.101.1.91.https > programming-lab-25.37128: Flags [.], ack 2598, win 1540, options [nop,nop,TS val 1910902 ecr 3236590740], length 0
E..4.\@.@..Z.e.[

.C....e...X..............
..(v..t.
15:41:26.833559 IP 151.101.1.91.https > programming-lab-25.37140: Flags [P.], seq 5758:5797, ack 3372, win 1540, options [nop,nop,TS val 1910911 ecr 3236590740], length 39
E..[	.@.@....e.[

.C........4:.3.....N.....
..(...t....."6X..l....x2.{....H..'e.........u..
15:41:26.836478 IP 151.101.1.91.https > programming-lab-25.37128: Flags [P.], seq 1619:1658, ack 2598, win 1540, options [nop,nop,TS val 1910911 ecr 3236590740], length 39
E..[.]@.@..2.e.[

.C....e...X.......-......
..(...t....."z...h.OV...E.2...2..k.P&.K....'...
15:41:26.875102 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [.], ack 5797, win 520, options [nop,nop,TS val 3236590810 ecr 1910911], length 0
E..4..@.@...

.C.e.[....4:.3...7.....3.....
..t...(.
15:41:26.877096 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [.], ack 1658, win 516, options [nop,nop,TS val 3236590812 ecr 1910911], length 0
E..4..@.@...

.C.e.[....X...e........3.....
..t...(.
15:41:29.946890 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [P.], seq 50:75, ack 59, win 1540, options [nop,nop,TS val 1911844 ecr 1594383330], length 25
E..M.`@.@. ..Rp.

.C....w].^5p.............
..,$_.[..........)..E`....cuN[y..
15:41:29.947160 IP programming-lab-25.35980 > lb-140-82-112-25-iad.github.com.https: Flags [P.], seq 59:88, ack 75, win 595, options [nop,nop,TS val 1594443331 ecr 1911844], length 29
E..Q8.@.@...

.C.Rp.....5p..w].w...S.......
_	FC..,$.....P'g......6U....c".N....m
15:41:29.947290 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [.], ack 88, win 1540, options [nop,nop,TS val 1911845 ecr 1594443331], length 0
E..4.a@.@. ..Rp.

.C....w].w5p.:...........
..,%_	FC
15:41:36.505826 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [P.], seq 52:78, ack 61, win 1540, options [nop,nop,TS val 1913812 ecr 2765734526], length 26
E..N.w@.@.Ny.Rp.

.C.....[....|............
..3....~.......FJ>...ag..'....o..]
15:41:36.506049 IP programming-lab-25.43950 > lb-140-82-112-26-iad.github.com.https: Flags [P.], seq 61:91, ack 78, win 595, options [nop,nop,TS val 2765794526 ecr 1913812], length 30
E..R.>@.@...

.C.Rp.......|..[.....S.......
......3......3..J.4.D..
..r.PFm.%T....
15:41:36.506182 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [.], ack 91, win 1540, options [nop,nop,TS val 1913812 ecr 2765794526], length 0
E..4.x@.@.N..Rp.

.C.....[....|#.....|.....
..3.....
15:42:25.845939 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 3372:3411, ack 5797, win 520, options [nop,nop,TS val 3236649780 ecr 1910911], length 39
E..[..@.@...

.C.e.[....4:.3...7.....Z.....
..[4..(....."...	.J.&...qyaDca............m...*
15:42:25.845980 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [P.], seq 2598:2637, ack 1658, win 516, options [nop,nop,TS val 3236649780 ecr 1910911], length 39
E..[..@.@...

.C.e.[....X...e........Z.....
..[4..(....."./X"L....=...!..b.)c(	....'\W.`...
15:42:25.874078 IP 151.101.1.91.https > programming-lab-25.37140: Flags [P.], seq 5797:5836, ack 3411, win 1540, options [nop,nop,TS val 1928622 ecr 3236649780], length 39
E..[	.@.@....e.[

.C.......74:.Z....`......
..m...[4...."P||...P.95.{\4.......A..|s6b._T.s[
15:42:25.874112 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [.], ack 5836, win 520, options [nop,nop,TS val 3236649809 ecr 1928622], length 0
E..4..@.@...

.C.e.[....4:.Z...^.....3.....
..[Q..m.
15:42:25.879000 IP 151.101.1.91.https > programming-lab-25.37128: Flags [P.], seq 1658:1697, ack 2637, win 1540, options [nop,nop,TS val 1928624 ecr 3236649780], length 39
E..[.^@.@..1.e.[

.C....e...X..............
..m...[4...."0a.[..l.........)R.N..6.....8	sGnx
15:42:25.879033 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [.], ack 1697, win 516, options [nop,nop,TS val 3236649814 ecr 1928624], length 0
E..4..@.@...

.C.e.[....X...e........3.....
..[V..m.
15:42:29.946611 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [P.], seq 75:100, ack 88, win 1540, options [nop,nop,TS val 1929844 ecr 1594443331], length 25
E..M.b@.@. ..Rp.

.C....w].w5p.:....6......
..rt_	FC......G.F.<.d%....5Q../.:
15:42:29.946852 IP programming-lab-25.35980 > lb-140-82-112-25-iad.github.com.https: Flags [P.], seq 88:117, ack 100, win 595, options [nop,nop,TS val 1594503330 ecr 1929844], length 29
E..Q8.@.@...

.C.Rp.....5p.:w].....S.......
_
0...rt......2..	D.;......ut.~....~.
15:42:29.946980 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [.], ack 117, win 1540, options [nop,nop,TS val 1929844 ecr 1594503330], length 0
E..4.c@.@. ..Rp.

.C....w]..5p.W...........
..rt_
0.
15:42:36.505664 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [P.], seq 78:104, ack 91, win 1540, options [nop,nop,TS val 1931812 ecr 2765794526], length 26
E..N.y@.@.Nw.Rp.

.C.....[....|#....z|.....
..z$...........SUN...j..{X....-/j.
15:42:36.505863 IP programming-lab-25.43950 > lb-140-82-112-26-iad.github.com.https: Flags [P.], seq 91:121, ack 104, win 595, options [nop,nop,TS val 2765854525 ecr 1931812], length 30
E..R.?@.@...

.C.Rp.......|#.[.....S.......
...=..z$........7./g.x.....K.%K(..-.#.
15:42:36.506010 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [.], ack 121, win 1540, options [nop,nop,TS val 1931812 ecr 2765854525], length 0
E..4.z@.@.N..Rp.

.C.....[....|A...........
..z$...=
15:43:08.291377 IP 93.243.107.34.bc.googleusercontent.com.https > programming-lab-25.45752: Flags [P.], seq 3638095541:3638095565, ack 953748331, win 1540, options [nop,nop,TS val 1941347 ecr 3726711782], length 24
E..L..@.@..."k.]

.C........8..k....`......
...c.!.......>.j.2....:Td.9S=$..
15:43:08.291620 IP programming-lab-25.45752 > 93.243.107.34.bc.googleusercontent.com.https: Flags [P.], seq 1:29, ack 24, win 527, options [nop,nop,TS val 3727012049 ecr 1941347], length 28
E..P..@.@...

.C"k.]....8..k........!X.....
.%.....c...........v..-%yB.s.X......
15:43:08.291754 IP 93.243.107.34.bc.googleusercontent.com.https > programming-lab-25.45752: Flags [.], ack 29, win 1540, options [nop,nop,TS val 1941348 ecr 3727012049], length 0
E..4..@.@..."k.]

.C........8.......`......
...d.%..
15:43:16.850291 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 3411:3450, ack 5836, win 520, options [nop,nop,TS val 3236700785 ecr 1928622], length 39
E..[..@.@...

.C.e.[....4:.Z...^.....Z.....
.."q..m....."%.......".k.T.P..!.2kl.77...\.;.G.
15:43:16.850336 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [P.], seq 2637:2676, ack 1697, win 516, options [nop,nop,TS val 3236700785 ecr 1928624], length 39
E..[..@.@...

.C.e.[....X...e........Z.....
.."q..m....."...D..S............a.....3.V..)...
15:43:16.850499 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [P.], seq 3450:3474, ack 5836, win 520, options [nop,nop,TS val 3236700785 ecr 1928622], length 24
E..L..@.@...

.C.e.[....4:.....^.....K.....
.."q..m......q.G>..M.M.Y/...a@..
15:43:16.850514 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [F.], seq 3474, ack 5836, win 520, options [nop,nop,TS val 3236700785 ecr 1928622], length 0
E..4..@.@...

.C.e.[....4:.....^.....3.....
.."q..m.
15:43:16.850672 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [P.], seq 2676:2700, ack 1697, win 516, options [nop,nop,TS val 3236700785 ecr 1928624], length 24
E..L..@.@...

.C.e.[....X...e........K.....
.."q..m......%E.K.....0.tBv.....
15:43:16.850679 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [F.], seq 2700, ack 1697, win 516, options [nop,nop,TS val 3236700785 ecr 1928624], length 0
E..4..@.@...

.C.e.[....X...e........3.....
.."q..m.
15:43:16.851991 IP 151.101.1.91.https > programming-lab-25.37128: Flags [.], ack 2701, win 1540, options [nop,nop,TS val 1943915 ecr 3236700785], length 0
E..4._@.@..W.e.[

.C....e...X........6.....
...k.."q
15:43:16.852044 IP 151.101.1.91.https > programming-lab-25.37140: Flags [.], ack 3475, win 1540, options [nop,nop,TS val 1943915 ecr 3236700785], length 0
E..4	.@.@....e.[

.C.......^4:.............
...k.."q
15:43:16.880403 IP 151.101.1.91.https > programming-lab-25.37140: Flags [P.], seq 5836:5860, ack 3475, win 1540, options [nop,nop,TS val 1943924 ecr 3236700785], length 24
E..L	.@.@....e.[

.C.......^4:.............
...t.."q.......V..;.W..?`...`...
15:43:16.880434 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [R], seq 876276890, win 0, length 0
E..(..@.@...

.C.e.[....4:......P...X/..
15:43:16.880453 IP 151.101.1.91.https > programming-lab-25.37140: Flags [F.], seq 5860, ack 3475, win 1540, options [nop,nop,TS val 1943924 ecr 3236700785], length 0
E..4	.@.@..
.e.[

.C.......v4:.............
...t.."q
15:43:16.880457 IP programming-lab-25.37140 > 151.101.1.91.https: Flags [R], seq 876276890, win 0, length 0
E..(..@.@...

.C.e.[....4:......P...X/..
15:43:16.883206 IP 151.101.1.91.https > programming-lab-25.37128: Flags [P.], seq 1697:1721, ack 2701, win 1540, options [nop,nop,TS val 1943925 ecr 3236700785], length 24
E..L.`@.@..>.e.[

.C....e...X..............
...u.."q.....f....$$...JU.<{d...
15:43:16.883236 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [R], seq 1493100300, win 0, length 0
E..(..@.@...

.C.e.[....X.......P...9...
15:43:16.883258 IP 151.101.1.91.https > programming-lab-25.37128: Flags [F.], seq 1721, ack 2701, win 1540, options [nop,nop,TS val 1943925 ecr 3236700785], length 0
E..4.a@.@..U.e.[

.C....e...X..............
...u.."q
15:43:16.883262 IP programming-lab-25.37128 > 151.101.1.91.https: Flags [R], seq 1493100300, win 0, length 0
E..(..@.@...

.C.e.[....X.......P...9...
15:43:29.946951 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [P.], seq 100:125, ack 117, win 1540, options [nop,nop,TS val 1947844 ecr 1594503330], length 25
E..M.d@.@. ..Rp.

.C....w]..5p.W....>>.....
...._
0......?`K.m..Vq......._...
15:43:29.947195 IP programming-lab-25.35980 > lb-140-82-112-25-iad.github.com.https: Flags [P.], seq 117:146, ack 125, win 595, options [nop,nop,TS val 1594563331 ecr 1947844], length 29
E..Q8.@.@...

.C.Rp.....5p.Ww].....S.......
_............k...G"........u.P'...-,q
15:43:29.947320 IP lb-140-82-112-25-iad.github.com.https > programming-lab-25.35980: Flags [.], ack 146, win 1540, options [nop,nop,TS val 1947844 ecr 1594563331], length 0
E..4.e@.@. ..Rp.

.C....w]..5p.t...........
...._...
15:43:36.507078 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [P.], seq 104:130, ack 121, win 1540, options [nop,nop,TS val 1949812 ecr 2765854525], length 26
E..N.{@.@.Nu.Rp.

.C.....[....|A.....4.....
...t...=.......B..CTF..H......\..t
15:43:36.507280 IP programming-lab-25.43950 > lb-140-82-112-26-iad.github.com.https: Flags [P.], seq 121:151, ack 130, win 595, options [nop,nop,TS val 2765914527 ecr 1949812], length 30
E..R.@@.@...

.C.Rp.......|A.[.....S.......
.......t.......K..."=..$9......:.a.IK.
15:43:36.507425 IP lb-140-82-112-26-iad.github.com.https > programming-lab-25.43950: Flags [.], ack 151, win 1540, options [nop,nop,TS val 1949812 ecr 2765914527], length 0
E..4.|@.@.N..Rp.

.C.....[....|_...........
...t....
^C
118 packets captured
118 packets received by filter
0 packets dropped by kernel

