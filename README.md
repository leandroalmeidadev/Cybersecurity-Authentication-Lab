Cybersecurity Authentication Lab

A practical cybersecurity lab focused on authentication weaknesses, credential testing, service enumeration, and security analysis using Kali Linux, Metasploitable 2, DVWA, and Medusa.

Disclaimer: This project was conducted exclusively in an isolated, intentionally vulnerable virtual environment for educational purposes. The techniques demonstrated must only be used in systems for which explicit authorization has been granted.

Project Overview

The goal of this project was to understand how weak authentication mechanisms and exposed services can be identified and tested in a controlled environment.

The practical exercises covered three scenarios:

* FTP authentication testing using Medusa.
* HTTP authentication testing against DVWA.
* SMB user enumeration, password spraying, and share enumeration.

The project also documents the validation of the lab environment and the analysis of security risks and defensive measures.

Lab Architecture

The environment consisted of two virtual machines connected through a Host-Only network in VirtualBox.

Component	Description
Attacking machine	Kali Linux
Target machine	Metasploitable 2
Web application	Damn Vulnerable Web Application (DVWA)
Main testing tool	Medusa
Network configuration	Host-Only
Target IP	192.168.56.101

Network validation

The target machine’s network configuration was checked, followed by a connectivity test from Kali Linux.

Tools Used

* Kali Linux: Security testing environment.
* Metasploitable 2: Intentionally vulnerable target machine.
* Medusa: Authentication testing tool.
* Nmap: Network and service enumeration.
* DVWA: Vulnerable web application for security testing.
* smbclient: SMB share enumeration and access validation.
* VirtualBox: Virtual machine management and network isolation.

Methodology and Practical Tests

1. Service Enumeration

Nmap was used to identify exposed services and their reported versions on the target machine.

The scan identified the following services:

Port	Service	Reported version
21/tcp	FTP	vsftpd 2.3.4
22/tcp	SSH	OpenSSH 4.7p1
80/tcp	HTTP	Apache httpd 2.2.8
139/tcp	NetBIOS-SSN	Samba
445/tcp	SMB	Samba

This information helped define the authentication testing scenarios.

2. FTP Authentication Testing

Medusa was used to test combinations of usernames and passwords against the FTP service.

The test identified a successful authentication for the msfadmin account.

The result was subsequently validated by establishing an FTP session with the target machine.

Observed result: FTP authentication succeeded in the controlled lab environment.

3. DVWA HTTP Authentication Testing

The DVWA login page was inspected using the browser’s developer tools to understand the HTTP request and the form parameters submitted during authentication.

Medusa was then used to perform automated authentication testing against the login endpoint.

The tool reported multiple combinations as successful. These results should be interpreted cautiously because automated HTTP authentication testing depends on correctly identifying the application’s success and failure responses.

A separate browser capture confirms an authenticated session in DVWA under the admin account.

Observed result: Access to the DVWA panel was successfully validated. The exact credential responsible for that browser session is not established by the screenshot alone.

4. SMB User Enumeration and Password Spraying

The SMB scenario involved identifying available user accounts and testing credentials in the controlled environment.

Medusa reported a successful authentication for the msfadmin account, including access to the ADMIN$ share.

The result was followed by an SMB share enumeration using smbclient.

Observed result: SMB authentication was successful, and the target’s available shares were enumerated.

Security Analysis

The exercises demonstrate why exposed services and weak authentication practices can increase the attack surface of a system.

Area	Security concern	Recommended mitigation
FTP	Weak credentials and insecure legacy service configurations	Prefer SFTP or FTPS, disable anonymous access, and enforce strong authentication
Web authentication	Weak passwords and insufficient authentication protections	Enforce strong passwords, rate limiting, account lockout policies, and MFA
SMB	Weak credentials and excessive share permissions	Restrict SMB exposure, enforce strong authentication, and apply least privilege
Service exposure	Unnecessary or outdated network services	Disable unused services and keep software updated

Defensive Recommendations

* Use unique and strong passwords for every account.
* Enable multi-factor authentication wherever possible.
* Apply rate limiting and monitoring to authentication endpoints.
* Restrict access to network services based on business requirements.
* Disable outdated protocols and unnecessary services.
* Review SMB share permissions and apply the principle of least privilege.
* Monitor authentication failures and suspicious login patterns.
* Keep operating systems and services updated.

Lessons Learned

Through this lab, I practiced:

* Configuring an isolated cybersecurity testing environment.
* Validating network connectivity between virtual machines.
* Identifying exposed services with Nmap.
* Understanding authentication testing with Medusa.
* Inspecting HTTP login requests and form parameters.
* Enumerating SMB users and shares.
* Validating authentication results.
* Analyzing security weaknesses and recommending mitigations.

Project Scope and Limitations

This project documents a controlled educational exercise using intentionally vulnerable systems.

The results reflect the specific lab configuration and should not be interpreted as evidence that the same conditions exist in production environments.

Some automated HTTP results require additional validation before being treated as confirmed 

## Author

**Leandro Almeida**

- GitHub: [@leandroalmeidadev](https://github.com/leandroalmeidadev)
- LinkedIn: [Leandro Almeida](https://www.linkedin.com/in/leandroalmeidajr/)

Cybersecurity learning project developed as part of my practical studies in information technology and information security.