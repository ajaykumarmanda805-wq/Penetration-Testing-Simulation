Penetration Testing Simulation

VirtualWorks Internship – Task 4

1. Introduction

Penetration testing is an authorized security testing process used to identify vulnerabilities in computer systems, applications and networks.

The purpose of this task is to understand system weaknesses through a controlled penetration testing simulation.

2. Lab Environment

The following tools can be used:

- Kali Linux: Operating system for cybersecurity testing.
- Oracle VirtualBox: Virtualization software.
- Metasploitable 2: An intentionally vulnerable virtual machine.
- Nmap: Network scanning and discovery tool.

3. Penetration Testing Methodology

Step 1: Lab Setup

Install Kali Linux and Metasploitable 2 as separate virtual machines using VirtualBox.

Configure both machines on an isolated host-only network.

Step 2: Reconnaissance

Reconnaissance involves gathering information about the target machine.

Example command:

nmap -sn 192.168.56.0/24

This identifies active hosts on the authorized lab network.

Step 3: Port Scanning

Use Nmap to identify open ports and running services.

Example:

nmap -sV TARGET_IP

This command identifies open ports and service versions.

Step 4: Vulnerability Identification

Analyze the discovered services and check for known security weaknesses.

Common weaknesses include:

- Outdated software.
- Weak passwords.
- Unnecessary open ports.
- Misconfigured services.

Step 5: Basic Exploitation

In a controlled lab environment, security professionals can use approved testing tools to understand how known vulnerabilities may be exploited.

All testing must remain inside the isolated lab and must be authorized.

Step 6: Reporting

Document the findings, including:

- Identified open ports.
- Running services.
- Potential vulnerabilities.
- Possible security impacts.
- Recommended solutions.

4. Security Recommendations

- Update operating systems and applications.
- Use strong passwords.
- Close unnecessary ports.
- Configure firewalls.
- Disable unused services.
- Monitor system activity regularly.

5. Importance of Controlled Penetration Testing

A controlled lab allows students to understand vulnerabilities without damaging real systems or affecting other users.

It provides a safe environment to learn ethical hacking techniques.

6. Conclusion

Penetration testing helps identify security weaknesses before malicious attackers exploit them. Using Kali Linux, VirtualBox, Metasploitable 2 and Nmap provides a practical way to understand reconnaissance, scanning, vulnerability identification and security reporting.

7. Learning Outcomes

Through this task, I learned the basic penetration testing methodology, network scanning, vulnerability identification and the importance of conducting security tests in an authorized environment.