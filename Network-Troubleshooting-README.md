# Enterprise Network Troubleshooting & VPN Remediation

**CompTIA A+ Core 2 | Hands-on challenge lab | December 13, 2026**

**Author:** Roberto Morales Jr.  
**Result:** 100% (reported after lab evaluation)

## Project overview

In a simulated enterprise environment, I collected network diagnostic evidence, corrected an HR workstation IPv4 configuration, and restored remote VPN connectivity. I used osTicket to claim incidents, communicate findings, and document resolutions.

## Environment and tools

- Windows workstations: ADMIN, HR and HOMEPC
- Domain controller providing DNS and DHCP; internal application server
- Client subnet: 10.1.24.0/24; server subnet: 10.1.16.0/24
- PowerShell, Windows Terminal, Network Connections, Certificate Import Wizard, Microsoft Edge and osTicket
- Simulated Internet; addresses and domains below belong to the training environment.

## Lab 1 — Perform network diagnostics

### 1. Identify local configuration

On ADMIN, I ran `ipconfig /all` to establish a baseline and identify the physical address, IPv4 address, subnet mask, gateway and DNS servers.

| Field | Observed value |
|---|---|
| MAC | 00-15-5D-01-66-65 |
| IPv4 | 10.1.24.101 |
| Subnet mask | 255.255.255.0 |
| Gateway | 10.1.24.254 |
| DHCP / IPv4 DNS | 10.1.16.1 |



![ADMIN network configuration](images/01-admin-ipconfig.png)

*ADMIN network configuration*


![DHCP and DNS details](images/02-admin-dns.png)

*DHCP and DNS details*


### 2. Save diagnostic output

I appended each command's output to `C:\setup\netdiag.txt` using `>>`, preserving previous results.

```powershell
ipconfig /all >> C:\setup\netdiag.txt
```


![Appending configuration output](images/03-output-redirection.png)

*Appending configuration output*


### 3. Test local and border router connectivity

```powershell
ping 10.1.24.254
ping gw.ad.structureality.com
```
Both tests returned four successful replies with 0% packet loss. The border router resolved to 10.1.128.253.


![Successful default gateway ping](images/04-gateway-ping.png)

*Successful default gateway ping*


![Successful border router ping](images/05-border-ping.png)

*Successful border router ping*


### 4. Trace network routes

```powershell
tracert 203.0.113.6
tracert www.515web.net
```
The first destination was reached in three hops; the second in four hops, resolving to 203.0.113.225.


![Three-hop route](images/06-trace-ip.png)

*Three-hop route*


![Four-hop route](images/07-trace-host.png)

*Four-hop route*


### 5. Verify DNS resolution

```powershell
nslookup www.structureality.com 8.8.8.8
nslookup -type=NS structureality.com 8.8.8.8
```
The simulated DNS resolver returned 203.0.113.1 for the website and ns.structureality.com as the name server (203.0.113.225). A non-authoritative response is not itself an error.


![Host address lookup](images/08-dns-host.png)

*Host address lookup*


![Name server lookup](images/09-dns-ns.png)

*Name server lookup*


### 6. Measure latency and packet loss

```powershell
pathping www.515web.net
```
After the statistics collection completed, the observed route showed 0% packet loss and 0–1 ms round-trip times in the simulation.


![Completed pathping statistics](images/10-pathping.png)

*Completed pathping statistics*


### 7. Verify the diagnostic report

The following commands were used to collect the complete report (run each once when recreating the lab):

```powershell
ipconfig /all >> C:\setup\netdiag.txt
ping 10.1.24.254 >> C:\setup\netdiag.txt
ping gw.ad.structureality.com >> C:\setup\netdiag.txt
tracert 203.0.113.6 >> C:\setup\netdiag.txt
tracert www.515web.net >> C:\setup\netdiag.txt
nslookup www.structureality.com 8.8.8.8 >> C:\setup\netdiag.txt
nslookup -type=NS structureality.com 8.8.8.8 >> C:\setup\netdiag.txt
pathping www.515web.net >> C:\setup\netdiag.txt
notepad C:\setup\netdiag.txt
```
I opened the file in Notepad and verified the collected output.


![Saved diagnostic report — config](images/11-report-config.png)

*Saved diagnostic report — config*


![Saved diagnostic report — pings](images/12-report-pings.png)

*Saved diagnostic report — pings*


![Saved diagnostic report — dns](images/13-report-dns.png)

*Saved diagnostic report — dns*


![Saved diagnostic report — latency](images/14-report-latency.png)

*Saved diagnostic report — latency*


## Lab 2 — HR workstation connectivity

**Ticket #701634 | User: Rene | Priority: Normal**

### 1. Identify the problem and claim the ticket

The user reported slow connectivity and websites failing to load. I claimed the incident in osTicket.


![HR incident assigned to technician](images/15-hr-ticket.png)

*HR incident assigned to technician*


### 2. Establish a theory and inspect the configuration

I ran `ipconfig /all` on HR. DHCP was disabled and the workstation used a static address. Comparing its settings against ADMIN revealed an incorrect subnet mask and default gateway.


![Incorrect static IPv4 configuration](images/16-hr-ipconfig-before.png)

*Incorrect static IPv4 configuration*


### 3. Test the theory

```powershell
ping dc.ad.structureality.com
ping -4 dc.ad.structureality.com
ping 10.1.24.254
```
IPv6 reached the domain controller, but forced IPv4 returned Destination host unreachable. The correct local gateway responded. The unreachable messages were not successful echo replies, even though Windows counted received ICMP messages.


![Successful IPv6 test](images/17-hr-ipv6.png)

*Successful IPv6 test*


![Failed IPv4 test](images/18-hr-ipv4-failure.png)

*Failed IPv4 test*


![Reachable local gateway](images/19-hr-gateway.png)

*Reachable local gateway*


### 4. Implement the solution

I opened Settings > Network & Internet > Change adapter options > Ethernet Properties > Internet Protocol Version 4 (TCP/IPv4) > Properties.

| Setting | Before | After |
|---|---|---|
| IPv4 | 10.1.24.200 | 10.1.24.200 |
| Subnet mask | 255.255.0.0 | 255.255.255.0 |
| Default gateway | 10.1.16.1 | 10.1.24.254 |
| DNS | 10.1.16.1 | 10.1.16.1 |

The incorrect /16 mask made the remote server subnet appear local; the gateway also pointed to the domain controller instead of the client router. I retained the static IP and DNS configuration.


![Original IPv4 settings](images/20-hr-settings-before.png)

*Original IPv4 settings*


![Corrected IPv4 settings](images/21-hr-settings-after.png)

*Corrected IPv4 settings*


### 5. Verify functionality

I reran `ipconfig /all` and `ping -4 dc.ad.structureality.com`. The corrected settings were present and IPv4 returned four successful replies with 0% loss. I opened both the internal user portal and simulated external website.


![Corrected configuration confirmed](images/22-hr-ipconfig-after.png)

*Corrected configuration confirmed*


![Successful IPv4 connectivity](images/23-hr-ipv4-success.png)

*Successful IPv4 connectivity*


![Internal portal accessible](images/24-hr-internal-site.png)

*Internal portal accessible*


![External website accessible](images/25-hr-external-site.png)

*External website accessible*


### 6. Document the resolution

I prepared a user-facing response describing the incorrect mask and gateway, the changes made, and successful connectivity tests. The lab was subsequently completed successfully.


![HR ticket resolution response draft](images/26-hr-ticket-response.png)

*HR ticket resolution response draft*


## Lab 3 — Remote VPN connectivity

**Ticket #605108 | User: Sam | Priority: Normal**

### 1. Claim and reproduce the incident

HOMEPC had Internet access but could not establish its VPN connection. I claimed the ticket and reproduced the L2TP/IPsec security negotiation error.


![VPN incident assigned](images/27-vpn-ticket.png)

*VPN incident assigned*


![Original VPN security negotiation error](images/28-vpn-original-error.png)

*Original VPN security negotiation error*


### 2. Inspect VPN configuration

The configured server was vpn.structureality.com, using L2TP/IPsec with certificate and username/password sign-in. I investigated certificate trust and protocol compatibility.


![Original VPN configuration](images/29-vpn-original-config.png)

*Original VPN configuration*


### 3. Inspect the enterprise root certificate

The simulated remote staff page identified the Enterprise Root Certificate as a requirement for computers not previously connected to the office network. I downloaded the designated lab certificate and inspected it. Windows reported that the root CA was not trusted.


![Remote staff certificate instructions](images/30-vpn-staff-page.png)

*Remote staff certificate instructions*


![Untrusted enterprise root CA](images/31-vpn-untrusted-ca.png)

*Untrusted enterprise root CA*


### 4. Install the designated lab certificate

I selected Install Certificate > Local Machine, approved the UAC prompt, selected Place all certificates in the following store, browsed to Trusted Root Certification Authorities, and completed the import. The import succeeded (confirmed during the lab).

**Security note:** In production, verify a root certificate's fingerprint and provenance with authorized IT personnel before trusting it. Do not install arbitrary root certificates from HTTP websites. This action was performed only in the simulated lab.


![Certificate import location selection](images/32-vpn-local-machine.png)

*Certificate import location selection*


![Trusted Root Certification Authorities selected](images/33-vpn-root-store.png)

*Trusted Root Certification Authorities selected*


### 5. Retest and isolate protocol compatibility

Installing the root CA alone did not resolve the original error. I tested SSTP and IKEv2, then selected Automatic in the VPN type dropdown, preserving the server and sign-in configuration.

| Test | Result |
|---|---|
| L2TP/IPsec after certificate import | Security negotiation failed |
| SSTP | Connection refused |
| IKEv2 | Connection refused |
| Automatic | Connected |


![L2TP failure after certificate import](images/34-vpn-l2tp-retest.png)

*L2TP failure after certificate import*


![Available VPN protocols](images/35-vpn-protocol-options.png)

*Available VPN protocols*


![SSTP connection refused](images/36-vpn-sstp-failure.png)

*SSTP connection refused*


![IKEv2 connection refused](images/37-vpn-ikev2-failure.png)

*IKEv2 connection refused*


![Successful VPN connection](images/38-vpn-connected.png)

*Successful VPN connection*


### 6. Verify and resolve

I confirmed access to internal websites from HOMEPC while the VPN was connected, posted the ticket reply, marked the incident resolved and submitted the lab. These final actions and the 100% score were confirmed by me after completion; a final evaluation screenshot was not captured in the supplied evidence.

The working configuration was Automatic VPN selection with the enterprise root CA installed. The actual negotiated protocol and whether the certificate was essential to the successful connection were not independently established.


![Prepared VPN resolution response](images/39-vpn-ticket-response.png)

*Prepared VPN resolution response*


## Troubleshooting methodology

1. Identify the problem and gather evidence.
2. Establish a theory of probable cause.
3. Test the theory.
4. Plan the corrective action and consider impact.
5. Implement the solution or escalate when necessary.
6. Verify full functionality.
7. Document findings, actions and outcomes.

## Skills demonstrated

- TCP/IP, IPv4 subnetting, IPv6, DNS, DHCP and routing
- Windows command-line diagnostics and output redirection
- Static network configuration and validation
- VPN protocol troubleshooting and certificate trust management
- Incident ownership, user communication and ticket documentation

## Lessons learned

A working IPv6 connection does not guarantee IPv4 connectivity. Compare configuration against a known-good baseline before making changes. A successful certificate import does not prove that a VPN problem is fixed. Test each change, verify application access, and document only what the evidence supports. In production, confirm the approved VPN protocol rather than relying on trial and error.

## Final result

All three assignments were completed and the final lab score was reported as **100%**. This project documents a training simulation, not a production incident. Screenshots containing lab passwords or guided answer instructions were excluded.
