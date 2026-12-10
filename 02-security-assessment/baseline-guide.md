# Baseline Security and Resource Assessment
In this stage, I will conduct a baseline assessment of system resources and security posture before any hardening takes place. 

For system resources, this includes noting the Ubuntu version, available RAM, available disk space, and the hostname.

For security posture, this includes noting user and group inventory, running services, an open port inventory, and firewall status. 

Conducting a baseline assessment is critical because it identifies the specific vulnerabilities and misconfigurations that need to be addressed during hardening and establishes a verified reference point to prove improved security posture afterward. It also provides a benchmark for system resources - so if a sudden slowdown occurs post-hardening, you can quickly determine whether a new security control or configuration change caused it.

## Creating a Security Assessment folder
First, I created a folder in my server's home directory and named it ‘Security assessment’. I will use this folder to document evidence of my first security assessment directly on my server. 

## System resources baseline
In my new security assessment folder, I then created a text file containing the hostname, Ubuntu version, available RAM, and available disk space. 

I did this using a command group piped to the tee command.

I named this file 'system-infomation.txt'. 

## User and group inventory
Using the same piped technique as before (with different commands), I created another text file containing the current user, a list of local accounts registered to the server, a list of accounts configured with interactive shell login, and a list of all system groups.

This file is located in my 'Security Assessment' folder and is named 'user-inventory.txt'.



## Command glossary
mkdir, cd, hostname, lsb_release, free, df, echo, tee, cat, whoami, cut, grep, getent
