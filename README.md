# Multi-Region Microservices Platform
**Domain:** Compute + Networking + Serverless 

| Attribute | Value |
|---|---|
| Frontend | S3 Static Hosting |
| API Layer | EC2 + ALB |
| Auth Service | Lambda |

---

## AWS Services Covered
S3 Static Hosting | ALB (Path Routing) | Lambda@Edge | Placement Groups | Step Scaling

---

## Business Scenario
A SaaS platform runs multiple microservices that require advanced networking, and strict compute isolation:

- **Frontend** — Static website served from S3 with CORS configured to allow API calls
- **API Service** — EC2 fleet behind an Application Load Balancer with path-based routing
- **Auth Service** — Lambda function handling all `/api/auth/*` requests via ALB

---

## Architecture Overview
```
Internet
    |
    ├── ALB (api.myapp.com)
    │     ├── /api/users/*   → EC2 Fleet (Spread Placement Group)
    │     ├── /api/auth/*    → Lambda (Auth Function)
    │     └── Sticky Sessions + Cross-Zone LB enabled
    │
    └── S3 Static Hosting (www.myapp.com)
          └── CORS: Allow api.myapp.com origin
```
---

## Pre-Requisites

### Create a VPC and Subnets

> **Console Path:** `VPC > Your VPCs > Create VPC`

| Field | Value |
|---|---|
| Name | `microservices-vpc` |
| IPv4 CIDR | `10.0.0.0/16` |

1. Click **Create VPC**

---

<img width="1893" height="776" alt="Screenshot 2026-04-02 145455" src="https://github.com/user-attachments/assets/3cfb9e58-2b68-4fb1-b83b-64a4da7c98b7" />

---


**Create subnets — you need one public and one private subnet per AZ:**

> **Console Path:** `VPC > Subnets > Create subnet`

| Subnet Name | AZ | CIDR |
|---|---|---|
| public-subnet-1a | us-east-1a | 10.0.1.0/24 |
| public-subnet-1b | us-east-1b | 10.0.2.0/24 |
| private-subnet-1a | us-east-1a | 10.0.3.0/24 |
| private-subnet-1b | us-east-1b | 10.0.4.0/24 |

---

<img width="1653" height="645" alt="Screenshot 2026-04-02 150025" src="https://github.com/user-attachments/assets/d45a0b15-08be-4cef-bd5f-66b98f5df259" />

<img width="1731" height="691" alt="Screenshot 2026-04-02 150039" src="https://github.com/user-attachments/assets/3aff6c97-07ee-4a9c-aa7c-87398d27f915" />

<img width="1689" height="689" alt="Screenshot 2026-04-02 150055" src="https://github.com/user-attachments/assets/d093833b-0532-457e-a821-6da7e78059d4" />

<img width="1704" height="687" alt="Screenshot 2026-04-02 150106" src="https://github.com/user-attachments/assets/cd8a087b-3fe7-481d-8952-c98add0f8687" />

<img width="1894" height="505" alt="Screenshot 2026-04-02 150148" src="https://github.com/user-attachments/assets/f7b1acd1-3bc4-4835-9591-243d3f1cf1b8" />

---

2. Create an **Internet Gateway** → attach it to `microservices-vpc`
3. Update the **public subnet route tables** to route `0.0.0.0/0` to the Internet Gateway

---
   
<img width="1882" height="634" alt="Screenshot 2026-04-02 150317" src="https://github.com/user-attachments/assets/0ac482a2-3ca6-41ee-8f59-87261fc1ace1" />
<img width="1895" height="476" alt="Screenshot 2026-04-02 150339" src="https://github.com/user-attachments/assets/6a8a0919-640d-470c-abac-b31334b0f381" />

<img width="1892" height="715" alt="Screenshot 2026-04-02 150617" src="https://github.com/user-attachments/assets/330e1356-9962-4cda-9837-2bdec5ec391b" />

---

### Create a Security Group for EC2 API Fleet

> **Console Path:** `EC2 > Security Groups > Create security group`

| Field | Value |
|---|---|
| Name | `api-fleet-sg` |
| VPC | microservices-vpc |

**Inbound rules:**

| Type | Port | Source |
|---|---|---|
| HTTP | 80 | ALB Security Group |
| SSH | 22 | Your IP |

---
<img width="1885" height="798" alt="Screenshot 2026-04-02 152121" src="https://github.com/user-attachments/assets/318f2e16-4bc5-438e-a8b4-1d3ecc475e36" />

---

### Launch EC2 Instances for the API Fleet

> **Console Path:** `EC2 > Instances > Launch instances`

| Field | Value |
|---|---|
| Name | `api-instance-1` |
| AMI | Amazon Linux 2023 |
| Instance type | t3.micro |
| VPC | microservices-vpc |
| Subnet | private-subnet-1a |
| Security Group | api-fleet-sg |

1. Repeat and create `api-instance-2` in **private-subnet-1b**

---

<img width="1892" height="771" alt="Screenshot 2026-04-02 152445" src="https://github.com/user-attachments/assets/2799184e-0388-42f7-bb06-075515588789" />
<img width="1896" height="762" alt="Screenshot 2026-04-02 152506" src="https://github.com/user-attachments/assets/2be1242f-1166-4de2-b006-45ab6e14c63b" />
<img width="1891" height="590" alt="Screenshot 2026-04-02 153000" src="https://github.com/user-attachments/assets/7796f28c-e601-46c9-af73-2a38d8bbad87" />

---

## Deliverable 1 — S3 Frontend with Static Hosting and CORS

### Theory
Amazon S3 can host static websites directly, serving HTML, CSS, JavaScript, and image files without any server. When the frontend JavaScript makes API calls to the ALB, the browser enforces CORS (Cross-Origin Resource Sharing). The S3 bucket must declare which origins (domains) are allowed to make requests — otherwise the browser blocks the response.

CORS is configured as a JSON policy on the bucket that specifies allowed origins, HTTP methods, and headers. In this lab, the S3 bucket allows requests from `https://api.myapp.com` so the frontend can call the ALB.

---

### Step 1 — Create the S3 Bucket

> **Console Path:** `S3 > Create bucket`

| Field | Value |
|---|---|
| Bucket name | `www-myapp-yourname` |
| Region | us-east-1 |
| Block all public access | **Uncheck** (static website must be publicly accessible) |

1. Acknowledge the public access warning checkbox
2. Click **Create bucket**

---

<img width="1870" height="672" alt="Screenshot 2026-04-02 153519" src="https://github.com/user-attachments/assets/4603589f-b1c4-4fb0-8b06-e58c5a38e146" />

---

### Step 2 — Enable Static Website Hosting

> **Console Path:** `S3 > myapp-yourname > Properties tab > Static website hosting > Edit`

| Field | Value |
|---|---|
| Static website hosting | Enable |
| Hosting type | Host a static website |
| Index document | `index.html` |
| Error document | `error.html` |

1. Click **Save changes**

---

<img width="1880" height="777" alt="Screenshot 2026-04-02 153741" src="https://github.com/user-attachments/assets/9c28960a-a696-4510-a6fe-a993acb53090" />

---

### Step 3 — Add a Bucket Policy for Public Read

> **Console Path:** `S3 > www-myapp-yourname > Permissions tab > Bucket policy > Edit`

Paste this policy — replace `www-myapp-yourname` with your actual bucket name:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::www-myapp-yourname/*"
    }
  ]
}
```

1. Click **Save changes**

---

<img width="1889" height="683" alt="Screenshot 2026-04-02 155332" src="https://github.com/user-attachments/assets/ea7ccce2-ba81-4311-91f5-3663886e3d20" />

---

### Step 4 — Configure CORS

> **Console Path:** `S3 > www-myapp-yourname > Permissions tab > Cross-origin resource sharing (CORS) > Edit`

Paste this CORS configuration:
```json
[
  {
    "AllowedHeaders": ["*"],
    "AllowedMethods": ["GET", "POST", "PUT", "DELETE", "HEAD"],
    "AllowedOrigins": ["http://api.myapp.com", "http://localhost:3000"],
    "ExposeHeaders": ["ETag", "x-amz-request-id"],
    "MaxAgeSeconds": 3000
  }
]
```

1. Click **Save changes**

---

<img width="1880" height="687" alt="Screenshot 2026-04-02 155606" src="https://github.com/user-attachments/assets/3475a208-206a-4b7c-b9d5-595660855e77" />

---

### Step 5 — Upload a Test index.html

> **Console Path:** `S3 > www-myapp-yourname > Objects tab > Upload`

Create a file named `index.html` on your computer with this content:
```html
<!DOCTYPE html>
<html>
<head><title>Microservices Frontend</title></head>
<body>
  <h1>SaaS Platform Frontend</h1>
  <button onclick="testAPI()">Test API</button>
  <div id="result"></div>
  <script>
    async function testAPI() {
      const res = await fetch('https://api.myapp.com/api/users');
      const data = await res.json();
      document.getElementById('result').innerText = JSON.stringify(data);
    }
  </script>
</body>
</html>
```

1. Click **Upload** → select your `index.html` → click **Upload**
2. Open the bucket website endpoint in your browser to verify the page loads

>  **Validation:** Page loads at the S3 website endpoint URL

---

<img width="1875" height="677" alt="Screenshot 2026-04-02 160446" src="https://github.com/user-attachments/assets/b53b01df-ce69-4203-869c-f66efddafe98" />
<img width="1889" height="728" alt="Screenshot 2026-04-02 160807" src="https://github.com/user-attachments/assets/4c0b784b-9972-456f-bb2f-92e0fdc3e4cd" />
<img width="1459" height="346" alt="Screenshot 2026-04-05 174423" src="https://github.com/user-attachments/assets/35cecbd7-d982-4779-a08b-b9417f36e820" />

---

## Deliverable 2 — Application Load Balancer with Path-Based Routing

### Theory
An Application Load Balancer operates at Layer 7 (HTTP/HTTPS). It can inspect the URL path of every incoming request and forward it to a different target group based on routing rules. This is called path-based routing.

In this lab:
- Requests to `/api/users/*` are forwarded to an EC2 Target Group
- Requests to `/api/auth/*` are forwarded to a Lambda Target Group

**Sticky Sessions** use a cookie (`AWSALB`) to pin a user's session to the same EC2 instance. Once a user's first request lands on a specific instance, all subsequent requests from that user go to the same instance for the duration of the session.

**Cross-Zone Load Balancing** distributes incoming requests evenly across all registered targets in all enabled Availability Zones. Without it, each load balancer node only distributes traffic to targets in its own AZ.

---

### Step 1 — Create Target Group for EC2 (Users API)

> **Console Path:** `EC2 > Target Groups > Create target group`

| Field | Value |
|---|---|
| Target type | Instances |
| Target group name | `tg-api-users` |
| Protocol | HTTP |
| Port | 80 |
| VPC | microservices-vpc |
| Health check path | `/api/health` |

1. Click **Next**
2. Select **api-instance-1** and **api-instance-2** → click **Include as pending below**
3. Click **Create target group**

---

<img width="1894" height="807" alt="Screenshot 2026-04-02 161219" src="https://github.com/user-attachments/assets/17a6cc95-dc55-4234-9875-e42ad700bfbe" />
<img width="1891" height="794" alt="Screenshot 2026-04-02 161246" src="https://github.com/user-attachments/assets/c6f528c6-f7a0-4a84-aa0a-7506d88a71fd" />

---

### Step 2 — Create Target Group for Lambda (Auth API)

> **Console Path:** `Lambda > Functions > Create function`

First create the Auth Lambda:

| Field | Value |
|---|---|
| Function name | `auth-service` |
| Runtime | Python 3.11 |

Paste this code and click **Deploy**:
```python
import json

def lambda_handler(event, context):
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({"service": "auth", "status": "ok", "message": "Auth Lambda responding"})
    }

```

<img width="1890" height="769" alt="Screenshot 2026-04-02 161932" src="https://github.com/user-attachments/assets/40a471ae-29e6-4f69-a71c-d78e5dba2604" />
<img width="1879" height="822" alt="Screenshot 2026-04-02 162109" src="https://github.com/user-attachments/assets/2a0561f7-0822-4212-975e-1a1334158fa2" />

---

Now create the Lambda Target Group:

> **Console Path:** `EC2 > Target Groups > Create target group`

| Field | Value |
|---|---|
| Target type | Lambda function |
| Target group name | `tg-api-auth` |

1. Click **Next**
2. Select Lambda function: `auth-service`
3. Enable **Multi-value headers**
4. Click **Create target group**

---

<img width="1896" height="709" alt="Screenshot 2026-04-02 162650" src="https://github.com/user-attachments/assets/934d7cb8-9a99-4b3a-8552-f1426477ffae" />
<img width="1900" height="654" alt="Screenshot 2026-04-02 162703" src="https://github.com/user-attachments/assets/3f78ff82-bf47-4e35-aaea-bea012619082" />

---

### Step 3 — Create the Application Load Balancer

> **Console Path:** `EC2 > Load Balancers > Create load balancer > Application Load Balancer`

| Field | Value |
|---|---|
| Name | `api-alb` |
| Scheme | Internet-facing |
| IP address type | IPv4 |
| VPC | microservices-vpc |
| Availability Zones | Select **public-subnet-1a** and **public-subnet-1b** |

**Security Group:**

| Field | Value |
|---|---|
| Security group | Create new: `alb-sg` — allow inbound HTTP 80 and from`0.0.0.0/0` |

**Listener:**

| Field | Value |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Default action | Forward to `tg-api-users` |

1. Click **Create load balancer**

---
   
<img width="1886" height="783" alt="Screenshot 2026-04-02 165445" src="https://github.com/user-attachments/assets/62321c30-cea9-4323-816f-113bd6eddef6" />
<img width="1894" height="797" alt="Screenshot 2026-04-02 165508" src="https://github.com/user-attachments/assets/b8db238c-1391-47b0-bfa6-6efc9d9b9d44" />
<img width="1887" height="801" alt="Screenshot 2026-04-02 165526" src="https://github.com/user-attachments/assets/1c1ddc9c-2eab-46d2-a19d-f5b4cc549239" />
<img width="1902" height="369" alt="Screenshot 2026-04-02 165708" src="https://github.com/user-attachments/assets/503d2852-6aa6-4f6b-937c-cb9845b9c1e0" />

---

### Step 4 — Add Path-Based Routing Rules

> **Console Path:** `EC2 > Load Balancers > api-alb > Listeners tab > HTTP:80 > Manage rules > Add rule`

**Rule 1 — Route /api/auth/* to Lambda:**

1. Click **Add rule**
2. Name: `auth-routing-rule`
3. Click **Add condition** → select **Path** → enter `/api/auth/*`
4. Click **Add action** → select **Forward to target group** → select `tg-api-auth`
5. Priority: `1`
6. Click **Save**

---

<img width="1890" height="673" alt="Screenshot 2026-04-02 165956" src="https://github.com/user-attachments/assets/a0248823-6e6d-4848-839c-dc401072c6f3" />
<img width="1194" height="439" alt="Screenshot 2026-04-02 170008" src="https://github.com/user-attachments/assets/99f6cce9-012e-44cf-b0d8-d2bfaa6675ea" />
<img width="1901" height="542" alt="Screenshot 2026-04-02 170026" src="https://github.com/user-attachments/assets/2c6f6f34-d636-4958-a19e-21f11dd06dea" />

---

**Rule 2 — Route /api/users/* to EC2 (default already handles this, verify):**

---

<img width="1886" height="606" alt="Screenshot 2026-04-02 170300" src="https://github.com/user-attachments/assets/fd0cbec3-affd-4edf-b3a7-560e48e48ab2" />

<img width="1895" height="790" alt="Screenshot 2026-04-02 170320" src="https://github.com/user-attachments/assets/3c8de764-17b1-4892-810d-7ed20d4753b5" />

---

### Step 5 — Enable Sticky Sessions on EC2 Target Group

> **Console Path:** `EC2 > Target Groups > tg-api-users > Attributes tab > Edit`

| Field | Value |
|---|---|
| Stickiness | Enable |
| Stickiness type | Load balancer generated cookie |
| Stickiness duration | 1 day (86400 seconds) |

1. Click **Save changes**

---

<img width="1892" height="804" alt="Screenshot 2026-04-02 231353" src="https://github.com/user-attachments/assets/f1e383f1-cee6-46ac-82f8-ce60f616ccc6" />

---

### Step 6 — Enable Cross-Zone Load Balancing

> **Console Path:** `EC2 > Load Balancers > api-alb > Attributes tab > Edit`

| Field | Value |
|---|---|
| Cross-zone load balancing | Enable |

1. Click **Save changes**

---

<img width="886" height="273" alt="Screenshot 2026-04-02 231550" src="https://github.com/user-attachments/assets/4157582a-2b61-40a4-a4fa-d4b94817ac6a" />

---

## Deliverable 3 — Compute & Scaling (Spread Placement Group + Step Scaling)

### Theory

**Spread Placement Group** places each EC2 instance on a separate physical rack with its own power supply and network switch. This ensures that a hardware failure on one rack affects at most one instance. This is used for the API fleet to maximize fault tolerance.

**Secondary ENI (Elastic Network Interface)** adds a second network interface to an EC2 instance. In this lab it is used to separate monitoring traffic from production traffic — the primary ENI handles API traffic, the secondary ENI carries health metrics and logs.

**Step Scaling** is an Auto Scaling policy that responds to CloudWatch alarms in steps:
- If CPU > 70% → add 2 instances (scale out aggressively when under load)
- If CPU < 25% → remove 1 instance (scale in conservatively to avoid thrashing)

---

### Step 1 — Create a Spread Placement Group

> **Console Path:** `EC2 > Placement Groups > Create placement group`

| Field | Value |
|---|---|
| Name | `api-spread-pg` |
| Placement strategy | Spread |
| Spread level | Rack |

1. Click **Create group**

---

<img width="1896" height="664" alt="Screenshot 2026-04-02 231736" src="https://github.com/user-attachments/assets/77a9b00e-85c9-4d67-85ac-abdb7f067757" />

---

### Step 2 — Launch API Instances into the Placement Group

> **Console Path:** `EC2 > Instances > Launch instances`

| Field | Value |
|---|---|
| Name | `api-pg-instance-1` |
| AMI | Amazon Linux 2023 |
| Instance type | t3.micro |
| VPC | microservices-vpc |
| Subnet | private-subnet-1a |

Expand **Advanced details:**

| Field | Value |
|---|---|
| Placement group | `api-spread-pg` |
| Partition number | Leave blank (spread assigns automatically) |

1. Launch **api-pg-instance-1** in us-east-1a
2. Launch **api-pg-instance-2** in us-east-1b
3. Launch **api-pg-instance-3** in us-east-1a (different rack from instance 1)

> ✅ Go to `EC2 > Instances > select any instance > Details tab` — confirm **Placement group** shows `api-spread-pg`

---

<img width="1896" height="742" alt="Screenshot 2026-04-05 130210" src="https://github.com/user-attachments/assets/b613d2ae-1cdc-47eb-8274-0380106f2d0f" />

---

### Step 3 — Attach a Secondary ENI for Monitoring

> **Console Path:** `EC2 > Network Interfaces > Create network interface`

| Field | Value |
|---|---|
| Description | `monitoring-eni-instance-1` |
| Subnet | private-subnet-1a (same AZ as api-pg-instance-1) |
| Security group | Create new `monitoring-sg` — allow inbound TCP 9090 (Prometheus/monitoring) |

1. Click **Create network interface**
2. Select the new ENI → **Actions → Attach**
3. Select **api-pg-instance-1** → click **Attach**

Repeat for api-pg-instance-2 in private-subnet-1b.

---

<img width="1902" height="653" alt="Screenshot 2026-04-05 130707" src="https://github.com/user-attachments/assets/b3aa40e5-2718-45bf-8364-d148fe682495" />
<img width="1888" height="830" alt="Screenshot 2026-04-05 130925" src="https://github.com/user-attachments/assets/7aeb1bb5-9ed7-40de-a866-e2b2414436b9" />
<img width="1893" height="823" alt="Screenshot 2026-04-05 141705" src="https://github.com/user-attachments/assets/b6c11cf7-240f-4e8e-bdd4-c329c9f61f1c" />

---

>  Go to `EC2 > Instances > api-pg-instance-1 > Networking tab` — confirm two ENIs are listed

---

<img width="1892" height="747" alt="Screenshot 2026-04-05 142119" src="https://github.com/user-attachments/assets/d4f3f4a2-5d80-4289-90c6-744eda6a2246" />

---

### Step 4 — Create a Launch Template for Auto Scaling

> **Console Path:** `EC2 > Launch Templates > Create launch template`

| Field | Value |
|---|---|
| Template name | `api-fleet-template` |
| AMI | Amazon Linux 2023 |
| Instance type | t3.micro |
| Key pair | Your existing key pair |
| Security group | api-fleet-sg |
| Placement group | api-spread-pg |

1. Click **Create launch template**

---

<img width="1891" height="704" alt="Screenshot 2026-04-05 142812" src="https://github.com/user-attachments/assets/32efc1e8-6e6b-4300-9ab7-cb32c729b176" />

---

### Step 5 — Create the Auto Scaling Group

> **Console Path:** `EC2 > Auto Scaling Groups > Create Auto Scaling group`

| Field | Value |
|---|---|
| Name | `api-asg` |
| Launch template | `api-fleet-template` |

1. Click **Next**

| Field | Value |
|---|---|
| VPC | microservices-vpc |
| Availability Zones | private-subnet-1a, private-subnet-1b |

2. Click **Next**

| Field | Value |
|---|---|
| Load balancing | Attach to existing load balancer |
| Target group | `tg-api-users` |
| Health check type | ELB |

3. Click **Next**

| Field | Value |
|---|---|
| Desired capacity | 2 |
| Minimum capacity | 2 |
| Maximum capacity | 8 |

4. Click **Next → Next → Create Auto Scaling group**

---

<img width="1897" height="798" alt="Screenshot 2026-04-05 143117" src="https://github.com/user-attachments/assets/3c5172ac-5fb1-4ae8-807e-b2e41177ddca" />
<img width="1890" height="826" alt="Screenshot 2026-04-05 143136" src="https://github.com/user-attachments/assets/0c71ece2-9412-47cb-9407-7ae3b823ce5f" />
<img width="1900" height="316" alt="Screenshot 2026-04-05 143455" src="https://github.com/user-attachments/assets/fda41525-856a-4447-a9a8-bddf3f3c6523" />

---

### Step 6 — Create Step Scaling Policies

First create the CloudWatch alarms, then attach scaling policies.

**High CPU Alarm (Scale Out):**

> **Console Path:** `CloudWatch > Alarms > Create alarm`

1. Click **Select metric** → EC2 → By Auto Scaling Group → select `api-asg` → CPUUtilization
2. Click **Select metric**

| Field | Value |
|---|---|
| Statistic | Average |
| Period | 1 minute |
| Threshold type | Static |
| Condition | Greater than |
| Value | 70 |

3. Name: `api-high-cpu`
4. Click **Create alarm**

---

<img width="1895" height="806" alt="Screenshot 2026-04-05 144105" src="https://github.com/user-attachments/assets/627d9543-f6f2-4069-bee0-33e9889d848f" />

---

**Low CPU Alarm (Scale In):**

> Repeat the same steps with:

| Field | Value |
|---|---|
| Condition | Lower than |
| Value | 25 |
| Name | `api-low-cpu` |

---

<img width="1907" height="821" alt="Screenshot 2026-04-05 144301" src="https://github.com/user-attachments/assets/eccfe45e-5524-41be-a9b8-2744582f648e" />

---

**Attach Step Scaling Policy — Scale Out (+2 instances):**

> **Console Path:** `EC2 > Auto Scaling Groups > api-asg > Automatic scaling tab > Create dynamic scaling policy`

| Field | Value |
|---|---|
| Policy type | Step scaling |
| Scaling policy name | `scale-out-policy` |
| CloudWatch alarm | `api-high-cpu` |

Add step:

| Field | Value |
|---|---|
| When alarm breach is | 70 ≤ CPU < 85 → add 1 capacity unit |

1. Click **Create**

---

<img width="1889" height="766" alt="Screenshot 2026-04-05 144556" src="https://github.com/user-attachments/assets/a13a23b4-0ef1-458f-906f-b66ba05f2ff2" />

---

**Attach Step Scaling Policy — Scale In (-1 instance):**

> Repeat with:

| Field | Value |
|---|---|
| Scaling policy name | `scale-in-policy` |
| CloudWatch alarm | `api-low-cpu` |

Add step:

| Field | Value |
|---|---|
| When alarm breach is | CPU < 25 → remove 1 capacity unit |

1. Click **Create**


>  **Validation:** Go to `EC2 > Auto Scaling Groups > api-asg > Activity tab` — scaling events will appear here when alarms trigger

---

<img width="1891" height="416" alt="Screenshot 2026-04-05 150841" src="https://github.com/user-attachments/assets/2c899f82-9f4c-4805-b7f5-51c422bfca3b" />

---





