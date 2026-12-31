# Hospitality Sector Threat Landscape: Cyber Threat Intelligence Report

A threat intelligence report on who targets the hospitality sector, how they get in, and what it means for a hotel group. Built with OpenCTI enriched with AlienVault OTX.

**[Read the full report (PDF, 12 pages)](threat-landscape-report.pdf)**

![Preview of the report cover, threat actor and MITRE ATT&CK pages](preview.png)

> **Training project.** This was a two-person task in the CyBlack cybersecurity internship, co-written with a teammate and shared with their agreement. DINOSA Resorts is a simulated organisation. The intelligence was collected in OpenCTI in September 2026.

## Key findings

- **Threat level: high.** Three intrusion sets in OpenCTI are linked to the hospitality sector.
- **People are the main way in.** Helpdesk impersonation by phone (vishing), phishing emails and fake login portals are the main entry methods.
- **Most relevant threat: UNC6671.** Its helpdesk vishing mirrors the 2023 breach in the DINOSA scenario.

| Intrusion set | Profile | Motivation | Main methods or malware |
|---|---|---|---|
| Woodgnat | Initial access broker | Financial | Seven tools, including ModeloRAT, EtherRAT and Cobalt Strike Beacon |
| UNC6671 | Vishing and extortion | Financial | Poses as IT helpdesk, directs staff to spoofed login portals |
| Exilware | Multi-sector malware operator | Not documented | Ousaban, CNABHunter, BraZetsu, AgenteV2 |

## What the report covers

1. Sector identification
2. Top threat actors (intrusion sets)
3. Campaigns: RedDelta modified PlugX, attributed to Mustang Panda
4. Commonly observed malware and tools
5. MITRE ATT&CK techniques
6. Patterns of targeting
7. Notable industry alerts and historic incidents
8. Conclusion and risk assessment

## Method

1. Reviewed the Hospitality sector entity in OpenCTI, enriched with AlienVault OTX.
2. Identified the linked intrusion sets, malware and a relevant campaign.
3. Reviewed each actor's victimology, malware and attack patterns.
4. Mapped techniques to MITRE ATT&CK.
5. Assessed what the findings mean for DINOSA Resorts.

## Limitations

- Findings reflect what OpenCTI and AlienVault OTX held at the time of collection.
- OpenCTI victimology entries count targeted sectors and countries, not individual victims.
- Some techniques in the ATT&CK table are not visible in the captured matrices. The report marks these.

## Skills demonstrated

- Threat intelligence research in OpenCTI and AlienVault OTX
- Threat actor, campaign and malware profiling
- MITRE ATT&CK mapping
- Diamond model and victimology analysis
- Intelligence reporting for a business audience

## Author

Somkene Richard, with a CyBlack teammate: [website](https://somkenerichard.cv) · [GitHub](https://github.com/somkene-cyber)
