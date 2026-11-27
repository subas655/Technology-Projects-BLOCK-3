# Exploring Your System's Security

## Task 1 --- List System Users

Run:

    cat /etc/passwd

### Screenshot

<img width="1600" height="1198" alt="WhatsApp Image 2026-11-27 at 1 19 43 AM" src="https://github.com/user-attachments/assets/4a99d2c3-56a6-4731-b352-52d6a210ae91" />


### Questions

1.  How many users exist on the system?
2.  Answer= there 37 user exist on the system.
3.  Which accounts appear to be system accounts?

4.  Answer=The system accounts are:

root, daemon, bin, sys, sync, games, man, lp, mail, news, uucp, proxy, www-data, backup, list, irc, _apt, nobody, systemd-network, dhcpcd, systemd-timesync, messagebus, sshd, avahi, polkitd, dnsmasq, _rpc, statd, pulse, lightdm, cups-pk-helper, saned, colord, hplip, vnc, and iperf3.

These accounts are considered system accounts because they are used by the operating system and services, and most have /usr/sbin/nologin or /bin/false as their login shell, which prevents interactive user login.
5.  Why do operating systems create system accounts?

Answer:
 Operating systems create system accounts to run system services and applications securely. Each service is given its own account so it can operate with only the permissions it needs, reducing security risks and preventing unauthorized access to system resources.

Examples include:

root – system administrator account.
www-data – runs web server services.
sshd – runs the SSH service.
dnsmasq – manages DNS and DHCP services.
systemd-network – handles network management.

Using separate system accounts improves security, process isolation, and system management by limiting the impact of service failures or security breaches.

### Reflection

Explain why understanding system users is important for cybersecurity

Answer:
 Understanding system users is important for cybersecurity because it helps administrators identify who has access to the system and what permissions each account has. System accounts are used by services and applications, while regular user accounts are used by people. By monitoring these accounts, administrators can detect unauthorized users, prevent privilege abuse, and reduce security risks. Knowing the purpose of each account also helps in identifying suspicious activity and ensuring that services operate with the minimum permissions necessary, which improves overall system security.

------------------------------------------------------------------------

## Task 2 --- Inspect Running Processes

Run:

    ps aux

### Screenshot

<img width="1198" height="1600" alt="image" src="https://github.com/user-attachments/assets/794ac93d-eb1d-4b4a-88af-4bad55aa4834" />
<img width="1198" height="1600" alt="image" src="https://github.com/user-attachments/assets/eef96587-f5a9-46a7-8a9d-8dd3eb6f8d4e" />



### Questions

1.  Which processes are running as `root`?

2.  Answer=The processes running as root include /sbin/init, kthreadd, several kworker processes, rcu_preempt, ksoftirqd, netns, oom_reaper, cpuhp, and migration processes. These are core Linux kernel and system management processes that require administrative privileges to manage hardware, memory, CPU scheduling, and operating system services.
3.  
4.  Why can processes running as root be dangerous?

5.  Answer:
 Processes running as root have complete control over the operating system. They can access, modify, or delete any file, change system settings, install software, and manage user accounts. If a root process is compromised by malware or an attacker, the attacker can gain full control of the system, steal sensitive data, disable security controls, or cause system damage. For this reason, only trusted system processes should run as root, and administrators should follow the principle of least privilege, giving processes only the permissions they need to perform their tasks.
6.  What could happen if a malicious program run with a root privileges?

7.  Answer=If a malicious program runs with root privileges, it can take complete control of the system. It may delete or modify files, steal sensitive information, create new user accounts, install malware, disable security software, monitor user activity, or make unauthorized changes to system settings. The program could also spread to other systems on the network and remain hidden from users. Because root has unrestricted access, a compromised root process can lead to a total system compromise and significant data loss or security breaches.

### Reflection

What did you learn about system processes and security?

Answer=Answer:
 I learned that system processes are essential for the operation of the operating system and many of them run under special system accounts or with root privileges. These processes manage important tasks such as memory, networking, device management, and system services. Because processes running as root have full access to the system, they can be a security risk if they are compromised. Understanding which processes are running, who owns them, and what privileges they have helps identify suspicious activity, enforce the principle of least privilege, and improve overall system security.

------------------------------------------------------------------------

## Task 3 --- Identify Open Network Ports

Run:

    ss -tuln

### Screenshot

<img width="1600" height="1198" alt="image" src="https://github.com/user-attachments/assets/602d848c-7b7a-4940-b186-214c1368d227" />


### Questions

1.  Which ports are open?

2.  Answer=
 The ss -tuln command shows the following open ports:

TCP: 22, 111, 631, 5900, and 2201
UDP: 111, 5353, 45611, 44112, and 34016

These ports are used by services such as SSH (22) for remote access, rpcbind (111), CUPS (631) for printing, VNC (5900) for remote desktop access, and mDNS/Avahi (5353) for network service discovery.
3.  Which services appear to be listening?
4.  Why might open ports represent a security risk?

### Reflection

Explain the relationship between open ports and potential attack
surfaces.

Answer=Answer:
 Open ports create a potential attack surface because they allow network communication with services running on a system. Each open port represents a service that can receive connections from other devices. If a service is poorly configured, unpatched, or contains vulnerabilities, attackers may exploit it to gain unauthorized access, steal data, or disrupt system operations.

For example:

Port 22 (SSH) could be targeted by brute-force login attacks.
Port 5900 (VNC) could allow unauthorized remote desktop access if not properly secured.
Port 631 (CUPS) could expose printing services to attackers if misconfigured.

The more open ports a system has, the larger its attack surface becomes. Therefore, cybersecurity best practice is to close unused ports, restrict access with firewalls, and keep services updated to reduce security risks.
