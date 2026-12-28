---
title: "CTF - Riddle Registry"
report_id: "CTF-002"
platform: https://cylabacademy.org/
category: "Forensics"
difficulty: "Easy"
date of completion: "18 December 2026"
status: "Completed"
tags:
  - cybersecurity
  - ctf
---

### Objective

Hi, intrepid investigator! 📄🔍 You've stumbled upon a peculiar PDF filled with what seems like nothing more than garbled nonsense. But beware! Not everything is as it appears. Amidst the chaos lies a hidden treasure—an elusive flag waiting to be uncovered.

## 2. Tools Used

List the tools, commands, or resources used.

- [[#8. References]]

## 3. Approach & Methodology

Briefly describe what I did to solve the challenge.

1. Downloaded [[CTF-002-confidential.pdf]]
2. Used Exiftool to analyse metadata
3. Used the command base64 "Secret string" -d to change the string into readable format

## 4. Findings & Results

What did I discover during the investigation?

- The document itself did not contain the secret string
- The secret string was hidden in the metadata of the document

**Final Outcome:** Successfully retrieved the secret string from the metadata

**Flag / Recovered Information:** academy{puzzl3d_m3tadata_f0und!_6}

## 5. Evidence

[[Evidence Register]]

## 6. Challenges Encountered

What problems did I face, and how did I resolve them?

- **Problem:** Finding the secret string
- **Solution:** expecting the string to be inside the document itself I unredacted the ducument first, but couldn't find any. Then I used exiftool to inspect the metadata of the file and fount the base64 secret string

## 7. Key Learnings

What did I learn from this challenge?

- Not everything is as expected. The string to retrieve can be where it is least expected

## 8. Security Relevance

- **Potential Risk:** An adversary could embed malicious code in the metadata of the file making the file malicious.

- **Defensive Perspective:** Inspecting the metadata of any file would help identify malicious code and understand and contain the threat before any further damage occurs
## 9. References

- PDF unredact => https://unredact.net/
- ExifTool => A linux shell builtin tool for metadata analysis
- Cyberchef => To decode a base64 string to retrieve the hidden CTF flag

---
