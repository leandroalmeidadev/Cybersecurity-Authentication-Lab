# Cybersecurity Authentication Lab

**Practical Security Testing with Kali Linux, Metasploitable 2, DVWA and Medusa**

FTP · HTTP · SMB · Authentication Testing · Vulnerability Analysis

---

## About the Project

This project documents a practical cybersecurity lab focused on authentication weaknesses, credential testing, service enumeration, and security analysis.

Using an isolated virtual environment, I explored authentication vulnerabilities across three different services: FTP, HTTP (DVWA), and SMB.

The main objective was to understand how authentication testing works, validate security weaknesses in a controlled environment, and identify defensive measures to reduce these risks.

> **Disclaimer:** This project was conducted exclusively in an isolated, intentionally vulnerable virtual environment for educational purposes. The techniques demonstrated must only be used in systems for which explicit authorization has been granted.

## Table of Contents

- [Lab Architecture](#lab-architecture)
- [Tools Used](#tools-used)
- [Methodology and Practical Tests](#methodology-and-practical-tests)
- [Service Enumeration](#1-service-enumeration)
- [FTP Authentication Testing](#2-ftp-authentication-testing)
- [DVWA HTTP Authentication Testing](#3-dvwa-http-authentication-testing)
- [SMB User Enumeration and Password Spraying](#4-smb-user-enumeration-and-password-spraying)
- [Security Analysis](#security-analysis)
- [Defensive Recommendations](#defensive-recommendations)
- [Lessons Learned](#lessons-learned)
- [Project Scope and Limitations](#project-scope-and-limitations)
- [Author](#author)

---

## Lab Architecture

The lab consisted of two virtual machines connected through a Host-Only network in VirtualBox.

| Component             | Description                            |
| --------------------- | -------------------------------------- |
| Attacking Machine     | Kali Linux                             |
| Target Machine        | Metasploitable 2                       |
| Web Application       | Damn Vulnerable Web Application (DVWA) |
| Main Testing Tool     | Medusa                                 |
| Network Configuration | Host-Only                              |
| Target IP             | `192.168.56.101`                       |

### Network Validation

The target machine's network configuration was checked, followed by a connectivity test from Kali Linux.

**Target network configuration**

![Metasploitable Network Configuration](images/01-metasploitable-network.png)

**Connectivity test**

![Kali Connectivity Test](images/02-kali-connectivity.png)

## Tools Used

| Tool             | Purpose                                          |
| ---------------- | ------------------------------------------------ |
| Kali Linux       | Security testing environment                     |
| Metasploitable 2 | Intentionally vulnerable target machine          |
| Medusa           | Authentication testing                           |
| Nmap             | Network and service enumeration                  |
| DVWA             | Vulnerable web application for security testing  |
| smbclient        | SMB share enumeration and access validation      |
| VirtualBox       | Virtual machine management and network isolation |

---

## Methodology and Practical Tests

### 1. Service Enumeration

Nmap was used to identify exposed services and their reported versions on the target machine.

The scan identified the following services:

| Port    | Service     | Reported Version   |
| ------- | ----------- | ------------------ |
| 21/tcp  | FTP         | vsftpd 2.3.4       |
| 22/tcp  | SSH         | OpenSSH 4.7p1      |
| 80/tcp  | HTTP        | Apache httpd 2.2.8 |
| 139/tcp | NetBIOS-SSN | Samba 3.X–4.X      |
| 445/tcp | SMB         | Samba 3.X–4.X      |

This information helped define the authentication testing scenarios.

![Nmap Service Enumeration](images/03-service-enumeration.png)

### 2. FTP Authentication Testing

Medusa was used to test combinations of usernames and passwords against the FTP service.

The test identified a successful authentication for the `msfadmin` account.

The result was subsequently validated by establishing an FTP session with the target machine.

> **Observed Result:** FTP authentication succeeded in the controlled lab environment.

**Medusa authentication test**

![FTP Medusa Authentication Test](images/04-ftp-medusa-test.png)

**FTP login validation**

![FTP Login Validation](images/05-ftp-authentication.png)

### 3. DVWA HTTP Authentication Testing

The DVWA login page was inspected using the browser's developer tools to understand the HTTP request and the form parameters submitted during authentication.

Medusa was then used to perform automated authentication testing against the login endpoint.

The tool reported multiple combinations as successful. These results should be interpreted cautiously because automated HTTP authentication testing depends on correctly identifying the application's success and failure responses.

A separate browser capture confirms an authenticated session in DVWA under the `admin` account.

> **Observed Result:** Access to the DVWA panel was successfully validated. The exact credential responsible for that browser session is not established by the screenshot alone.

**HTTP request inspection**

![DVWA HTTP Request Inspection](images/06-dvwa-request-inspection.png)

**Medusa HTTP authentication test**

![DVWA Medusa Authentication Test](images/07-dvwa-medusa-test.png)

**Successful DVWA authentication**

![Successful DVWA Authentication](images/11-dvwa-authentication.png)

### 4. SMB User Enumeration and Password Spraying

The SMB scenario involved identifying available user accounts and testing credentials in the controlled environment.

Medusa reported a successful authentication for the `msfadmin` account, including an `ADMIN$` access-allowed result.

The result was followed by an SMB share enumeration using `smbclient`.

> **Observed Result:** SMB authentication was successful, and the target's available shares were enumerated.

**SMB user enumeration**

![SMB User Enumeration](images/08-smb-user-enumeration.png)

**Medusa SMB authentication test**

![SMB Medusa Authentication Test](images/09-smb-medusa-test.png)

**SMB share enumeration**

![SMB Share Enumeration](images/10-smb-share-enumeration.png)

---

## Security Analysis

The exercises demonstrate why exposed services and weak authentication practices can increase the attack surface of a system.

| Area               | Security Concern                                            | Recommended Mitigation                                                           |
| ------------------ | ----------------------------------------------------------- | -------------------------------------------------------------------------------- |
| FTP                | Weak credentials and insecure legacy service configurations | Prefer SFTP or FTPS, disable anonymous access, and enforce strong authentication |
| Web Authentication | Weak passwords and insufficient authentication protections  | Enforce strong passwords, rate limiting, account lockout policies, and MFA       |
| SMB                | Weak credentials and excessive share permissions            | Restrict SMB exposure, enforce strong authentication, and apply least privilege  |
| Service Exposure   | Unnecessary or outdated network services                    | Disable unused services and keep software updated                                |

## Defensive Recommendations

- Use unique and strong passwords for every account.
- Enable multi-factor authentication wherever possible.
- Apply rate limiting and monitoring to authentication endpoints.
- Restrict access to network services based on business requirements.
- Disable outdated protocols and unnecessary services.
- Review SMB share permissions and apply the principle of least privilege.
- Monitor authentication failures and suspicious login patterns.
- Keep operating systems and services updated.

## Lessons Learned

Through this lab, I practiced:

- Configuring an isolated cybersecurity testing environment.
- Validating network connectivity between virtual machines.
- Identifying exposed services with Nmap.
- Understanding authentication testing with Medusa.
- Inspecting HTTP login requests and form parameters.
- Enumerating SMB users and shares.
- Validating authentication results.
- Analyzing security weaknesses and recommending mitigations.

## Project Scope and Limitations

This project documents a controlled educational exercise using intentionally vulnerable systems.

The results reflect the specific lab configuration and should not be interpreted as evidence that the same conditions exist in production environments.

Some automated HTTP results require additional validation before being treated as confirmed credentials.

## Author

**Leandro Almeida**

- GitHub: [@leandroalmeidadev](https://github.com/leandroalmeidadev)
- LinkedIn: [Leandro Almeida](https://www.linkedin.com/in/leandroalmeidajr/)

Cybersecurity learning project developed as part of my practical studies in information technology and information security.
