# Password-Security-Assessment-Using-THC-Hydra
A hands-on cybersecurity project demonstrating password security assessment using THC Hydra in Kali Linux. Includes FTP authentication testing, custom wordlists, Nmap service identification, practical implementation, result analysis, and security recommendations in an isolated virtual lab.
# Password Security Assessment Using THC Hydra in Kali Linux

## 1. Introduction

THC Hydra is a popular password auditing tool used by cybersecurity professionals and penetration testers to evaluate authentication security.

It supports multiple network protocols, including FTP, SSH, HTTP, SMB, and others.

This project demonstrates the practical implementation of Hydra in Kali Linux to perform a controlled dictionary-based password security assessment against an authorized Metasploitable 2 virtual machine.

## 2. Project Objectives

- Understand the functionality of THC Hydra.
- Install and configure Hydra in Kali Linux.
- Understand dictionary-based password auditing.
- Identify FTP services using Nmap.
- Create a custom test password list.
- Perform an authorized FTP authentication audit.
- Analyze the results of the assessment.
- Understand password security vulnerabilities.
- Recommend security improvements.

## 3. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Target Machine | Metasploitable 2 |
| Virtualization | VMware Workstation Pro |
| Security Tool | THC Hydra |
| Network Scanning Tool | Nmap |
| Target Protocol | FTP |
| FTP Port | 21 |
| Testing Method | Dictionary-based password auditing |

## 4. Network Configuration

Both virtual machines were configured on an isolated private VMware network.

### Network Details

| Machine | IP Address |
|---|---|
| Kali Linux | 192.168.153.128 |
| Metasploitable 2 | 192.168.153.129 |

**Screenshot 01: VMware Network Configuration**

<img width="1917" height="1025" alt="image" src="https://github.com/user-attachments/assets/226c72f9-a36b-40f1-8e41-cc286fee2932" />

## 5. Hydra Installation

First, the Kali Linux package repository was updated.

```bash
sudo apt update
```

Hydra was installed using:

```bash
sudo apt install hydra -y
```

To verify the installation:

```bash
hydra -h
```

**Screenshot 02: Hydra Installation**

<img width="1035" height="647" alt="image" src="https://github.com/user-attachments/assets/92842a2c-5c00-4d6e-90b5-5f1a4725c349" />

**Screenshot 03: Hydra Help Menu**

<img width="1035" height="647" alt="image" src="https://github.com/user-attachments/assets/f4b98905-7f7d-40fc-9511-6caaafed4333" />

## 6. Target Network Connectivity

The IP address of Kali Linux was identified using:

```bash
ip addr
```

The IP address of Metasploitable 2 was identified using:

```bash
ifconfig
```

Network connectivity was tested using:

```bash
ping -c 4 192.168.153.129
```

**Screenshot 04: Kali Linux IP Address**

<img width="1035" height="647" alt="image" src="https://github.com/user-attachments/assets/ecece78e-be1c-480c-b92d-ba6ea98b842e" />

**Screenshot 05: Metasploitable 2 IP Address**

<img width="1025" height="340" alt="image" src="https://github.com/user-attachments/assets/771316c1-ddcb-4cde-8018-b3f1799f6901" />

**Screenshot 06: Successful Ping Test**

<img width="1035" height="529" alt="image" src="https://github.com/user-attachments/assets/f4a9f5d3-674e-4b7c-a4bd-17f8f5aa5813" />


## 7. FTP Service Identification

Nmap was used to identify the FTP service running on the target machine.

Command:

```bash
nmap -sV -p 21 192.168.153.129
```

The scan was used to determine whether port 21 was open and identify the FTP service.

**Screenshot 07: Nmap FTP Service Detection**

<img width="1035" height="528" alt="image" src="https://github.com/user-attachments/assets/ca01cc80-b64d-48f2-ac2f-73bf24a831b6" />


## 8. FTP Service Verification

The FTP service status was checked on Metasploitable 2.

```bash
sudo service vsftpd status
```

If required, the service was started using:

```bash
sudo service vsftpd start
```

**Screenshot 08: FTP Service Status**

<img width="1035" height="528" alt="image" src="https://github.com/user-attachments/assets/c2837fae-1d5e-4bce-97b8-3de48580b8dc" />


## 9. Creating a Custom Password List

A project directory was created in Kali Linux.

```bash
mkdir -p ~/Hydra-Project
cd ~/Hydra-Project
```

A custom test password list was created.

```bash
nano passwords.txt
```

Sample test entries:

```text
test123
password123
admin123
msfadmin
```

The password list was verified using:

```bash
cat passwords.txt
```

**Screenshot 09: Creating the Custom Password List**

<img width="1035" height="528" alt="image" src="https://github.com/user-attachments/assets/316d3ca4-21d5-4498-ae93-df62fca6185f" />


## 10. Hydra Command Implementation

The following command was used for the authorized FTP password audit:

```bash
hydra -l msfadmin -P passwords.txt -t 2 -V ftp://[TARGET-IP]
```

### Command Explanation

| Parameter | Description |
|---|---|
| hydra | Starts the Hydra application |
| -l | Specifies a single username |
| msfadmin | Authorized test account |
| -P | Specifies a password list |
| passwords.txt | Custom test password file |
| -t 2 | Uses two parallel tasks |
| -V | Displays attempted login details |
| ftp:// | Specifies FTP protocol |

**Screenshot 10: Hydra Command Execution**

[INSERT SCREENSHOT HERE]

## 11. Hydra Assessment Results

Hydra was executed against the FTP service in the isolated virtual lab.

The tool tested the custom password candidates against the authorized test account.

### Results Table

| Parameter | Observation |
|---|---|
| Target IP | 192.168.153.129 |
| Protocol | FTP |
| Port | 21 |
| Username | msfadmin |
| Wordlist | passwords.txt |
| Number of Candidates | 4 |
| Authentication Result | 21][ftp] host: 192.168.153.129   login: msfadmin   password: msfadmin |

**Screenshot 11: Hydra Authentication Audit Results**

<img width="1035" height="528" alt="image" src="https://github.com/user-attachments/assets/0881b63d-347e-4500-9aab-fb7e1b181bad" />

## 12. Result Analysis

The assessment demonstrated how dictionary-based password auditing works.

Hydra attempts authentication using the supplied username and password candidates.

If a valid credential is found, the tool reports the successful authentication result.

This practical exercise demonstrates that weak or default passwords can expose network services to unauthorized access.

The results should be interpreted only in the context of the authorized lab environment.

## 13. Security Recommendations

The following security measures can help improve authentication security:

1. Use strong and unique passwords.
2. Avoid default usernames and passwords.
3. Disable unnecessary network services.
4. Prefer SFTP instead of unencrypted FTP.
5. Implement account lockout or rate limiting.
6. Monitor repeated authentication failures.
7. Implement multi-factor authentication where supported.
8. Regularly audit authentication security.

## 14. Learning Outcomes

After completing this project, I gained practical knowledge of:

- Installing and using THC Hydra.
- Understanding password auditing techniques.
- Identifying FTP services using Nmap.
- Creating custom password lists.
- Understanding authentication weaknesses.
- Analyzing password audit results.
- Understanding the importance of strong passwords.
- Performing authorized security testing in a virtual lab.

## 15. Conclusion

This project demonstrated the practical use of THC Hydra in Kali Linux for password security assessment.

An isolated Metasploitable 2 environment was used to understand dictionary-based FTP authentication testing.

The exercise highlighted the security risks associated with weak and default passwords and demonstrated the importance of implementing strong authentication policies.

All activities were performed within an authorized virtual lab environment.
