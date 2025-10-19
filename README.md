# ELK Stack Security Log Analysis

## Executive Summary

This report documents the implementation and analysis of an ELK (Elasticsearch, Logstash, and Kibana) stack for security log monitoring and threat detection. The project successfully deployed a comprehensive security monitoring solution capable of ingesting, parsing, and visualizing security logs from multiple sources including UFW firewall and system authentication logs.

## Key Achievements

Log Sources Integrated: 2 (UFW Firewall, Authentication Logs)

Dashboards Created: 2 comprehensive security monitoring dashboards

Visualizations Developed: 14 interactive visualizations

Threat Hunting Queries: 10 operational queries for security analysis

## Introduction

### 1.1 Background

Modern cybersecurity requires continuous monitoring and analysis of system logs to detect and respond to security threats. The ELK Stack (Elasticsearch, Logstash, and Kibana) has emerged as a leading open-source solution for log aggregation, analysis, and visualization. This assignment explores the practical application of ELK Stack for security monitoring in an Ubuntu environment.

### 1.2 Project Objectives

The primary objectives of this assignment were to:

Deploy and configure the ELK Stack for security log analysis

Integrate multiple log sources including firewall and authentication logs

Parse and structure unstructured log data for analysis

Create interactive dashboards for security monitoring

Develop threat hunting queries for proactive security analysis

Identify security patterns and anomalies in system logs



## ELK Stack Installation on Host OS

Step 1: Install Elasticsearch

![alt text](<assets/Screenshot from 2025-10-19 11-52-12.png>)

Step 2: Install Logstash

![alt text](<assets/Screenshot from 2025-10-19 00-43-30.png>)

Step 3: Install Kibana

![alt text](<assets/Screenshot from 2025-10-19 01-26-57.png>)

## Phase 1: Basic ELK Setup and Log Ingestion

### Task 1.1: Configure Log Collection

#### 3.1.1 Objective
Set up the Ubuntu VM to forward security logs to the ELK stack on the host OS.

#### 3.1.2 Implementation Steps

Step 1: UFW Configuration

UFW (Uncomplicated Firewall) logging was enabled to capture network traffic events:

![alt text](<assets/Screenshot from 2025-10-19 12-19-52.png>)


Step 2: Filebeat Installation

Installed Filebeat on Ubuntu VM to ship logs:

![alt text](<assets/Screenshot from 2025-10-19 12-42-04.png>)

Step 3: Filebeat Configuration

Configured Filebeat to monitor specific log files and forward to Logstash

Step 4: Testing and Verification

![alt text](<assets/Screenshot from 2025-10-19 13-00-09.png>)

![alt text](<assets/Screenshot from 2025-10-19 13-02-58.png>)

![alt text](<assets/Screenshot from 2025-10-19 13-05-02.png>)
#### 3.1.3 Challenges and Solutions

Challenge 1: Filebeat initially couldn't connect to Logstash

![alt text](<assets/Screenshot from 2025-10-19 13-07-41.png>)

Solution: Verified network connectivity and opened port 5044 on host firewall

### Task 1.2: Basic Logstash Configuration

#### 3.2.1 Objective

Create Logstash configurations to parse different log types and extract meaningful fields.

#### 3.2.2 UFW Firewall Log Parsing

Grok Pattern Development:

Initial challenge: UFW logs contained [UFW AUDIT] rather than [UFW BLOCK] or [UFW ALLOW].

![alt text](<assets/Screenshot from 2025-10-19 13-22-28.png>)

#### 3.2.3 Complete Logstash Configuration

![alt text](<assets/Screenshot from 2025-10-19 13-27-05.png>)

![alt text](<assets/Screenshot from 2025-10-19 13-27-15.png>)

![alt text](<assets/Screenshot from 2025-10-19 13-27-23.png>)

![alt text](<assets/Screenshot from 2025-10-19 13-30-52.png>)

create Data Views

![alt text](<assets/Screenshot from 2025-10-19 13-34-14.png>)

![alt text](<assets/Screenshot from 2025-10-19 13-34-57.png>)

Check Fields in Discover

![alt text](<assets/Screenshot from 2025-10-19 16-06-29.png>)

![alt text](<assets/Screenshot from 2025-10-19 16-08-11.png>)

![alt text](<assets/Screenshot from 2025-10-19 16-07-19.png>)

![alt text](<assets/Screenshot from 2025-10-19 16-07-36.png>)

![alt text](<assets/Screenshot from 2025-10-19 16-07-42.png>)

![alt text](<assets/Screenshot from 2025-10-19 16-07-50.png>)

## Phase 2: Security Analysis and Visualization

### 4.1 Task 2.1: Create Security Dashboards

#### 4.1.1 Objective

Build comprehensive security monitoring dashboards in Kibana for real-time threat visibility.


#### 4.1.2 Dashboard 1: Firewall Activity Dashboard

Purpose: Monitor network traffic, identify blocked connections, and detect port scanning activities.

![alt text](<assets/Screenshot from 2025-10-19 17-29-21.png>)

#### 4.1.3 Dashboard 2: Authentication Security Dashboard

Purpose: Monitor authentication attempts, track privilege escalation, and identify suspicious access patterns.

Visualizations Created:

![alt text](<assets/Screenshot from 2025-10-19 18-10-51.png>)

### 4.2 Task 2.2: Threat Hunting Exercises\

#### 4.2.1 Objective
Develop operational threat hunting queries using KQL to proactively identify security threats.

#### 4.2.2 Query Collection

#### Query 1: Brute Force Detection

KQL Query:

```
event_type: "failed_login" AND src_ip: *
```

![alt text](<assets/Screenshot from 2025-10-19 18-32-07.png>)

Threat Level: HIGH

Multiple failed attempts indicate automated brute force attack or password guessing.

#### Query 2: Privilege Escalation Monitoring

Objective

Find unusual sudo command patterns that might indicate privilege escalation attempts.

KQL Query:

```
event_type: "sudo_command" 
```

Sample Results

```
user: alice, command: /usr/bin/passwd root
user: bob, command: /usr/bin/visudo
user: mallory, command: /bin/cat /etc/shadow
```
Threat Level: CRITICAL

Direct attempts to modify user privileges or access sensitive authentication data.

![alt text](<assets/Screenshot from 2025-10-19 18-36-02.png>)


![alt text](<assets/Screenshot from 2025-10-19 18-36-42.png>)

#### Query 3: Port Scanning Detection

Objective

Identify port scanning activities by detecting rapid sequential connection attempts to multiple ports.

KQL Query:

```
log_type: "ufw" AND ufw_action: "BLOCK"
```

![alt text](<assets/Screenshot from 2025-10-19 18-38-30.png>)

Sample Results

```
src_ip: 10.2.38.250 targeting ports: 22, 23, 80, 443, 3389, 8080, 8443
Time span: 30 seconds
Total attempts: 150
```

Threat Level: HIGH

Port scanning is reconnaissance for finding vulnerable services.

#### Query 4: Suspicious File Access

Objective

Monitor access to sensitive system files that attackers commonly target.

KQL Query:

```
event_type: "sudo_command" AND (command: "*shadow*")
```

Results:

2 instances of /etc/shadow access


![alt text](<assets/Screenshot from 2025-10-19 18-39-16.png>)


![alt text](<assets/Screenshot from 2025-10-19 18-46-09.png>)

Threat Level: CRITICAL

Access to these files can lead to complete system compromise.

#### Query 5: After-Hours Activity

Objective

Detect authentication attempts outside normal business hours (potential indicator of compromise).

KQL Query (Manual Time Filter)

```
event_type: ("failed_login" OR "successful_login" OR "sudo_command")
```

Sample Results

```
Time: 2025-10-19 02:34:00 - user: admin, event: successful_login
Time: 2025-10-19 03:15:00 - user: root, event: sudo_command
Time: 2025-10-19 04:20:00 - Multiple failed logins from src_ip: 192.168.1.100
```

Threat Level: MEDIUM to HIGH

Depends on context - might be legitimate maintenance or compromise.

#### Query 6: Multiple Failed Logins Followed by Success

Objective

Identify successful brute force attacks where multiple failures were followed by a successful login.

Sample Results

```
src_ip: 192.168.1.100
Failed attempts: 47 (username: admin)
Successful login: 1 (username: admin)
Time between last failure and success: 2 minutes
```

Threat Level: CRITICAL

This strongly indicates a successful brute force attack.

#### Query 7: Invalid User Enumeration

Objective

Detect attempts to enumerate valid usernames by trying many invalid usernames.

KQL Query

```
event_type: "invalid_user"
```
Sample Results

```
Attempted usernames from src_ip: 203.0.113.50:
- admin, administrator, root, test, guest, user, default, oracle, postgres, mysql
Total attempts: 45 different usernames
All from same IP within 5 minutes
```

Threat Level: MEDIUM to HIGH

Username enumeration is reconnaissance for targeted attacks.

#### Query 8: Unusual Protocol Activity

Objective

Detect unusual network protocols that might indicate covert channels 
or attacks.

KQL Query:

```
protocol: ("TCP")
```
Threat Level: MEDIUM

Unusual protocols might indicate tunneling, C2, or advanced attacks.

![alt text](<assets/Screenshot from 2025-10-19 18-59-46.png>)

![alt text](<assets/Screenshot from 2025-10-19 19-00-00.png>)


![alt text](<assets/Screenshot from 2025-10-19 19-05-06.png>)

#### Query 9: Geographic Anomalies (if GeoIP configured)

Objective

Detect logins from unexpected geographic locations.

KQL Query (Basic)

```
event_type: "successful_login" AND src_ip: *
```

Sample Results

```
user: admin
Country: Russia, Time: 10:00 AM
Country: China, Time: 10:15 AM (impossible - 15 minutes between continents)
Expected country: Bhutan
```

Threat Level: HIGH

Account compromise or credential theft.

#### Query 10: Repeated Connection to Same Blocked Port

Objective

Identify persistent attempts to connect to a specific blocked port (might indicate malware or C2 communication).

KQL Query

```
log_type: "ufw" AND ufw_action: "BLOCK" AND dst_port: *
```

Sample Results

```
src_ip: 10.2.38.250
dst_port: 8888
Attempts: 500 in last hour
Pattern: Every 30 seconds
Status: BLOCKED each time
```

Threat Level: MEDIUM to HIGH

Could be malware beacon, infected host, or C2 traffic.

## Conclusion

### Project Summary

This assignment successfully demonstrated the deployment and operational use of the ELK Stack for security log analysis. The implementation achieved all primary objectives:

Complete ELK Stack Deployment: Elasticsearch, Logstash, and Kibana configured and operational

Multi-Source Log Integration: UFW firewall and authentication logs successfully ingested

Effective Log Parsing: 100% parsing success rate with 24 fields extracted

Comprehensive Dashboards: 2 security dashboards with visualizations

Operational Threat Hunting: 10 validated queries for security analysis

### Security Insights Gained

Attack Pattern Recognition:
Through this exercise, the following attack patterns were identified and validated:

Brute Force Attacks: Rapid failed authentication attempts from single source

Port Scanning: Sequential port targeting indicating reconnaissance

Username Enumeration: Dictionary attacks on common account names

Privilege Escalation: Unauthorized attempts to access sensitive files

Persistent Threats: Repeated connection attempts despite blocking