# AWS EFS Shared Storage Demo

## Project Overview

This project demonstrates Amazon Elastic File System (EFS) integration with multiple EC2 instances.

Two EC2 instances were launched and connected to a shared EFS file system. The project verifies real-time file sharing between servers by creating directories and files from one instance and accessing them from another.

---

## Architecture

EC2 Instance 1 ↔ Amazon EFS ↔ EC2 Instance 2

Both servers access the same shared file system using NFS.

---

## Services Used

* Amazon EC2
* Amazon EFS
* Security Groups
* NFS Protocol
* PuTTY

---

## Implementation Steps

### Step 1: Launch EC2 Instances

Created two Amazon Linux EC2 instances:

* EFS-Instance1
* EFS-Instance2

---

### Step 2: Verify Local Storage

Created a test directory on Instance1.

Observed that the directory was not visible on Instance2 because local storage is isolated.

---

### Step 3: Create Amazon EFS

Created an Amazon EFS file system from AWS Management Console.

---

### Step 4: Mount EFS

Mounted the EFS file system on both EC2 instances using the NFS mount command.

---

### Step 5: Verify Shared Storage

Created a directory from Instance2 and verified that it appeared instantly on Instance1.

---

### Step 6: Verify File Synchronization

Created a file and added content from Instance1.

Verified the same content from Instance2.

Content:

THIS IS MY EFS CLASS

---

## Key Learnings

* Amazon EFS Setup
* Shared File Storage
* NFS Mounting
* Multi-Instance File Access
* High Availability Storage Concepts
* EFS vs EBS

---

## Outcome

Successfully implemented a shared storage solution using Amazon EFS and verified real-time file synchronization between multiple EC2 instances.
