# Day 16 – Footprints in the Snow

## Overview

This exercise focused on investigating an SSH brute-force attack against a compromised Linux server. The objective was to understand SSH authentication, recognize password-guessing activity, and analyze Linux authentication logs to determine whether an attacker successfully accessed the system.

The investigation involved examining authentication logs, identifying suspicious login attempts, validating user accounts, and correlating failed and successful authentication events.

- **Platform:** TryHackMe
- **Program:** Advent of Cyber 2026
- **Topic:** SSH Brute-Force Attacks and Linux Authentication Log Analysis
- **Status:** Completed

## Objectives

- Understand how SSH provides secure remote access to Linux systems.
- Compare password authentication and SSH key authentication.
- Understand how attackers use automated tools to perform SSH brute-force attacks.
- Recognize suspicious authentication activity in Linux logs.
- Identify failed and successful login attempts.
- Understand how authentication logs support incident investigations.

## Environment and Initial Access

The exercise provided a compromised Linux server accessible through SSH.

The initial connection used the standard SSH client:

```bash
ssh username@server_ip
```

After connecting, the `id` command was used to identify the current account and its associated user and group information.

```bash
id
```

The command reported a UID of `1002`.

## Technical Background

### SSH Authentication

Secure Shell (SSH) is a network protocol that provides encrypted remote access to systems. It is commonly used by administrators to manage Linux servers remotely.

A typical SSH connection involves:

1. Establishing a connection to the SSH service.
2. Specifying the username for authentication.
3. Providing authentication credentials.
4. The server verifying the credentials.
5. Establishing a remote shell session if authentication succeeds.

### Password Authentication vs. SSH Key Authentication

SSH supports multiple authentication methods, including passwords and public-key authentication.

**Password authentication**
- Requires a username and password.
- Can be vulnerable to brute-force attacks when weak passwords are used.
- Password reuse can increase the risk of account compromise.

**SSH key authentication**
- Uses a public/private cryptographic key pair.
- The private key remains with the client.
- The corresponding public key is configured on the server.
- Provides stronger protection against password-guessing attacks.

SSH key authentication reduces exposure to password brute-forcing, although private keys must still be protected.

### SSH Brute-Force Attacks

A brute-force attack involves repeatedly attempting authentication with different passwords until a valid credential is discovered.

Attackers commonly use automated tools to perform these attempts.

Hydra is one example of a tool used to test authentication services, including SSH.

Example syntax:

```bash
hydra -l username -P passwords.txt ssh://server_ip
```

The command specifies:
- `-l`: Username to test.
- `-P`: Password list to use.
- `ssh://`: Target authentication service.
- `server_ip`: Target server address.

Tools such as Hydra can also be used during authorized penetration tests to identify weak authentication practices.

## Investigation Methodology

### 1. Establishing a Baseline

The investigation began by examining the standard authentication log:

```bash
cat /var/log/auth.log
```

This provided a reference for understanding the structure of Linux SSH authentication events.

Important entries included:
- Failed password attempts.
- Invalid usernames.
- Successful password authentication.

Understanding these entries made it easier to recognize suspicious activity in the captured incident log.

### 2. Examining the Incident Evidence

The captured authentication activity was stored in the rotated log:

```bash
cat /var/log/auth.log.1
```

Unlike the reference log, this file contained the recorded activity associated with the brute-force attack.

The investigation focused on identifying:
- Repeated failed authentication attempts.
- Source IP addresses associated with those attempts.
- Usernames targeted by the attacker.
- Successful authentication events.

### 3. Identifying Targeted Accounts

The attacker attempted SSH authentication using three different usernames:

- `it-admin`
- `it-support`
- `it-backup`

Reviewing the authentication records helped establish which accounts were targeted and whether the attempts originated from a common source.

### 4. Validating Linux User Accounts

Authentication log entries alone do not establish whether a username corresponds to an existing system account.

To investigate this, the following command was used:

```bash
getent passwd
```

This command queries configured account databases through the Name Service Switch (NSS) mechanism and returns account information.

The output includes:
- Username.
- User ID (UID).
- Primary group ID (GID).
- Home directory.
- Default login shell.

Comparing the targeted usernames against the account information helped determine which account actually existed on the Linux system.

### 5. Identifying Successful Authentication

The next step was to identify whether any of the repeated password attempts eventually resulted in successful authentication.

The following command can filter successful password authentication events:

```bash
grep "Accepted password" /var/log/auth.log.1
```

A successful login following repeated failed attempts provides important evidence that an attacker may have obtained valid credentials.

### 6. Correlating Authentication Events

The investigation required correlating several pieces of information:

- Source IP address.
- Targeted username.
- Failed authentication attempts.
- Successful authentication event.
- Associated timestamps.

This allowed the authentication activity to be reconstructed into a sequence of events and helped establish whether the brute-force attack resulted in unauthorized access.

## Findings

The investigation confirmed that the Linux server was subjected to an SSH brute-force attack.

The authentication logs contained repeated failed login attempts followed by a successful authentication event.

The investigation also established that:
- Multiple usernames were targeted.
- The source of the suspicious authentication activity could be identified through the log entries.
- The system's account database could be used to validate targeted usernames.
- A successful authentication event demonstrated that the attacker eventually gained access.

The specific source IP address, valid account, successful authentication timestamp, and CTF flag are intentionally omitted to avoid publishing the challenge solutions.

## Lessons Learned

- SSH is an essential remote administration service but can become an attack vector when password authentication is inadequately protected.
- Weak and reused passwords increase the likelihood of successful brute-force attacks.
- SSH key authentication provides stronger protection against password-guessing attacks.
- Authentication logs provide valuable evidence during security investigations.
- Repeated failed authentication attempts from a common source can indicate automated password guessing.
- A successful authentication event following repeated failures deserves additional investigation.
- `getent passwd` provides a useful method for validating account information through configured Linux account databases.
- Log analysis requires correlating multiple pieces of evidence rather than relying on a single event.

## Tools and Commands

| Tool / Command | Purpose |
|---|---|
| `ssh` | Establish remote connections to Linux systems |
| `id` | Display user and group identity information |
| `hydra` | Perform authorized authentication testing |
| `cat` | Display authentication log contents |
| `grep` | Search authentication logs for specific events |
| `getent passwd` | Query configured Linux account databases |
| `/var/log/auth.log` | Reference authentication log |
| `/var/log/auth.log.1` | Captured authentication log containing attack activity |

## Defensive Considerations

Defensive measures against SSH brute-force attacks include:

- Using strong, unique passwords.
- Implementing SSH key authentication.
- Disabling password authentication where practical.
- Restricting SSH access to trusted networks or addresses.
- Using tools such as Fail2ban to detect and respond to repeated failed login attempts.
- Monitoring authentication logs for suspicious activity.
- Investigating successful logins that follow repeated authentication failures.

