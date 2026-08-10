# Cloud Infrastructure Lab

A practical Azure cloud infrastructure project designed to build, automate, secure, monitor, and document an enterprise-style cloud environment.

> **Project Status:** 🚧 Planning & Development

---

## Project Overview

The Cloud Infrastructure Lab demonstrates the design and implementation of a modern Microsoft Azure environment.

The project focuses on practical cloud engineering, including:

- Virtual Machines
- Virtual Networks
- Subnets
- Network Security Groups
- Identity and Access Management
- Microsoft Entra ID
- Storage
- DNS
- Monitoring
- Backup
- Security
- Infrastructure as Code
- Automation
- Hybrid Cloud
- Disaster Recovery

The environment will initially be created manually to understand each Azure component and later automated using Infrastructure as Code.

---

## Architecture Goals

The target environment will simulate a small enterprise Azure infrastructure.

```text
                         INTERNET
                            │
                            ▼
                     Azure Platform
                            │
                ┌───────────┴───────────┐
                │                       │
             Identity                 Network
          Microsoft Entra ID           │
                │                      VNet
                │                       │
                │             ┌─────────┼─────────┐
                │             │         │         │
                ▼             ▼         ▼         ▼
             Users        Servers     Clients   Services
                              │
                    ┌─────────┴─────────┐
                    │                   │
              Windows Server          Linux
                    │                   │
                    └─────────┬─────────┘
                              │
                         Monitoring
                              │
                         Backup / DR
