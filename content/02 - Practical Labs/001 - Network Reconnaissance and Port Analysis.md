### 1. Lab Information

- **Lab Name:**
    Network Reconnaissance and Port Analysis
- **Date:**
     8 December 2026
- **Difficulty:** Beginner / Intermediate / Advanced
    Beginner
- **Domain:**
    Network Security
- **Status:** Completed / In Progress
    Completed

## 2. Objective

What is the purpose of this lab?
The purpose of the lab was to identify open ports on localhost and identify the service using port 7070
## 3. Lab Environment

- Operating System:
    Windows 11
- Virtual Machine:
    N/A
- Network Configuration:
    IPv4
- Target Environment:
    Localhost / 127.0.0.1
- Tools Used:
    NMAP and powershell

## 4. Prerequisites

The knowledge of port status and basics of NMAP commands
## 5. Procedure

1. Using NMAP to analyze system for open ports
2. Preserving the evidence 
3. Investigated the port 7070 and which service is using it
## 6. Commands and Configurations

* nmap --version - This command is used to check for the installed version
* nmap -sV 127.0.0.1 - This command is used to scan for different IP addresses for open ports
* nmap -sV 127.0.0.1 -oN "C:\Users\SAIM_MAQSOOD\Documents\Obsidian Vault\Cybersecurity Research Portfolio\07 - Evidence & Screenshots\02 - Terminal Outputs\2026-12-08_Localhost_Scan_01.txt" - This command is used to preserve evidence of investigation
## 7. Observations

* When the nmap -sV 127.0.0.1 command is executed it scans for all possible open ports
* Get-NetTCPConnection -LocalPort 7070 -state listening|select-object OwningProcess this command tells us the process ID of the relevant service
## 8. Results

* The open ports of the system were successfully identified
* the application listening at port 7070 was successfully identified as Anydesk

## 9. Evidence

[[Evidence Register]]

## 10. Challenges

* understanding and differentiating between commands that are used in linux and windows

## 11. Key Learnings

* Understanding the process of network reconnaissance
* Learned how to read the NMAP results


## 12. Next Steps

* Currently I performed network reconnaissance on my local system. My next step is to perform the same procedure on another system using remote powershell technique and document my findings