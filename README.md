
<h1>Campus Network Design 🌐📡</h1>

<h2>My Role 👨‍💻</h2>
<p><strong>Responsible for the complete network infrastructure life-cycle of Building 3: from physical structured cabling design to logical topology, routing protocols, and service configuration (DHCP, VoIP, NAT, ACLs).</strong></p>
<p>📄 <strong>Project Documentation:</strong> Building 3 Specs - <a href="./Sprint1/1240588/README.md"> Sprint 1</a>; <a href="./Sprint2/1240588/README.md">Sprint 2</a>; <a href="./Sprint3/1240588/README.md">Sprint 3</a></p>

Description

This is a comprehensive network engineering project developed within the scope of **Computer Networks (RCOMP)** at **ISEP** (2024-2025). The goal was to design a scalable, high-performance campus network connecting multiple buildings to a central backbone and an ISP.`</p>`

<p>The project simulates a real-world scenario, requiring a bottom-up approach: starting with the physical placement of racks, copper cabling, and optical fiber (Structured Cabling), moving to Layer 2 switching (VLANs), and finally implementing Layer 3 routing (OSPF) and essential network services (DNS, HTTP, VoIP) in a simulated environment using <strong>Cisco Packet Tracer</strong>.</p>
<br />

<h2>Technologies Stack 🛠️</h2>
<ul>
<li><strong>Simulation:</strong> Cisco Packet Tracer 🖥️</li>
<li><strong>OS:</strong> Cisco IOS (Switching & Routing)</li>
<li><strong>Protocols:</strong> OSPF (Dynamic Routing), DHCPv4, NAT (Inside/Outside), DNS, HTTP</li>
<li><strong>Security:</strong> Access Control Lists (ACLs), DMZ isolation</li>
<li><strong>Telephony:</strong> VoIP (Cisco IP Phones & Call Manager)</li>
</ul>

<h2>Key Features 🚀</h2>

<h3>🏗️ Physical Infrastructure (Sprint 1)</h3>
<ul>
<li><strong>Structured Cabling:</strong> Designed precise floor plans for Building 3 (Ground & 1st Floor), calculating cable runs for 140+ outlets and Access Points.</li>
<li><strong>Rack Management:</strong> Planned Main (MCC), Intermediate (ICC), and Horizontal Cross-Connects (HCC) locations for optimal coverage.</li>
<li><strong>Inventory Specs:</strong> Defined equipment requirements including Patch Panels, Switches, and Optical Fiber backbones.</li>
</ul>

<h3>⚙️ Logical Topology (Sprint 2)</h3>
<ul>
<li><strong>VLAN Segmentation:</strong> Implemented dedicated VLANs for <strong>WiFi</strong> (VLAN 404), <strong>VoIP</strong> (VLAN 405), <strong>Floor Data</strong> (VLAN 406/407), and <strong>DMZ</strong> (VLAN 408).</li>
<li><strong>IP Addressing:</strong> Calculated IPv4 subnets (VLSM) to efficiently allocate addresses across end-user devices and infrastructure.</li>
<li><strong>Switching:</strong> Configured Trunk and Access ports to ensure proper traffic isolation and flow.</li>
</ul>

<h3>🔧 Network Services & Security (Sprint 3)</h3>
<ul>
<li><strong>Dynamic Routing:</strong> Configured <strong>OSPF Area 0 & 3</strong> to enable seamless communication between Building 3 and the Campus Backbone.</li>
<li><strong>Core Services:</strong> Deployed <strong>DHCP Pools</strong> for dynamic IP assignment and <strong>VoIP Service</strong> (Call Manager) for internal telephony (extensions 3000-3035).</li>
<li><strong>Security & Access:</strong> Implemented <strong>Static NAT</strong> for public server access and robust <strong>ACLs</strong> to block spoofing and restrict traffic to the DMZ.</li>
<li><strong>Server Infrastructure:</strong> Set up internal HTTP and DNS servers to handle domain requests (`rcomp-24-25-dh-g5`).</li>
</ul>

<h2>Project Structure 📂</h2>
<ul>
<li><code>Sprint1/1240588/</code>: Physical design documents, floor plans (PNG), and cabling inventory.</li>
<li><code>Sprint2/1240588/</code>: Logical simulation files (`.pkt`) and VLAN configuration tables.</li>
<li><code>Sprint3/1240588/</code>: Final configuration scripts (routers/switches), ACL rules, and service setup guides.</li>
<li><code>Sprint3/1240588/Config_Files/</code>: Raw Cisco IOS running-config text files for Routers and Switches.</li>
</ul>

<h2>How to Run 🏃‍♂️</h2>

<h3>Prerequisites</h3>
<ul>
<li>Cisco Packet Tracer (Version 8.0 or higher)</li>
</ul>

<h3>Execution</h3>
<ol>
<li>Open <strong>Cisco Packet Tracer</strong>.</li>
<li>Navigate to <code>Sprint3/1240588/</code>.</li>
<li>Open the <code>building3.pkt</code> file to view the isolated building simulation or the main campus file to see the full topology.</li>
<li>Test connectivity by pinging between VLANs or making a VoIP call between devices.</li>
</ol>

<br />
<h2>Team 👨‍💻</h2>
<p><strong>1240586</strong> - Duarte Machado | <strong>1240588</strong> - Henrique Silva | <strong>1241705</strong> - Luís Cruz</p>
