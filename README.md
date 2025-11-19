# Born2beroot
Born2beroot - 42 Project
Description
Born2beroot is a system administration project that introduces you to the world of virtualization and server management. The goal is to create and configure a secure Debian or Rocky Linux server within a virtual machine, implementing strict security policies and understanding fundamental system administration concepts.

Project Objectives
Set up a virtual machine using VirtualBox (or other virtualization software)

Install a minimalist Debian or Rocky Linux server

Implement strong security measures and policies

Understand partitioning, user management, and service configuration

Learn monitoring and system maintenance

Mandatory Requirements
Virtual Machine Setup
Use VirtualBox or other approved virtualization software

Create a virtual machine with specific resource allocation

Implement proper disk partitioning scheme

Operating System
Debian or Rocky Linux minimal installation

Only essential packages installed

No graphical interface (strictly command-line)

Security Configuration
SSH Service: Configure secure SSH access

UFW Firewall: Set up and configure Uncomplicated Firewall

Sudo Policy: Implement strict sudo configuration with custom rules

Password Policy:

Password expiration every 30 days

Minimum password age of 2 days

Password length minimum of 10 characters

Must contain uppercase, lowercase, numbers, and special characters

Cannot contain more than 3 consecutive identical characters

Cannot include the username

User Management
Create a user with your login

Create separate user for sudo operations

Implement proper group assignments

Monitoring Script
Create a bash script (monitoring.sh) that displays system information every 10 minutes via cron

Must show:

OS architecture and kernel version

Number of physical and virtual processors

Available RAM and utilization percentage

Disk usage

CPU load

Last reboot date and time

LVM activity status

Active TCP connections

User count

Network information (IP and MAC)

Sudo command count

Installation Steps
1. Virtual Machine Creation
bash
# Create VM with recommended specifications:
- Memory: 1-2GB RAM
- Storage: 15-20GB dynamically allocated
- Network: NAT with port forwarding for SSH
2. Operating System Installation
Choose minimal installation

Set up custom partitioning:

/boot partition

/ root partition

Optional: LVM configuration for bonus

Swap partition

3. Basic Configuration
bash
# Update system
sudo apt update && sudo apt upgrade

# Install essential packages
sudo apt install ssh ufw sudo cron vim
4. Security Setup
bash
# Configure SSH
sudo vi /etc/ssh/sshd_config
# Change port from 22 to 4242
# Disable root login

# Setup UFW
sudo ufw enable
sudo ufw allow 4242

# Configure password policy
sudo vi /etc/login.defs
sudo vi /etc/pam.d/common-password
5. User and Sudo Configuration
bash
# Create user
sudo adduser username
sudo usermod -aG sudo username

# Configure sudo
sudo visudo
# Add custom rules
6. Monitoring Script Setup
bash
# Create script
sudo vi /usr/local/bin/monitoring.sh

# Make executable
sudo chmod +x /usr/local/bin/monitoring.sh

# Add to cron
sudo crontab -e
# Add: */10 * * * * /usr/local/bin/monitoring.sh
Bonus Features (Optional)
Implement LVM (Logical Volume Management)

Set up partitions with LVM

Configure SSL/TLS for services

Additional security hardening

Service monitoring beyond basic requirements

Verification Checklist
VM starts and boots properly

SSH access works on port 4242

UFW is active and configured

Password policy is enforced

Sudo rules work correctly

Monitoring script runs every 10 minutes

No unnecessary services running

Proper partitioning scheme

User accounts configured correctly

Important Notes
Document all steps and configurations

Be prepared to explain your choices during evaluation

Ensure the system is secure but functional

Test all functionality before evaluation

Keep the system minimal - only install what's necessary

Skills Developed
Virtualization understanding

Linux system administration

Security principles and implementation

Bash scripting

Service configuration and management

Problem-solving in constrained environments

This project provides fundamental knowledge in system administration that is essential for any developer working with servers or deployment environments.
