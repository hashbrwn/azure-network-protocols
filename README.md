<p align="center">
<img src="https://i.imgur.com/Ua7udoS.png" alt="Traffic Examination"/>
</p>

<h1>Network Security Groups (NSGs) and Inspecting Traffic Between Azure Virtual Machines</h1>
In this tutorial, we observe various network traffic to and from Azure Virtual Machines with Wireshark as well as experiment with Network Security Groups. <br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Various Command-Line Tools
- Various Network Protocols (SSH, RDP, DNS, HTTP/S, ICMP, DHCP)
- Wireshark (Protocol Analyzer)

<h2>Operating Systems Used </h2>

- Windows 10 (21H2)
- Ubuntu Server 20.04

<h2>High-Level Steps</h2>

- Create a Windows 10 VM and an Ubuntu VM in the same virtual network
- Observe ICMP (ping) traffic in Wireshark
- Block and re-allow ICMP with a Network Security Group
- Observe SSH, DHCP, DNS and RDP traffic

<h2>Actions and Observations</h2>

<h3>1. Create the virtual machines</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="Azure VMs"/>
</p>
<!-- SCREENSHOT TO ADD: the resource group showing both VMs in the same virtual network -->
<p>
In the Azure Portal, I created a resource group, a Windows 10 VM and an Ubuntu (Linux) VM. Both VMs use the same virtual network and subnet, so they can communicate privately.
</p>
<br />

<h3>2. Observe ICMP traffic</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="ICMP in Wireshark"/>
</p>
<!-- SCREENSHOT TO ADD: Wireshark filtered on icmp showing ping requests and replies -->
<p>
I connected to the Windows 10 VM with Remote Desktop, installed Wireshark and started a capture filtered for <b>ICMP</b>. When I pinged the Ubuntu VM's private IP address, the ping requests and replies appeared in Wireshark. I also pinged a public website (www.google.com) and watched that traffic too.
</p>
<br />

<h3>3. Configure a firewall (Network Security Group)</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="NSG blocking ICMP"/>
</p>
<!-- SCREENSHOT TO ADD: the NSG inbound rule denying ICMP, next to the pings timing out -->
<p>
I started a nonstop ping from Windows to Ubuntu, then added an inbound rule to the Ubuntu VM's Network Security Group that blocked ICMP. The pings started timing out and the replies disappeared from Wireshark. When I allowed ICMP again, the replies came back. This shows how an NSG acts as a firewall for a VM.
</p>
<br />

<h3>4. Observe SSH traffic</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="SSH in Wireshark"/>
</p>
<!-- SCREENSHOT TO ADD: the PowerShell SSH session plus Wireshark filtered on ssh -->
<p>
With Wireshark filtered for <b>SSH</b>, I connected from Windows to the Ubuntu VM with <code>ssh labuser@&lt;private IP&gt;</code> and ran a few commands. Every keystroke produced encrypted SSH traffic in the capture.
</p>
<br />

<h3>5. Observe DHCP and DNS traffic</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="DHCP and DNS in Wireshark"/>
</p>
<!-- SCREENSHOT TO ADD: Wireshark filtered on dhcp after ipconfig /renew, and on dns after nslookup -->
<p>
Filtering for <b>DHCP</b>, I ran <code>ipconfig /renew</code> and saw the VM request and receive an IP address. Filtering for <b>DNS</b>, I used <code>nslookup</code> to look up google.com and disney.com and watched the DNS queries and responses.
</p>
<br />

<h3>6. Observe RDP traffic</h3>
<p>
<img src="https://i.imgur.com/DJmEXEB.png" height="80%" width="80%" alt="RDP in Wireshark"/>
</p>
<!-- SCREENSHOT TO ADD: Wireshark filtered on tcp.port == 3389 -->
<p>
Filtering for RDP (<code>tcp.port == 3389</code>) showed a constant stream of traffic. Remote Desktop is a live video feed of the remote computer, so data flows nonstop, not only when I do something. Finally, I deleted the resource group to clean up and avoid extra Azure charges.
</p>
<br />
