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
