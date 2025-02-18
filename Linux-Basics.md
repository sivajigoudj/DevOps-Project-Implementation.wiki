# Section 2: Linux Basics

## Introduction to Linux
Linux is an open-source operating system that is widely used in server environments, cloud infrastructure, and DevOps workflows. It provides a stable and secure platform for running applications, managing files, and automating tasks. In DevOps, Linux is essential because most tools, such as Docker, Kubernetes, and Jenkins, are designed to run on Linux servers.

## Basic CLI Commands
The Linux command line interface (CLI) is powerful for managing files, processes, and system configurations. Common commands include `ls` (list files), `cd` (change directory), `pwd` (print working directory), `mkdir` (create directory), and `rm` (remove files). Understanding these commands is crucial for navigating and managing the Linux filesystem efficiently.

## Understanding Files in the System
Linux follows a hierarchical file structure where everything is represented as a file, including devices and processes. Key directories include `/home` (user files), `/var` (logs and variable data), `/etc` (configuration files), and `/bin` (essential binaries). Knowing the purpose of these directories helps in system administration and troubleshooting.

## Filter & Redirection
Filtering and redirection allow processing of command outputs efficiently. Commands like `grep` (search text patterns), `awk` (pattern scanning), `sed` (stream editor), and `cut` (extracting specific fields) are useful for manipulating text data. Redirection operators (`>`, `>>`, `|`) help in saving or chaining command outputs for automation.

## Users & Groups
User management in Linux is crucial for access control and security. The `useradd`, `usermod`, and `passwd` commands help create and modify users, while `groupadd` and `gpasswd` manage groups. Permissions (`chmod`, `chown`) define access rights for users and groups to prevent unauthorized modifications.

## Sudo
The `sudo` command allows executing administrative tasks without logging in as the root user. It provides controlled privilege escalation, ensuring security while performing system modifications. Configuring `/etc/sudoers` correctly prevents accidental misconfigurations.

## Software Management
Package managers simplify software installation and updates. `apt` (Debian-based), `yum` (Red Hat-based), and `dnf` help manage software repositories, dependencies, and security updates. Installing tools efficiently improves DevOps workflows.

## Services and Processes
Managing services (`systemctl` and `service`) and monitoring processes (`ps`, `top`, `htop`) ensure system stability. Understanding process IDs (PIDs), foreground/background execution (`fg`, `bg`), and killing processes (`kill`, `pkill`) is crucial for troubleshooting performance issues.

## Good to Know Commands
Additional useful commands include `tar` (file compression), `scp` (secure copy), `rsync` (file synchronization), `netstat` (network monitoring), and `cron` (scheduling tasks). These commands help automate and optimize daily system management tasks.

## Server Management
Linux servers require monitoring, security hardening, and performance tuning. Configuring firewall rules (`iptables`, `firewalld`), setting up logging (`journalctl`, `syslog`), and monitoring system performance (`vmstat`, `iostat`) ensure efficient server management. Regular updates and security patches keep the system secure and stable.


## What is Open Source?  

Open Source refers to software whose source code is publicly available for anyone to view, modify, and distribute. Unlike proprietary software, where the code is restricted, open-source projects encourage collaboration, transparency, and community-driven development. Some well-known open-source software includes Linux, Docker, Kubernetes, and Git.  

Since I am using an RHEL-based platform, open-source software plays a crucial role in my work. RHEL itself is based on open-source principles, with CentOS Stream and Fedora acting as upstream projects. Many essential DevOps tools, such as Ansible, Podman (a daemonless alternative to Docker), and OpenShift, are open-source and widely used in enterprise environments.  

In my experience, using open-source tools in DevOps has provided flexibility and cost savings. For example, I have used Ansible for configuration management instead of commercial tools, allowing me to automate server provisioning and software installation across multiple environments. Similarly, Podman has helped manage containers without requiring a running daemon, which is useful for RHEL-based distributions with strict security policies. However, one challenge with open-source tools is ensuring proper security and stability, as they require continuous updates and adherence to best practices. In an enterprise setting, we mitigate these risks by using RHEL's official repositories, applying security patches regularly, and following Red Hat’s recommendations for system hardening.
