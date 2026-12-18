A central record of supporting evidence collected during authorized cybersecurity investigations and practical labs.

| Evidence ID | Project                                  | Evidence Type   | File Name                        | Date            | Description                                              | SHA-256                                                          |
| ----------- | ---------------------------------------- | --------------- | -------------------------------- | --------------- | -------------------------------------------------------- | ---------------------------------------------------------------- |
| NR-EV-01       | Network Reconnaissance and Port Analysis of localhost | NMAP log output | [[2026-12-08_Localhost_Scan_01]] | 8 December 2026 | This evidence shows the output given by the NMAP command | BF6039313FF0E90D81803E11BC1556DA1C28A8304FAA62C8F7E1A778D2E0B488 |
| NR-EV-02            | Service enumeration of port 445                                         | Powershell log output                | [[2026-12-12_Port445_Process_Investigation]]                                 | 12 December 2026                | This evidence shows the PID and the service enumeration of port 445                                                         | 2E68F6EF717B1A9C33EFCB1A011459808B1AC5CAD66220883E652C2FC18946D3                                                                 |
| CTF-001-EV-01            | Binary File Analysis                                         | Binary File                | [[digits.bin]]                                 | 17 December 2026                | This is the file which was analysed to retrieve the flag                                                         | F5F2C358B16A5D123DA4C2F8C9E9B7183C4146064E8D1C981F686C68BD39234B                                                                 |

## Evidence Handling Rules

- Assign a unique evidence ID.
    
- Record the date and associated investigation.
    
- Preserve original evidence files.
    
- Never expose passwords, tokens or sensitive personal information.
    
- Keep evidence organized by project.
    
- Document the context of every screenshot.
    
- Only collect evidence from authorized environments.