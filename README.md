# Offline UPI – Distributed Payment System

## Overview

Offline UPI is a proof-of-concept distributed payment system built using Java Spring Boot that enables users to initiate digital payments even without internet connectivity.

Instead of requiring a direct connection to the bank server, transaction requests are securely propagated through nearby devices acting as relay nodes. Any relay node with internet access can forward the encrypted transaction to the bank server for processing.

This project demonstrates practical applications of Distributed Systems, Cryptography, Secure Communication, and Financial Transaction Processing.

---

## Problem Statement

Modern UPI applications such as PhonePe, Google Pay, and Paytm rely heavily on:

* Internet Connectivity
* Bank Server Availability
* Real-Time Network Access

When users lose internet connectivity, payment transactions fail immediately, making digital payments unreliable in remote areas, crowded events, disaster zones, and network outage situations.

---

## Proposed Solution

The system introduces a distributed transaction relay network where nearby devices help forward payment requests to the bank server.

### Workflow

1. User initiates a transaction without internet access.
2. Transaction data is encrypted using Hybrid Encryption.
3. Nearby devices receive the encrypted transaction packet.
4. A relay node with internet connectivity forwards the request.
5. The bank validates and processes the transaction.
6. Transaction confirmation is returned to the sender.

---

## System Architecture

```text
Sender (Offline)
       |
       v
Nearby Relay Nodes
       |
       v
Internet Connected Node
       |
       v
    Bank Server
       |
       v
Transaction Confirmation
```

---

## Key Features

### Secure Transaction Processing

* Hybrid Encryption (RSA + AES)
* Secure key exchange
* End-to-end encrypted transaction packets

### Duplicate Transaction Prevention

* Unique Transaction IDs
* Idempotency Mechanism
* Safe transaction execution

### Replay Attack Protection

* Time-To-Live (TTL) validation
* Automatic request expiration
* Secure packet lifecycle management

### Data Integrity Verification

* SHA Hashing
* Tamper detection
* Transaction integrity checks

### Distributed Communication

* Peer-to-Peer Relay Architecture
* Gossip Protocol Inspired Communication
* Fault-Tolerant Transaction Routing

---

## Technical Challenges & Solutions

### 1. Secure Data Transmission

#### Challenge

Relay nodes should not be able to read sensitive transaction information.

#### Solution

* AES encrypts transaction payloads.
* RSA encrypts AES keys.
* Only the bank server can decrypt the original data.

---

### 2. Duplicate Transaction Processing

#### Challenge

Multiple relay nodes may forward the same transaction request.

#### Solution

* Generate a unique transaction identifier.
* Maintain processed transaction records.
* Ignore duplicate requests using idempotency checks.

---

### 3. Replay Attacks

#### Challenge

An attacker may resend previously captured transaction packets.

#### Solution

* Attach TTL metadata to every transaction.
* Expired packets are automatically rejected.

---

### 4. Transaction Tampering

#### Challenge

Relay nodes may attempt to modify transaction details.

#### Solution

* Generate a SHA-based transaction hash.
* Verify hash integrity before processing.
* Reject altered transactions immediately.

---

## Technology Stack

### Backend

* Java 21
* Spring Boot
* Spring Security
* Maven

### Security

* RSA Encryption
* AES Encryption
* SHA Hashing

### Data Structures

* HashMap (Idempotency Tracking)
* Queue-Based Message Processing

### Core Concepts

* Distributed Systems
* Peer-to-Peer Communication
* Gossip Protocol
* Fault Tolerance
* Secure Communication

---

## Future Enhancements

* Bluetooth Low Energy (BLE) Communication
* Mesh Networking Support
* Mobile Application Integration
* Offline QR Code Payments
* Multi-Bank Integration
* Blockchain-Based Validation Layer

---

## Learning Outcomes

This project provided practical experience in:

* Distributed System Design
* Secure Financial Transaction Processing
* Cryptography Fundamentals
* Spring Boot Backend Development
* Scalability and Fault Tolerance
* Secure Communication Protocols

---

## Author

**Abhishekh Vishwakarma**

B.E. Information Technology
Java Backend Developer | Spring Boot Enthusiast | Distributed Systems Learner
