Dashboard me than I hope camal cacheboard chin does table of contents security cyber security portfolio Sama Sud Security research and portfolio practical apps security research featured product labs featured practical apps okay may choose graphic forming status into completed to captain what the health

## 1. Research Topic

- **Topic:**
    Kerberoasting Attack
- **Date Started:**
    11 December 2026
- **Research Category:**
    TTPs

## 2. Research Objective

* Find out how the attack works and what adverse affects can it have on systems

## 3. Background

This type of attack is most common on windows and can allow unauthorized access to a service account if not properly secured

## 4. Research Questions
* What is the Kerberoasting attack?
* How is it executed by adversaries?
* What adverse effects can it have on the systems?

## 5. Technical Analysis

- **Core Flaw:** Any authenticated domain user can request a Kerberos Service Ticket (TGS) for any service account with a registered SPN. The Domain Controller encrypts part of that ticket using the service account's password hash.
    
- **Attack Chain:**
    
    1. Authenticate as a standard user to get a **TGT**.
        
    2. Query Active Directory via LDAP (Lightweight Directory Access Protocol) for user accounts with a `servicePrincipalName` (SPN).
        
    3. Request a **TGS** for those SPNs (preferring weak **RC4 / `0x17`** encryption).
        
    4. Extract the TGS from memory and crack the service account password offline (e.g., Hashcat mode `13100`).
        
- **Key Artifacts:**
    
    - **Windows Event ID 4769:** Spike in TGS requests from one account, especially with encryption type `0x17`.
        
    - **LDAP Logs:** Queries filtering for `(servicePrincipalName=*)`.
        
- **Primary Fixes:** Migrate to **gMSA** (auto-rotated 120-character passwords), enforce **AES** instead of RC4, and use 25+ character passwords on legacy service accounts.

## 6. Real-World Relevance

This attack was executed in 2024 (Blacksuit Ransomware intrusion)


## 7. Tools and Technologies

Tools used during the attack:
- **Rubeus** (C#): The most widely used Windows post-exploitation tool for Kerberos abuse (`Rubeus.exe kerberoast`). It automates SPN enumeration, TGS requests, and outputs hashes ready for Hashcat or John the Ripper.
    
- **Impacket `GetUserSPNs.py`** (Python): The standard Linux-based tool for remote Kerberoasting over the network (`GetUserSPNs.py domain/user:pass -request`) without needing to drop binaries on a Windows host.
    
- **PowerView / PowerSploit (`Invoke-Kerberoast`)** (PowerShell): Legacy but still frequently seen in scripts and red-team playbooks to query SPNs via LDAP and request TGS tickets directly in PowerShell.
    
- **Certipy / CrackMapExec / NetExec (`nxc ldap ... --kerberoasting`)**: Multi-purpose Active Directory assessment tools that include built-in modules to enumerate and dump Kerberoastable TGS hashes.
    
- **Mimikatz (`kerberos::list /export`)**: Typically used after native Windows APIs or PowerShell requests a TGS, extracting the cached service tickets from memory for offline cracking.

Tools used after the attack:
* John The Ripper
* Hashcat

## 8. Findings

After this attack the attacker gains unauthorized escalated privileges and can disrupt one or all of the CIA triad. The attackers can introduce malware after gaining admin privileges

## 9. Mitigation and Best Practices

1. Switch from RC4 (Older) to AES (Newer)
2. Group the service accounts and restrict the access to only authorized personnel
3. Use a password 25+ character password for your service accounts

## 10. References

You can look at the case details here https://thedfirreport.com/2024/08/26/blacksuit-ransomware/

## 11. Personal Conclusions

What I learned from this research?
1. How can systems be protected from this attack?
2. What can I use as evidence if the systems are affected
3. What is the attack vector used by the adversaries?
4. Step by step attack process of the attacker