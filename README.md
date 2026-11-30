# Cybersecurity Risk Assessment and Network Redesign

## Project Overview

This project was completed as a final project for ISDA 121 – Cyber Defense at San José State University. The objective was to evaluate an existing industrial control system (ICS) network, identify security vulnerabilities, recommend mitigation strategies, and develop a revised network architecture incorporating the proposed security improvements.

The assessment focused on protecting industrial operations while maintaining necessary communication between corporate systems, industrial systems, external users, and vendors.

## Security Risks Identified

| Security Risk | Proposed Mitigation |
|---|---|
| Direct connection between corporate and industrial networks | Implement industrial firewalls and an industrial demilitarized zone (DMZ). |
| Direct Internet access to the Human-Machine Interface (HMI) | Replace direct Internet access with secure VPN access, multifactor authentication (MFA), and restricted system access. |
| Unauthenticated vendor access | Implement authenticated remote access, equipment-specific permissions, and connection monitoring. |
| Insufficient separation of public-facing and sensitive corporate systems | Implement a corporate DMZ, VLAN segmentation, firewalls, and access control lists (ACLs). |

## Proposed Network Architecture

The redesigned network incorporates multiple layers of security to reduce unauthorized access and limit the potential spread of an attack between network environments.

Key design improvements include:

- Separation of corporate and industrial networks
- Dedicated corporate and industrial DMZs
- Perimeter, internal, and industrial firewalls
- Centralized VPN access with multifactor authentication
- VLAN-based network segmentation
- Controlled data exchange between corporate and industrial environments

![Proposed Network Architecture](Proposed-Network-Architecture.png)

## Tools Used

- Draw.io (diagrams.net) — Network architecture design and visualization
- Microsoft Word — Technical assessment and documentation

## Skills Demonstrated

- Cybersecurity risk identification and analysis
- Network architecture assessment
- Security control selection
- Industrial control system security
- Network segmentation and defense-in-depth principles
- Technical diagram development
- Technical writing and documentation
- Translating security requirements into proposed technical solutions

## Project Files

- [Cybersecurity Risk Assessment](Cybersecurity-Risk-Assessment.pdf) — Complete written assessment, identified vulnerabilities, and proposed mitigation strategies.
- [Proposed Network Architecture](Proposed-Network-Architecture.png) — Visual representation of the redesigned network.
- [Editable Network Diagram](Proposed-Network-Architecture.drawio) — Original Draw.io design file.

## Project Context

This independent academic project demonstrates the application of cybersecurity principles to an industrial network scenario. The proposed architecture and security controls are conceptual recommendations rather than a deployed or operationally tested security implementation.
