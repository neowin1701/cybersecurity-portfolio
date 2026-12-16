# Who Turned Out the Lights? — Network Traffic Analysis

## Overview

This exercise focused on network traffic analysis using Wireshark and packet capture (PCAPNG) files. The investigation involved examining captured network communications to understand how an attacker interacted with a computer responsible for controlling a power generator.

The exercise progressed from basic networking concepts and Wireshark fundamentals to an investigation of captured attacker communications.

Two packet captures were provided:

- **`training.pcapng`:** A practice capture used to learn Wireshark and basic packet analysis techniques.
- **`blackout.pcapng`:** The investigation capture containing communications associated with the attack on the power generator.

## Exercise Information

- **Platform:** TryHackMe
- **Program:** Advent of Cyber 2026
- **Exercise:** Day 15 — Who Turned Out the Lights?
- **Date Completed:** 2026-12-15
- **Status:** Completed

## Objectives

- Understand network traffic, IP addresses, protocols, and packets.
- Open and inspect packet captures using Wireshark.
- Apply display filters to isolate relevant network traffic.
- Follow HTTP streams and examine individual packet details.
- Understand how credentials can be exposed through unencrypted HTTP traffic.
- Identify characteristics of an attacker's communications through packet analysis.

## Environment and Tools

- **Tool:** Wireshark
- **Environment:** TryHackMe-provided virtual machine
- **Data Sources:**
  - `training.pcapng` — Practice packet capture.
  - `blackout.pcapng` — Investigation packet capture.

## Methodology

### 1. Introduction to Network Traffic

The exercise began with an introduction to network traffic and the fundamentals needed to understand packet captures.

Topics included:

- Network traffic and how information travels between systems.
- IP addresses and their role in identifying network endpoints.
- Common network protocols, including HTTP, DNS, and TCP.
- Network packets and the information they contain.

### 2. Wireshark Fundamentals

Using `training.pcapng`, I became familiar with the Wireshark interface and basic packet analysis.

Techniques covered included:

- Navigating the packet list and packet details.
- Applying display filters to narrow down relevant traffic.
- Following an HTTP stream to examine a conversation.
- Observing how credentials can appear in readable form when transmitted over unencrypted HTTP.

### 3. Blackout Network Investigation

The investigation began by loading `blackout.pcapng` into Wireshark and examining the source and destination IP addresses.

An initial observation was that most systems in the challenge used addresses within the `10.x.x.x` private address range, while one communicating address used a `198.x.x.x` address. This stood out as an anomaly worth investigating further.

Next, I applied the HTTP display filter to narrow the packet list to HTTP traffic.

While examining the filtered results, I identified two HTTP GET requests to the `/admin` path:

- The first request was unsuccessful because authentication was required.
- A subsequent request included authentication credentials and successfully accessed the administrative area.
- The attacker then accessed `/admin/blackout`, resulting in the shutdown of the power generator.

After identifying the relevant packet, I selected it and examined the Packet Details pane. By expanding the **Hypertext Transfer Protocol (HTTP)** section, I was able to inspect the request details, including the User-Agent field and an `Authorization: Basic` header containing authentication information.

This demonstrated how HTTP Basic Authentication credentials can be exposed when transmitted over an unencrypted HTTP connection. Basic Authentication uses Base64 encoding, which is not encryption and can be decoded to recover the original credentials.

This sequence of observations helped establish how the attacker accessed the administrative interface and interacted with the generator control system.

## Findings and Observations

The packet capture provided evidence of the attacker's interaction with the generator control system.

Key observations included:

- An IP address outside the addressing scheme used by most of the challenge systems.
- HTTP requests targeting the administrative interface.
- An initial unsuccessful authentication attempt followed by a successful authenticated request.
- An HTTP Basic Authentication header containing exposed authentication information.
- A subsequent request to the generator shutdown endpoint.

Examining the packet details made it possible to identify the User-Agent and authentication mechanism associated with the attacker's communications.

## Challenges and Troubleshooting

No significant technical issues were encountered during the exercise. The provided training capture offered an opportunity to become familiar with Wireshark before analyzing the investigation capture.

## Lessons Learned

### 1. Understanding Normal Network Behavior

Understanding what constitutes normal network traffic is essential when identifying potentially suspicious activity.

During this investigation, most systems used IP addresses within the `10.x.x.x` private address range. The presence of a communicating address using a `198.x.x.x` address stood out as an anomaly and prompted further investigation.

This reinforced the importance of establishing a baseline of expected network behavior. Without familiarity with the normal network environment, unusual activity may go unnoticed.

An unexpected IP address is not necessarily malicious, but it can be a useful indicator for further investigation.

### 2. The Security Importance of HTTPS

The investigation demonstrated how credentials transmitted through unencrypted HTTP can be exposed in a packet capture.

The attacker used HTTP Basic Authentication, which relies on Base64 encoding rather than encryption. As a result, the authentication information was readable through Wireshark.

If the communication had used properly configured HTTPS, the HTTP headers and authentication credentials would normally have been protected by TLS encryption while in transit. An analyst capturing the encrypted network traffic would not ordinarily be able to read those credentials directly from the packet details.

This reinforced the importance of using encrypted communication protocols to protect sensitive information.

### Key Takeaway

Effective network analysis requires both an understanding of normal network behavior and the ability to recognize when sensitive information is exposed through insecure communication. Tools such as Wireshark help analysts investigate suspicious activity and understand how security weaknesses can be exploited.

## References

- [Wireshark](https://www.wireshark.org/)
- [TryHackMe](https://tryhackme.com/)

---

*This documentation demonstrates personal learning and technical understanding. Challenge flags, credentials, sensitive information, and platform-restricted solutions are excluded.*
