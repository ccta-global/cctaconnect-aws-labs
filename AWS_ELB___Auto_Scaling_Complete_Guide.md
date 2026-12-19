# AWS Elastic Load Balancing (ELB) & Auto Scaling Groups (ASG) — Complete Guide

> Comprehensive, student-friendly reference covering ALB, NLB, GWLB, Target Groups, Health Checks, Sticky Sessions, SSL/TLS Termination, Launch Templates, Scaling Policies, Cooldowns, Lifecycle Hooks, Mermaid architecture diagrams, complete AWS CLI practical labs, and senior interview Q&A.

---

## Table of Contents
1. What are ELB & Auto Scaling? (The Restaurant Analogy)
2. The 3 AWS Load Balancer Types (ALB vs. NLB vs. GWLB)
3. Core ELB Concepts: Listeners, Target Groups, Rules & Health Checks
4. Critical ELB Production Features (Cross-Zone, Sticky Sessions, Connection Draining, SNI)
5. What is EC2 Auto Scaling? (Launch Templates & ASG Mechanics)
6. Auto Scaling Policies Compared (Target Tracking, Step, Simple, Scheduled, Predictive)
7. Cooldown Periods, Instance Warmup & Lifecycle Hooks
8. Enterprise Reference Architectures & Diagrams
9. Common Mistakes & Real-World Incidents
10. Complete Hands-on Practical Labs (All AWS CLI Commands)
11. Interview Questions & Answers (Top Scenarios)
12. One-Page Cheat Sheet

---

## 1. What are ELB & Auto Scaling? (The Restaurant Analogy)

Think of your web application as a busy **restaurant**:
* **EC2 Instances** = The **chefs** in the kitchen cooking orders.
* **Elastic Load Balancer (ELB)** = The **host at the front desk** greeting customers and distributing orders evenly among available chefs so nobody gets overwhelmed. If one chef gets sick (fails a health check), the host stops sending them orders immediately.
* **Auto Scaling Group (ASG)** = The **restaurant manager** watching the queue. When orders surge on Friday night, the manager calls in extra chefs automatically (*Scale Out*). When it's quiet at 3 AM, the manager sends extra chefs home to save money (*Scale In*).

---

## 2. The 3 AWS Load Balancer Types

| Feature | Application Load Balancer (ALB) | Network Load Balancer (NLB) | Gateway Load Balancer (GWLB) |
|---|---|---|---|
| **OSI Layer** | **Layer 7** (HTTP / HTTPS / gRPC / WebSockets) | **Layer 4** (TCP / UDP / TLS) | **Layer 3** (IP Packets / GENEVE port 6081) |
| **Routing Logic** | URL path (`/api/*`), Host header (`admin.site.com`), HTTP headers, query strings | IP protocol, source/dest IP & port | Transparent bump-in-the-wire for third-party firewalls/IDS |
| **Static IP** | Dynamic DNS name (no static IP) | **1 Static Elastic IP per AZ** | N/A |
| **Latency & Scale** | Low latency; great for web/microservices | **Ultra-low latency**; millions of req/sec | Transparent packet inspection |
| **Target Types** | EC2, IP, **Lambda**, ECS/EKS | EC2, IP, **ALB** | EC2 / IP (virtual appliances) |
| **Best Use Case** | Microservices, REST APIs, SPAs, WAF | Gaming, IoT, financial trading, private links | Inline network firewalls, DDoS/IDS appliances |

*(Note: Classic Load Balancer `CLB` is legacy—always choose ALB or NLB for new architectures.)*

---

## 3. Core ELB Concepts

* **Listener**: Checks for connection requests from clients on a specific protocol and port (e.g., `HTTPS:443`).
* **Listener Rules** *(ALB)*: Evaluate incoming requests in priority order (e.g., `IF Path is /api/* THEN forward to api-tg`).
* **Target Group (TG)**: A logical group of registered backends (`EC2`, `IP`, `Lambda`, or `ALB`). One ALB can route to many Target Groups.
* **Health Checks**: Periodic probes sent by the ELB to each target (e.g., `GET /health` expecting HTTP `200`).
  * `HealthyThresholdCount`: Consecutive successes required before marking a target healthy.
  * `UnhealthyThresholdCount`: Consecutive failures required before draining traffic away.
* **Security Group vs. Client IP**:
  * **ALB**: Sees the ALB's Security Group as the source to your EC2 instances. Client IP is preserved in the **`X-Forwarded-For`** HTTP header.
  * **NLB**: Preserves the original client source IP by default (for EC2/instance targets).

---

## 4. Critical ELB Production Features

1. **Cross-Zone Load Balancing**:
   * Distributes traffic evenly across **all registered targets in all enabled AZs**, not just within the AZ where the request arrived.
   * **ALB**: **Enabled by default** (free, no inter-AZ data charge).
   * **NLB**: **Disabled by default** (enabling it incurs inter-AZ data transfer fees).
2. **Sticky Sessions (Session Affinity)**:
   * Routes a user's requests to the **same target instance** using a cookie (`AWSALB`).
   * *Production caveat*: Can cause uneven load if one user generates heavy traffic. Prefer stateless apps storing sessions in **ElastiCache (Redis)** or **DynamoDB**.
3. **Deregistration Delay (Connection Draining)**:
   * Default **300 seconds** (5 minutes). When an instance is removed or scaled in, the ELB stops sending *new* requests while allowing *in-flight* requests to finish cleanly.
4. **SSL/TLS Termination & SNI (Server Name Indication)**:
   * Offload TLS decryption onto the ALB using **AWS Certificate Manager (ACM)** certificates.
   * **SNI** allows a single ALB HTTPS listener to host **multiple SSL certificates** for different domain names automatically.

---

## 5. What is EC2 Auto Scaling?

* **Launch Template** *(Always use over legacy Launch Configurations)*: Versioned blueprint specifying AMI, instance type, Security Group, IAM Instance Profile, IMDSv2 settings, EBS `gp3` volumes, and User Data.
* **Auto Scaling Group (ASG)** Parameters:
  * **Minimum Capacity (`MinSize`)**: Hard floor—ASG will never go below this count.
  * **Desired Capacity (`DesiredCapacity`)**: Target number of healthy instances right now.
  * **Maximum Capacity (`MaxSize`)**: Hard ceiling—protects your AWS bill from runaway scaling loops.
* **Termination Policies (Default Order)**:
  1. Choose the AZ with the **most instances**.
  2. Within that AZ, terminate the instance with the **oldest Launch Template version** (or closest to the next billing hour).

---

## 6. Auto Scaling Policies Compared

| Policy Type | How It Works | Best For |
|---|---|---|
| **Target Tracking** *(Recommended Default)* | Maintains a metric at a target value (e.g., **Average CPU = 50%** or **ALB RequestCountPerTarget = 1,000**). Automatically creates scale-out AND scale-in alarms. | Steady-to-variable web/API workloads |
| **Step Scaling** | Adjusts capacity by stepped amounts based on alarm breach severity (e.g., CPU 60–75% $\rightarrow$ +1; >75% $\rightarrow$ +3). | Bursty workloads needing aggressive scale-out |
| **Simple Scaling** | Single threshold triggers one adjustment, then waits for a cooldown. | Legacy simple setups |
| **Scheduled Scaling** | Scales at exact cron/time schedules (e.g., scale to 10 at 8:30 AM Mon–Fri). | Predictable office-hours or batch jobs |
| **Predictive Scaling** | Uses ML on 14+ days of CloudWatch history to **pre-warm capacity** before traffic arrives. | Recurring daily/weekly spikes with slow boot times |

---

## 7. Cooldown Periods, Instance Warmup & Lifecycle Hooks

* **Default Cooldown**: After a scaling activity finishes, ASG waits (default **300 seconds**) before triggering another scaling action to avoid thrashing (*flapping*).
* **Instance Warmup**: Tells Target Tracking / Step Scaling to exclude newly launched instances' CPU metrics while they are still booting/warming caches so the ASG doesn't launch *even more* instances prematurely.
* **Lifecycle Hooks**: Pause an instance during `Pending` (launch) or `Terminating` (scale-in) states to run custom actions—like shipping final logs to S3, draining connections, or registering with a service mesh—before calling `complete-lifecycle-action`.

---

## 8. Enterprise Reference Architectures & Diagrams

### 8.1 Multi-AZ ALB + Auto Scaling Group Architecture
```mermaid
flowchart TB
    Users((Users / HTTPS)) --> R53[Route 53 + AWS WAF]
    R53 --> ALB["Application Load Balancer<br/>Public Subnets AZ-A & AZ-B<br/>TLS Termination (ACM) + Cross-Zone"]

    subgraph VPC["Production VPC (10.0.0.0/16)"]
        TG["Target Group (HTTP:8080)<br/>Health Check: /health (200 OK)"]

        subgraph AZ1["Availability Zone A (Private)"]
            EC2_1["EC2 App Node 1 (app-sg)"]
        end

        subgraph AZ2["Availability Zone B (Private)"]
            EC2_2["EC2 App Node 2 (app-sg)"]
        end

        ASG["Auto Scaling Group<br/>Min: 2 | Desired: 2 | Max: 10<br/>Target Tracking: CPU 50%"]
    end

    ALB --> TG
    TG --> EC2_1 & EC2_2
    ASG -.->|Launches / Replaces / Scales| EC2_1 & EC2_2
```

---

## 9. Common Mistakes & Real-World Incidents

1. **Forgetting to switch ASG Health Check Type to `ELB`**: By default, ASG uses `EC2` status checks only. If your Nginx/Node app crashes with HTTP `500` while the OS stays running, the ASG won't replace the broken instance unless `HealthCheckType=ELB` is set!
2. **Slow `/health` endpoints checking external databases**: If your `/health` check queries RDS and RDS stalls briefly, every EC2 instance fails its ALB health check simultaneously, triggering a cascading outage. Keep `/health` lightweight (liveness check).
3. **Leaving Default 300s Deregistration Delay on Fast Microservices**: Slows down deployments and scale-in events—lower it to `30–60s` for fast stateless APIs.
4. **Hardcoding single-AZ ALB subnets**: An ALB requires at least **two subnets in different Availability Zones** to deploy.

---

## 10. Complete Hands-on Practical Labs (All AWS CLI Commands)

### Lab 0: Environment Variables
```bash
export AWS_REGION="ap-south-1"
export VPC_ID=$(aws ec2 describe-vpcs --filters "Name=isDefault,Values=true" --query 'Vpcs[0].VpcId' --output text)
export SUBNET_1=$(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query 'Subnets[0].SubnetId' --output text)
export SUBNET_2=$(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" --query 'Subnets[1].SubnetId' --output text)
export AMI_ID=$(aws ssm get-parameter --name "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64" --query 'Parameter.Value' --output text)
```

### Lab 1: Security Groups, Target Group & Application Load Balancer (ALB)
```bash
# 1. Create ALB SG (allows 80 from Internet) & App SG (allows 80 ONLY from ALB SG)
ALB_SG=$(aws ec2 create-security-group --group-name "alb-lab-sg" --description "ALB public SG" --vpc-id "$VPC_ID" --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" --protocol tcp --port 80 --cidr 0.0.0.0/0

APP_SG=$(aws ec2 create-security-group --group-name "asg-app-sg" --description "App SG from ALB" --vpc-id "$VPC_ID" --query 'GroupId' --output text)
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" --protocol tcp --port 80 --source-group "$ALB_SG"

# 2. Create Target Group with lightweight /health check
TG_ARN=$(aws elbv2 create-target-group \
  --name "web-lab-tg" \
  --protocol HTTP --port 80 \
  --vpc-id "$VPC_ID" \
  --target-type instance \
  --health-check-path "/health" \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 2 \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

# 3. Create Application Load Balancer across 2 AZs
ALB_ARN=$(aws elbv2 create-load-balancer \
  --name "web-lab-alb" \
  --subnets "$SUBNET_1" "$SUBNET_2" \
  --security-groups "$ALB_SG" \
  --scheme internet-facing --type application \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

# 4. Create HTTP:80 Listener forwarding to Target Group
aws elbv2 create-listener \
  --load-balancer-arn "$ALB_ARN" \
  --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn="$TG_ARN"
```

### Lab 2: Launch Template, Auto Scaling Group & Target Tracking Policy
```bash
# 1. Create User Data script (serves instance ID & /health)
cat << 'EOF' > asg-userdata.sh
#!/bin/bash
dnf install -y nginx
echo "ok" > /usr/share/nginx/html/health
echo "Served by $(hostname -f)" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
EOF

UD_B64=$(base64 -w 0 asg-userdata.sh)

# 2. Create Launch Template (IMDSv2 enforced)
LT_ID=$(aws ec2 create-launch-template \
  --launch-template-name "web-lab-lt" \
  --launch-template-data "{
    \"ImageId\":\"$AMI_ID\",
    \"InstanceType\":\"t3.micro\",
    \"SecurityGroupIds\":[\"$APP_SG\"],
    \"UserData\":\"$UD_B64\",
    \"MetadataOptions\":{\"HttpTokens\":\"required\"}
  }" \
  --query 'LaunchTemplate.LaunchTemplateId' --output text)

# 3. Create Auto Scaling Group with ELB Health Checks
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name "web-lab-asg" \
  --launch-template "LaunchTemplateId=$LT_ID,Version=\$Latest" \
  --min-size 2 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "${SUBNET_1},${SUBNET_2}" \
  --target-group-arns "$TG_ARN" \
  --health-check-type ELB \
  --health-check-grace-period 120

# 4. Attach Target Tracking Scaling Policy (50% Average CPU)
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name "web-lab-asg" \
  --policy-name "cpu-target-50" \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": { "PredefinedMetricType": "ASGAverageCPUUtilization" },
    "TargetValue": 50.0
  }'

# 5. Print ALB DNS Name
aws elbv2 describe-load-balancers --load-balancer-arns "$ALB_ARN" --query 'LoadBalancers[0].DNSName' --output text
```

---

## 11. Interview Questions & Answers (Top Scenarios)

**Q1. ALB vs. NLB — when do you choose one over the other?**
Use **ALB (Layer 7)** for HTTP/HTTPS microservices needing path/host routing, TLS termination with ACM/SNI, WAF integration, or Lambda targets. Use **NLB (Layer 4)** for ultra-low latency TCP/UDP/TLS, millions of requests/sec, static Elastic IPs per AZ, or preserving client source IPs.

**Q2. Your application crashes returning HTTP 500s, yet the Auto Scaling Group never replaces the unhealthy instance. Why?**
The ASG's `HealthCheckType` is likely still set to the default **`EC2`** instead of **`ELB`**. EC2 checks only monitor the hypervisor/OS—switching to `ELB` enables automatic replacement when Target Group health checks fail.

**Q3. How does an application behind an ALB know the real client IP address?**
Since the ALB initiates the TCP connection to the backend target, the source IP is the ALB's private IP. The real client IP is stored in the **`X-Forwarded-For`** HTTP request header.

**Q4. Compare Target Tracking vs. Predictive Scaling.**
**Target Tracking** reacts in near real time to keep a CloudWatch metric (like CPU or RequestCountPerTarget) at a target value. **Predictive Scaling** uses ML on historical traffic patterns to launch capacity *in advance* before predictable spikes occur.

**Q5. What is a Lifecycle Hook in Auto Scaling?**
It pauses an instance in `Pending:Wait` or `Terminating:Wait` state so you can run custom scripts (such as uploading final logs to S3 or gracefully draining active jobs) before the instance enters service or is terminated.

---

## 12. One-Page Cheat Sheet

```text
ELB TYPES:   ALB (L7 HTTP/HTTPS/gRPC, path/host routing, WAF, Lambda)
             NLB (L4 TCP/UDP/TLS, Static EIP/AZ, millions RPS, preserves client IP)
             GWLB (L3 GENEVE 6081, inline firewalls/IDS)
CROSS-ZONE:  ALB = ON by default (free) | NLB = OFF by default (inter-AZ fee if ON)
CLIENT IP:   ALB uses X-Forwarded-For header | NLB preserves source IP natively
ASG CORE:    Launch Template (versioned, IMDSv2) + Min / Desired / Max + HealthCheckType=ELB
POLICIES:    Target Tracking (default!) | Step | Simple | Scheduled | Predictive (ML pre-warm)
OPERATIONS:  Cooldown (300s default) | Instance Warmup | Lifecycle Hooks (Pending/Terminating)
```