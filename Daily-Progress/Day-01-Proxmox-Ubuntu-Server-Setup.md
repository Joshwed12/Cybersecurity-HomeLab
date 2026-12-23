# Day 01 — Proxmox and Ubuntu Server Setup

**Project Status:** In Progress  
**Phase:** 3–4 — Proxmox Installation and Virtual Machine Deployment  
**Date:** December 22, 2026

## Project Overview

The purpose of today's work was to establish a functional and secure virtualization environment for cybersecurity projects, Linux administration, containerized applications, and remote development.

I focused on configuring my repurposed gaming PC as a dedicated Proxmox server, deploying an Ubuntu virtual machine, and establishing a development environment for future cybersecurity projects.

The Raspberry Pi and Pi-hole configurations have been temporarily deferred to prioritize the Proxmox server and AI phishing detection project.

## Hardware and Infrastructure

### Device 2 — Gaming PC Server

**Purpose:** Virtualization, cybersecurity testing, and application development

**Hardware specifications:**
- Processor: AMD Ryzen 9 5900X
- CPU: 12 cores and 24 threads
- Primary storage: 500 GB SSD
- Secondary storage: 1 TB SSD
- Hypervisor: Proxmox VE 9.3

### Virtual Machine 01 — Ubuntu Server

**Purpose:** Docker containerization and cybersecurity application development

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Server 26.04.1 LTS |
| Virtual CPU Cores | 4 |
| Memory | 8 GB |
| Storage | 100 GB |
| Remote Administration | OpenSSH |
| Container Platform | Docker Engine |
| Development Environment | Visual Studio Code Remote SSH |
| Programming Language | Python 3.14.4 |
| Version Control | Git and GitHub |

## Completed Implementations

### Proxmox Installation and Configuration

- Installed and configured Proxmox VE.
- Enabled AMD virtualization through the BIOS.
- Configured dedicated LVM-thin storage for virtual machines.
- Configured software repositories and installed system updates.
- Established network connectivity and remote administration.

### Ubuntu Server Deployment

- Created and deployed an Ubuntu Server virtual machine.
- Configured virtual CPU, memory, and storage allocations.
- Installed OpenSSH for remote administration.
- Installed the QEMU Guest Agent package.
- Installed and updated system packages.

### SSH Configuration and Security Hardening

- Generated ED25519 SSH keys for secure authentication.
- Configured public-key authentication between my primary computer and Ubuntu server.
- Disabled password-based SSH authentication.
- Disabled direct root SSH access.
- Disabled keyboard-interactive authentication.
- Verified security configurations and successful remote connections.

### Docker Installation and Configuration

- Installed Docker Engine using the official Docker repository.
- Installed Docker Compose.
- Configured Docker to start automatically.
- Successfully deployed the Hello World test container.
- Configured and verified Docker user permissions.

### Development Environment

- Configured Git and GitHub authentication.
- Generated a separate SSH key for GitHub.
- Configured GitHub email privacy.
- Established Visual Studio Code Remote SSH connectivity.
- Created an isolated Python virtual environment.
- Initialized the AI phishing detection project.
- Configured Git ignore rules to exclude credentials, authentication tokens, and sensitive email data.

## Project Objectives

1. Establish a functional virtualization server.
2. Gain practical experience administering Linux systems.
3. Implement secure remote administration using SSH.
4. Develop familiarity with Docker and containerized applications.
5. Establish a remote software development environment.
6. Prepare the infrastructure for an AI-powered phishing detection application.

## Updated Project Roadmap

| Phase | Objective | Status |
|---|---|---|
| Day 00 | Project planning and documentation | Completed |
| Phase 1 | Raspberry Pi installation and configuration | Deferred |
| Phase 2 | Pi-hole and DNS filtering | Deferred |
| Phase 3 | Proxmox server installation | Completed |
| Phase 4 | Windows and Linux virtual machines | In Progress |
| Phase 5 | Active Directory lab configuration | Not Started |
| Phase 6 | Network monitoring and security testing | Not Started |
| Phase 7 | AI phishing detection application | In Progress |
| Phase 8 | Discord HomeLab monitoring integration | Planned |

## Challenges and Troubleshooting

Throughout today's implementation, I encountered several technical challenges:

- Resolved a virtualization issue by enabling AMD SVM in the BIOS.
- Troubleshot SSH key generation and incorrect file locations.
- Resolved SSH authentication issues between Windows and Ubuntu.
- Corrected duplicate project directories.
- Verified Docker installation and user permissions.

These challenges provided practical experience identifying configuration issues, interpreting terminal output, and implementing corrective actions.

## Security Considerations

During today's implementation, I applied the following security practices:

- Updated operating systems and installed packages.
- Implemented SSH public-key authentication.
- Disabled password-based and direct root SSH access.
- Used separate SSH keys for server administration and GitHub authentication.
- Configured GitHub email privacy.
- Configured Git ignore rules to exclude sensitive files.
- Isolated application development within a virtual machine.
- Recognized that Docker group membership provides elevated system privileges.
- Avoided publishing credentials, private keys, and private network configurations.

## Skills Developed

- Virtualization and hypervisor administration
- Linux system administration
- Virtual machine resource allocation
- Storage management
- SSH security hardening
- Public-key authentication
- Docker containerization
- Git version control
- Remote software development
- Technical troubleshooting and documentation

## Day 01 Summary

Today I successfully installed and configured my Proxmox virtualization server, deployed an Ubuntu Server virtual machine, and established a secure remote administration and development environment.

I also installed Docker, configured GitHub authentication, and prepared the Python development environment for my AI phishing detection project.

**Next Steps:**
- Complete the initial Git commit and establish the phishing detection repository.
- Begin developing the AI phishing detection application.
- Implement Gmail and Yahoo email integration.
- Develop email header and content analysis.
- Implement phishing classification and risk scoring.
- Deploy the application using Docker for continuous operation.

**Lessons Learned:**

Today's implementation demonstrated the importance of understanding virtualization, Linux administration, authentication, and security configurations before deploying applications. Troubleshooting SSH authentication and virtualization issues helped me develop a better understanding of how these technologies work together.

Establishing a secure and organized development environment will provide a foundation for future cybersecurity projects and allow me to expand my home lab as I develop additional technical skills.
