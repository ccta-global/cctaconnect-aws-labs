# Amazon EC2 (Elastic Compute Cloud) — Complete Guide (Basics → Enterprise → Interview)

> Comprehensive, student-friendly reference covering EC2 compute fundamentals, instance families, AMIs, storage (EBS vs. Instance Store vs. EFS), security (IMDSv2 & SSM Session Manager), purchasing models, placement groups, High Availability & Auto Scaling, architecture diagrams, end-to-end AWS CLI labs, and interview Q&A.

---

## Table of Contents
1. What is Amazon EC2? (The Simple Mental Model)
2. EC2 Instance Families & Naming Convention
3. AMIs, Instance Lifecycle & User Data Bootstrapping
4. Storage Options: EBS vs. Instance Store vs. EFS
5. Security: Key Pairs, Security Groups, IAM Roles & IMDSv2
6. EC2 Purchasing Models & FinOps Optimization
7. Placement Groups (Cluster, Partition, Spread)
8. Scaling & High Availability (ELB + Auto Scaling Groups)
9. Observability, Patching & Day-2 Operations
10. Enterprise Reference Architectures & Diagrams
11. Industry Use Cases
12. Common Mistakes & Real-World Incidents
13. Complete Hands-on Practical Labs (All AWS CLI Commands)
14. Interview Questions & Answers (Top Scenarios)
15. One-Page Cheat Sheet
16. Suggested Teaching Session Flow

---

## 1. What is Amazon EC2? (The Simple Mental Model)

**Amazon Elastic Compute Cloud (EC2)** provides **resizable virtual servers (instances)** in the cloud. Instead of buying physical servers, racking them in a data center, and waiting weeks, you rent virtual compute capacity by the second/hour and scale it up or down in minutes.

### The Real-World Analogy (For Students)
Think of **Amazon EC2** like renting a fully furnished apartment or co-working desk:
* **EC2 Instance** = The rented virtual computer (CPU + RAM + Network card).
* **Instance Type** = Choosing the size/style of the room (a compact studio for a small blog vs. a massive warehouse with GPUs for AI training).
* **AMI (Amazon Machine Image)** = The pre-installed blueprint (OS + pre-packaged software, like Windows, Ubuntu, or Amazon Linux 2023).
* **EBS Volume** = Your external USB/SSD hard drive attached to the computer—even if you replace the computer, your hard drive stays safe.
* **Instance Store** = The whiteboard on the desk—super fast to write on, but wiped completely clean the moment you check out (stop/terminate the instance).
* **Security Group** = The firewall/bouncer controlling which ports (`22`, `80`, `443`) are open.

### Key Characteristics
* **IaaS (Infrastructure as a Service)**: You manage the guest OS, runtime, patches, and application; AWS manages the physical hardware, hypervisor (**AWS Nitro System**), power, and networking.
* **AZ-specific resource**: Every EC2 instance is launched inside **one specific subnet** in **one Availability Zone**.
* **Per-second billing**: Linux/Ubuntu/Amazon Linux instances bill **per second** (60-second minimum).

---

## 2. EC2 Instance Families & Naming Convention

### Decoding an Instance Name: `m7g.2xlarge`
Every EC2 instance type follows a predictable pattern: **`[Family][Generation][Processor/Capability].[Size]`**
* **`m`** = **Instance Family** (General Purpose)
* **`7`** = **Generation** (7th generation — newer generations offer better price/performance)
* **`g`** = **Processor / Hardware Attribute**:
  * `g` = **AWS Graviton** (ARM64 processor — up to 40% better price-performance!)
  * `i` = Intel processor
  * `a` = AMD EPYC processor
  * `d` = Locally attached NVMe Instance Store
  * `n` = High network bandwidth (up to 100+ Gbps)
* **`2xlarge`** = **Size** (vCPUs and RAM double with each step: `nano`, `micro`, `small`, `medium`, `large`, `xlarge`, `2xlarge`, `4xlarge`...).

### The 5 Core Instance Families (Memorize for Interviews)

| Family | Prefix Examples | Hardware Ratio | Best Use Cases |
|---|---|---|---|
| **General Purpose** | `t3`, `t4g`, `m6i`, `m7g` | Balanced CPU, RAM, and network | Web servers, microservices, APIs, dev/test (`t`-series uses burstable CPU credits) |
| **Compute Optimized** | `c6i`, `c7g`, `c7a` | High vCPU-to-RAM ratio | Batch processing, high-traffic web/API tiers, gaming servers, video encoding |
| **Memory Optimized** | `r6i`, `r7g`, `x2idn`, `u-*` | High RAM-to-vCPU ratio | In-memory caches (Redis/Memcached), relational/NoSQL DBs, SAP HANA, real-time analytics |
| **Storage Optimized** | `i4i`, `d3`, `im4gn` | High local NVMe SSD IOPS / throughput | Distributed NoSQL (Cassandra, MongoDB), Elasticsearch/OpenSearch, data warehouses |
| **Accelerated Computing** | `p5`, `g5`, `g6`, `inf2`, `trn1` | Hardware GPUs / AWS Inferentia & Trainium | LLM/AI model training & inference, 3D rendering, autonomous driving simulations |

> **Pro Tip on `T`-Series Burstable Instances (`t3.micro`, `t4g.small`)**: They accumulate **CPU Credits** when idle and spend them during traffic spikes. By default, **T3/T4g Unlimited** allows bursting above baseline even when credits hit zero (for a small per-vCPU-hour fee)—watch out for runaway CPU loops on T-series instances!

---

## 3. AMIs, Instance Lifecycle & User Data Bootstrapping

### Amazon Machine Image (AMI)
An AMI is an immutable template containing:
1. Root volume snapshot (OS + pre-installed packages).
2. Launch permissions (public, private to your account, or shared with specific AWS accounts).
3. Block device mappings (which EBS volumes to attach at launch).
* **Regional scope**: AMIs live in a single Region; to use one in another Region, you must **copy the AMI** across Regions.
* **Golden AMI Pipeline**: Enterprises use **EC2 Image Builder** to automatically bake hardened, pre-patched AMIs so Auto Scaling instances boot in seconds without downloading packages at runtime.

### EC2 Instance Lifecycle States (Crucial Billing & IP Rules)

| Action | Billing (Compute) | EBS Root Volume | Private IPv4 | Public IPv4 (Auto-assigned) | Instance Store |
|---|---|---|---|---|---|
| **Running** | Billed/sec | Attached & billed | Retained | Assigned | Active |
| **Stop** *(EBS-backed only)* | **$0 (Stopped)** | **Retained & billed** | **Retained** | **Released!** *(Use Elastic IP to keep)* | **Wiped!** |
| **Start** | Billed/sec | Attached | Retained | New dynamic Public IP assigned | Fresh empty disk |
| **Reboot** | Continuous | Attached | **Retained** | **Retained** | **Retained** |
| **Hibernate** | **$0 (Stopped)** | RAM saved to EBS root | Retained | Released | Wiped |
| **Terminate** | **$0 (Deleted)** | Deleted by default (`DeleteOnTermination`) | Released | Released | **Wiped!** |

### EC2 User Data (Bootstrapping)
* A shell script (or cloud-init directive) passed at launch that executes **with `root` privileges** during the **very first boot** (`#!/bin/bash`).
* Used to install software, pull configuration files, or register the node with a cluster.
* Logs are written to `/var/log/cloud-init-output.log` (essential for debugging failed bootstrap scripts).

---

## 4. Storage Options: EBS vs. Instance Store vs. EFS

| Feature | Amazon EBS (Elastic Block Store) | EC2 Instance Store | Amazon EFS (Elastic File System) |
|---|---|---|---|
| **Storage Type** | Network-attached Block Storage | Physically attached local NVMe SSD | Shared Managed NFS File System |
| **Scope / AZ** | **Single AZ** (must match instance AZ) | Tied to physical host hardware | **Multi-AZ** across the entire Region |
| **Persistence** | Survives Stop/Start; independent lifecycle | **Ephemeral** (lost on Stop, Terminate, or host failure) | Persistent shared storage |
| **Multi-Instance Attach** | Typically 1 EC2 (`Multi-Attach` on `io2` only) | 1 EC2 only | **Thousands of EC2s simultaneously** |
| **Best Use Case** | OS boot disks, databases, persistent apps | Scratch space, buffers, caches, temporary queues | Shared CMS files, home directories, container shares |

### EBS Volume Types Quick Guide
* **`gp3` (General Purpose SSD — Default Choice)**: Baseline **3,000 IOPS** and **125 MB/s** included free regardless of size; scales independently up to 16,000 IOPS and 1,000 MB/s (~20% cheaper than legacy `gp2`).
* **`io2` Block Express (Provisioned IOPS SSD)**: Sub-millisecond latency, **99.999% durability**, up to 256,000 IOPS—for mission-critical SAP/Oracle/SQL databases.
* **`st1` (Throughput Optimized HDD)** & **`sc1` (Cold HDD)**: Low-cost magnetic disks for sequential big-data workloads (cannot be boot volumes).
* **EBS Snapshots**: Incremental point-in-time backups stored in **Amazon S3** (managed behind the scenes). Can be copied across Regions for DR and automated via **Amazon Data Lifecycle Manager (DLM)**.

---

## 5. Security: Key Pairs, Security Groups, IAM Roles & IMDSv2

### 1. Replacing SSH Keys with AWS Systems Manager (SSM) Session Manager
* **Legacy approach**: Opening port `22` (SSH) or `3389` (RDP) to the internet and managing `.pem` private keys.
* **Modern Enterprise Standard**: Keep port `22` completely closed! Attach an IAM Role with `AmazonSSMManagedInstanceCore` and connect via **SSM Session Manager** over outbound HTTPS (`443`)—giving you browser/CLI shell access, IAM authentication, and full session audit logs in CloudTrail/S3 without a single open inbound port or Bastion host.

### 2. IAM Instance Profiles (Never Store Access Keys on EC2!)
* Attach an **IAM Role** (via an Instance Profile) directly to the EC2 instance so applications automatically fetch temporary, auto-rotating credentials via the SDK. Never hardcode `AWS_ACCESS_KEY_ID` inside `.env` files on EC2.

### 3. IMDSv2 (Instance Metadata Service Version 2)
* Applications on EC2 query `http://169.254.169.254/latest/meta-data/` to discover instance ID, AZ, IP, and IAM role credentials.
* **IMDSv1** used simple `GET` requests—vulnerable to **SSRF (Server-Side Request Forgery)** attacks where an attacker tricks a web app into leaking IAM credentials.
* **IMDSv2 (Mandatory Production Standard)** requires a session-oriented **`PUT` request with a `X-aws-ec2-metadata-token-ttl-seconds` header** and enforces a hop limit of `1`—blocking SSRF and open-proxy credential theft. Always enforce `HttpTokens=required`.

---

## 6. EC2 Purchasing Models & FinOps Optimization

| Purchasing Model | Discount vs. On-Demand | Commitment | Best For |
|---|---|---|---|
| **On-Demand** | 0% (Baseline) | None; pay per second | Unpredictable short-term workloads, initial dev/test |
| **Savings Plans** *(Compute / EC2 Instance)* | Up to **66%–72%** | Commit to `$/hour` spend for 1 or 3 years | Steady-state baseline compute (Compute SP automatically covers EC2, Fargate, and Lambda across families/Regions!) |
| **Reserved Instances (RIs)** | Up to **72%** | Commit to specific instance attributes for 1 or 3 years | Predictable steady-state workloads or **zonal capacity reservations** |
| **Spot Instances** | Up to **90% off** | None — AWS can reclaim with a **2-minute warning** | Stateless batch jobs, CI/CD runners, big data (Spark/EMR), fault-tolerant web tiers |
| **Dedicated Hosts / Instances** | Premium pricing | Dedicated physical server | Bring-Your-Own-License (BYOL) per-socket/core software (Windows/SQL/Oracle) or strict compliance |

> **FinOps Pro Tip**: Migrate compatible Linux/container/Python/Node/Java workloads from x86 (`m6i`/`c6i`) to **AWS Graviton (`m7g`/`c7g`)** + **Compute Savings Plans** for an instant **30%–50%+ cost reduction** with higher performance.

---

## 7. Placement Groups (Controlling Physical Hardware Layout)

| Strategy | How AWS Places Instances | Max Instances | Best Use Case |
|---|---|---|---|
| **Cluster** | Packed tightly together on the **same rack** in a **single AZ** (10–100+ Gbps low-latency networking) | Unlimited | High-Performance Computing (HPC), tightly coupled ML training, low-latency trading |
| **Partition** | Spread across **distinct logical partitions** (separate racks/power/network) — up to **7 partitions per AZ** | Hundreds | Distributed big-data systems with rack-aware replication (HDFS, Apache Kafka, Cassandra) |
| **Spread** | Each instance placed on **completely distinct underlying hardware** | **Max 7 running instances per AZ** | Small set of critical single-points-of-failure where hardware isolation is mandatory |

---

## 8. Scaling & High Availability (ELB + Auto Scaling Groups)

* **Launch Template**: Versioned configuration blueprint defining AMI, instance type, security groups, key pair/IAM role, EBS volumes, and User Data (replaces legacy Launch Configurations).
* **Auto Scaling Group (ASG)**: Automatically launches or terminates EC2 instances across multiple Availability Zones based on:
  * **Target Tracking Scaling** (e.g., maintain average CPU at 50% or ALB RequestCountPerTarget at 1,000).
  * **Step / Simple Scaling** (CloudWatch alarm thresholds).
  * **Scheduled Scaling** (scale up at 8:30 AM before business hours).
  * **Predictive Scaling** (ML forecasts recurring daily/weekly traffic spikes and pre-warms instances).
* **Elastic Load Balancing (ELB)**:
  * **ALB (Application Load Balancer — Layer 7)**: HTTP/HTTPS routing by URL path (`/api/*`), host header, gRPC, WebSockets, WAF integration.
  * **NLB (Network Load Balancer — Layer 4)**: Ultra-low latency TCP/UDP/TLS, millions of requests/sec, static Elastic IPs per AZ.

---

## 9. Observability, Patching & Day-2 Operations

* **Amazon CloudWatch Agent**: Built-in hypervisor metrics only see CPU, Disk I/O, and Network. You **must install the CloudWatch Agent** to monitor **Memory (RAM) utilization** and **Disk space (`/` free %)**!
* **AWS Systems Manager Fleet Manager & Patch Manager**: Automates OS security patching across thousands of EC2 instances during maintenance windows with zero SSH exposure.
* **EC2 Instance Recovery (Auto Recovery)**: CloudWatch status-check alarm (`StatusCheckFailed_System`) automatically migrates an instance onto healthy underlying hardware while keeping its Instance ID, Private IP, Elastic IP, and EBS volumes intact.

---

## 10. Enterprise Reference Architectures & Diagrams

### 10.1 Highly Available Auto-Scaling Web Architecture (Multi-AZ)
Distributes traffic across two Availability Zones using an Application Load Balancer, private Auto Scaling EC2 instances, SSM Session Manager (no Bastion/SSH), and Multi-AZ RDS.

```mermaid
flowchart TB
    Users((Users / HTTPS)) --> R53[Route 53 + AWS WAF]
    R53 --> ALB[Application Load Balancer<br/>Public Subnets AZ-A & AZ-B]

    subgraph VPC["Production VPC (10.0.0.0/16)"]
        subgraph AZ1["Availability Zone A"]
            EC2_1["EC2 App Node 1 (Private)<br/>IMDSv2 + IAM Role + SSM"]
            DB1[(RDS Primary)]
        end

        subgraph AZ2["Availability Zone B"]
            EC2_2["EC2 App Node 2 (Private)<br/>IMDSv2 + IAM Role + SSM"]
            DB2[(RDS Standby)]
        end

        ASG["Auto Scaling Group<br/>(Target Tracking CPU 50% + Mixed On-Demand/Spot)"]
        VPCE["Interface VPC Endpoints<br/>(SSM, KMS, Secrets Manager)"]
    end

    ALB --> EC2_1 & EC2_2
    ASG -.->|Manages Capacity| EC2_1 & EC2_2
    EC2_1 & EC2_2 --> DB1
    DB1 -.->|Sync Replication| DB2
    EC2_1 & EC2_2 <-->|Private Admin & Secrets| VPCE
```

### 10.2 Fault-Tolerant Batch / Spot Fleet Processing Pipeline
Combines SQS queue depth scaling with EC2 Spot Instances and graceful 2-minute interruption handling.

```mermaid
flowchart LR
    Producer[Upstream Services] --> SQS[(Amazon SQS Queue)]
    SQS -->|QueueDepthPerInstance Metric| ASG[EC2 Auto Scaling Group<br/>Capacity-Optimized Spot]
    ASG --> Worker["EC2 Graviton Spot Workers (c7g)<br/>Listens to IMDSv2 Spot Notice"]
    Worker -->|Checkpoint & Drain on 2-min Warning| S3[(Amazon S3 Output Bucket)]
```

---

## 11. Industry Use Cases

| Industry | Enterprise EC2 Architecture | Key EC2 Features Used |
|---|---|---|
| **E-Commerce & Retail** | Auto-scaling web/API storefronts handling Black Friday traffic spikes | ALB + ASG Predictive Scaling, Graviton (`m7g`/`c7g`), Compute Savings Plans |
| **Financial Services & Trading** | Low-latency matching engines & quantitative risk simulations | Cluster Placement Groups, Enhanced Networking (ENA), `c7i`/`r7i` instances |
| **AI / ML & Biotech** | Distributed LLM fine-tuning, inference endpoints, and genomics pipelines | `p5`/`g6`/`inf2` GPU instances, Instance Store NVMe scratch disks, Spot Fleets |
| **Enterprise ERP & Legacy Lift-and-Shift** | SAP HANA, Oracle DB, and Windows Server workloads requiring BYOL licensing | High-memory `x2idn`/`u-*` instances, Dedicated Hosts, `io2` Block Express |

---

## 12. Common Mistakes & Real-World Incidents

1. **Opening SSH (`0.0.0.0/0:22`) to the Internet**: Automated bots scan port 22 within seconds of launch. Always use **SSM Session Manager** (or restrict SSH strictly to a corporate VPN CIDR).
2. **Expecting Memory (RAM) metrics in default CloudWatch**: Default EC2 metrics do **not** include RAM or OS disk usage—you must install and configure the **CloudWatch Agent**.
3. **Leaving IMDSv1 enabled**: Exposes EC2 IAM role credentials to SSRF vulnerabilities in web applications. Enforce `HttpTokens=required` (IMDSv2) via Launch Templates and SCPs.
4. **Relying on dynamic Public IPs across Stop/Start**: Stopping an EC2 instance releases its auto-assigned public IPv4 address. Always use an **Elastic IP** or put instances behind an **ALB / Route 53 DNS**.
5. **Using legacy `gp2` instead of `gp3` EBS volumes**: `gp2` ties IOPS to volume size (forcing teams to over-provision disk GB just to get IOPS) and costs ~20% more than `gp3`.

---

## 13. Complete Hands-on Practical Labs (All AWS CLI Commands)

Every lab below is self-contained and executable end-to-end using **AWS CLI v2**.

### Lab 0: Environment Variables & Latest Amazon Linux 2023 AMI Lookup
```bash
export AWS_REGION="ap-south-1"
export VPC_ID=$(aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query 'Vpcs[0].VpcId' --output text)
export SUBNET_ID=$(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query 'Subnets[0].SubnetId' --output text)

# Dynamically fetch the latest Amazon Linux 2023 x86_64 AMI ID via SSM Parameter Store
export AMI_ID=$(aws ssm get-parameter \
  --name "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64" \
  --query 'Parameter.Value' --output text)
echo "Using AMI: $AMI_ID in VPC: $VPC_ID / Subnet: $SUBNET_ID"
```

---

### Lab 1: IAM Role for SSM (Zero-SSH), Security Group & User Data Launch
```bash
# 1. Create IAM Role allowing EC2 to connect via AWS Systems Manager (SSM)
cat << 'EOF' > ec2-trust.json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOF

aws iam create-role --role-name "EC2-SSM-Lab-Role" --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name "EC2-SSM-Lab-Role" \
  --policy-arn "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"

aws iam create-instance-profile --instance-profile-name "EC2-SSM-Lab-Profile"
aws iam add-role-to-instance-profile \
  --instance-profile-name "EC2-SSM-Lab-Profile" \
  --role-name "EC2-SSM-Lab-Role"
sleep 10  # Allow IAM eventual propagation

# 2. Create Security Group allowing HTTP (80) only (No Port 22 SSH needed!)
SG_ID=$(aws ec2 create-security-group \
  --group-name "ec2-web-lab-sg" \
  --description "Allow HTTP only, SSM for shell" \
  --vpc-id "$VPC_ID" \
  --query 'GroupId' --output text)

aws ec2 authorize-security-group-ingress --group-id "$SG_ID" --protocol tcp --port 80 --cidr 0.0.0.0/0

# 3. Create User Data Bootstrap Script (Installs Nginx & queries IMDSv2 token)
cat << 'EOF' > userdata.sh
#!/bin/bash
dnf update -y
dnf install -y nginx
TOKEN=$(curl -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
INSTANCE_ID=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/meta-data/instance-id)
AZ=$(curl -H "X-aws-ec2-metadata-token: $TOKEN" -s http://169.254.169.254/latest/meta-data/placement/availability-zone)
echo "<h1>Hello from EC2: $INSTANCE_ID in $AZ (IMDSv2 Secured!)</h1>" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
EOF

# 4. Launch t3.micro with gp3 root volume & IMDSv2 strictly enforced (HttpTokens=required)
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id "$AMI_ID" \
  --instance-type t3.micro \
  --subnet-id "$SUBNET_ID" \
  --security-group-ids "$SG_ID" \
  --iam-instance-profile Name="EC2-SSM-Lab-Profile" \
  --user-data file://userdata.sh \
  --metadata-options "HttpTokens=required,HttpPutResponseHopLimit=1,HttpEndpoint=enabled" \
  --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeSize":10,"VolumeType":"gp3","Encrypted":true,"DeleteOnTermination":true}}]' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=Prod-Web-Lab}]' \
  --query 'Instances[0].InstanceId' --output text)

echo "Waiting for Instance $INSTANCE_ID to enter running state..."
aws ec2 wait instance-running --instance-ids "$INSTANCE_ID"

PUBLIC_IP=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
echo "Instance Running! Test HTTP: http://$PUBLIC_IP"
```

---

### Lab 2: Connect via SSM Session Manager (No SSH Key!)
```bash
# Start an interactive shell session directly through AWS SSM
aws ssm start-session --target "$INSTANCE_ID"
```

---

### Lab 3: EBS Volume Operations, Live Resize & Snapshot Backup
```bash
# 1. Discover the instance's Availability Zone
INSTANCE_AZ=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].Placement.AvailabilityZone' --output text)

# 2. Create an encrypted 5 GB gp3 EBS data volume in the SAME AZ
VOL_ID=$(aws ec2 create-volume \
  --availability-zone "$INSTANCE_AZ" \
  --size 5 \
  --volume-type gp3 \
  --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=App-Data-Vol}]' \
  --query 'VolumeId' --output text)

aws ec2 wait volume-available --volume-ids "$VOL_ID"

# 3. Attach EBS Volume to the running EC2 instance
aws ec2 attach-volume --volume-id "$VOL_ID" --instance-id "$INSTANCE_ID" --device /dev/sdf
aws ec2 wait volume-in-use --volume-ids "$VOL_ID"

# 4. Zero-downtime live resize from 5 GB -> 10 GB and boost IOPS to 4000
aws ec2 modify-volume --volume-id "$VOL_ID" --size 10 --iops 4000

# 5. Create a point-in-time EBS Snapshot
SNAP_ID=$(aws ec2 create-snapshot \
  --volume-id "$VOL_ID" \
  --description "Pre-maintenance backup of App-Data-Vol" \
  --query 'SnapshotId' --output text)
echo "Snapshot Created: $SNAP_ID"
```

---

### Lab 4: Bake a Custom Golden AMI & Cleanup Script
```bash
# 1. Create a reusable Golden AMI from the configured EC2 instance (without rebooting)
CUSTOM_AMI=$(aws ec2 create-image \
  --instance-id "$INSTANCE_ID" \
  --name "Golden-Nginx-AL2023-$(date +%Y%m%d-%H%M)" \
  --description "Pre-configured Nginx image with IMDSv2" \
  --no-reboot \
  --query 'ImageId' --output text)
echo "Golden AMI Baking: $CUSTOM_AMI"

# 2. Cleanup Lab Resources
aws ec2 detach-volume --volume-id "$VOL_ID"
aws ec2 wait volume-available --volume-ids "$VOL_ID"
aws ec2 delete-volume --volume-id "$VOL_ID"
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"
aws ec2 delete-security-group --group-id "$SG_ID"
aws iam remove-role-from-instance-profile --instance-profile-name "EC2-SSM-Lab-Profile" --role-name "EC2-SSM-Lab-Role"
aws iam delete-instance-profile --instance-profile-name "EC2-SSM-Lab-Profile"
aws iam detach-role-policy --role-name "EC2-SSM-Lab-Role" --policy-arn "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
aws iam delete-role --role-name "EC2-SSM-Lab-Role"
```

---

## 14. Interview Questions & Answers (Top Scenarios)

**Q1. What happens to your data and IP addresses when you Stop vs. Terminate an EC2 instance?**
* **Stop**: Compute billing stops; **EBS volumes persist** (and remain billed); **Private IP persists**; dynamic **Public IPv4 is released** (unless using an Elastic IP); **Instance Store volumes are wiped**.
* **Terminate**: Instance is permanently deleted; root EBS volume is deleted by default (`DeleteOnTermination=true`); Private and Public IPs are released; Instance Store is wiped.

**Q2. Compare EBS, Instance Store, and EFS.**
* **EBS**: Network-attached block storage scoped to a **single AZ**; persistent; attached to one EC2 at a time (except `io2` Multi-Attach).
* **Instance Store**: Physically attached NVMe SSDs offering the highest IOPS/lowest latency, but **ephemeral** (wiped on stop/terminate/host failure).
* **EFS**: Managed **Multi-AZ NFS file system** that scales elastically and mounts simultaneously onto thousands of EC2 instances.

**Q3. Why is `gp3` almost always preferred over `gp2` for EBS volumes?**
`gp3` decouples storage capacity from performance—providing **3,000 baseline IOPS and 125 MB/s** regardless of disk size at ~20% lower cost per GB than `gp2` (which only grants 3 IOPS per GB).

**Q4. What is IMDSv2 and why is it critical for EC2 security?**
IMDSv2 (Instance Metadata Service v2) requires session-based `PUT` tokens (`X-aws-ec2-metadata-token`) with a TTL and hop limit of 1 before returning instance metadata or IAM role credentials—preventing **SSRF (Server-Side Request Forgery)** vulnerabilities from stealing IAM credentials.

**Q5. How do you give developers shell access to private EC2 instances without opening port 22 or managing SSH keys/Bastion hosts?**
Attach an IAM Role with `AmazonSSMManagedInstanceCore` to the EC2 instances and connect using **AWS Systems Manager (SSM) Session Manager** (over outbound HTTPS `443` or VPC Interface Endpoints), providing IAM-authenticated sessions and full CloudTrail audit logs.

**Q6. Compare Cluster, Partition, and Spread Placement Groups.**
* **Cluster**: Packs instances closely together in a **single AZ** for ultra-low latency and high-bandwidth HPC/ML networking.
* **Partition**: Distributes instances across up to **7 isolated hardware partitions per AZ** for rack-aware big data systems (Kafka, HDFS, Cassandra).
* **Spread**: Places each instance on completely separate physical hardware (capped at **7 running instances per AZ**) for critical fault isolation.

**Q7. Why isn't Memory (RAM) utilization showing up in default EC2 CloudWatch metrics?**
AWS monitors EC2 from the hypervisor layer, which sees CPU, disk I/O, and network traffic—not guest OS memory allocation. You must install the **Amazon CloudWatch Agent** inside the OS to collect RAM and disk space metrics.

**Q8. How do you handle Spot Instance interruptions gracefully in production?**
Listen for the **2-minute Spot Instance Interruption Notice** via IMDSv2 (`http://169.254.169.254/latest/meta-data/spot/instance-action`) or EventBridge, stop pulling new tasks from SQS, finish/checkpoint in-flight work, deregister from the Target Group, and use **Capacity-Optimized** allocation strategy across multiple instance types.

---

## 15. One-Page Cheat Sheet

```text
NAMING:     m7g.2xlarge -> [m=Family][7=Gen][g=Graviton ARM][2xlarge=Size] | Per-second billing (Linux)
FAMILIES:   T/M = General | C = Compute | R/X = Memory | I/D = Storage NVMe | P/G/Inf/Trn = GPU/AI
LIFECYCLE:  Stop = EBS kept, Private IP kept, Public IP released, Instance Store WIPED!
STORAGE:    EBS (1 AZ, block, gp3 = 3000 IOPS free) | Instance Store (ephemeral NVMe) | EFS (Multi-AZ NFS)
SECURITY:   IAM Role (never static keys) | IMDSv2 (PUT token, blocks SSRF) | SSM Session Manager (no port 22!)
PURCHASING: On-Demand | Savings Plans (up to 72%, flexible) | Reserved Instances | Spot (up to 90% off, 2-min notice)
PLACEMENT:  Cluster (1 AZ, HPC low latency) | Partition (7/AZ, Kafka/HDFS) | Spread (max 7/AZ, hardware isolation)
SCALING:    Launch Template + Multi-AZ Auto Scaling Group + ALB (L7) / NLB (L4) + CloudWatch Agent (RAM/Disk)
```

---

## 16. Suggested Teaching Session Flow (≈ 2.5–3 Hours)

| Time | Module | Teaching Aid / Demo |
|---|---|---|
| **0:00–0:25** | EC2 Mental Model, Instance Families & Graviton | **Slides 1–4**: Live AWS Console walkthrough of instance types |
| **0:25–0:55** | AMIs, Lifecycle States & User Data Bootstrapping | **Slides 5–6 + Lab 1**: Launch Nginx server with User Data |
| **0:55–1:25** | Storage Deep Dive: EBS (`gp3`/`io2`), Snapshots, Instance Store, EFS | **Slides 7–8 + Lab 3**: Attach, live-resize & snapshot EBS |
| **1:25–1:40** | *Break & Q&A* | — |
| **1:40–2:10** | Security Hardening: IAM Roles, IMDSv2 & SSM Session Manager | **Slides 9–10 + Lab 2**: Shell into EC2 with port 22 closed |
| **2:10–2:35** | Purchasing Models (Spot/Savings Plans), Placement Groups & ASG | **Slides 11–14**: Architecture whiteboard & Spot interruption flow |
| **2:35–3:00** | Production Gotchas, Golden AMIs & Rapid-Fire Interview Drills | **Slides 15–16 + Lab 4**: Bake Golden AMI & run Q&A quiz |