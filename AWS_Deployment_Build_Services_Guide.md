# AWS Deployment & Build Services - Complete Guide
## Top Interview Questions, Step-by-Step Deployment, and Service Management

---

# TABLE OF CONTENTS

1. AWS Core Concepts & IAM
2. Amazon EC2 (Elastic Compute Cloud)
3. Amazon S3 (Simple Storage Service)
4. Amazon VPC (Virtual Private Cloud)
5. AWS Elastic Beanstalk
6. Amazon ECS (Elastic Container Service)
7. Amazon EKS (Elastic Kubernetes Service)
8. AWS Lambda (Serverless)
9. Amazon RDS (Relational Database Service)
10. AWS CodeCommit
11. AWS CodeBuild
12. AWS CodeDeploy
13. AWS CodePipeline (CI/CD)
14. AWS CloudFormation (Infrastructure as Code)
15. Amazon CloudFront (CDN)
16. Amazon Route 53 (DNS)
17. Amazon ECR (Elastic Container Registry)
18. AWS Auto Scaling
19. Elastic Load Balancing (ELB)
20. Amazon CloudWatch (Monitoring)
21. AWS Secrets Manager & Parameter Store
22. Real-World Deployment Architectures
23. Top 100+ Interview Questions & Answers

---

# CHAPTER 1: AWS CORE CONCEPTS & IAM

## What is AWS?

Amazon Web Services (AWS) is a comprehensive cloud computing platform provided by Amazon. It offers over 200 fully featured services from data centers globally. AWS provides infrastructure as a service (IaaS), platform as a service (PaaS), and software as a service (SaaS).

## AWS Global Infrastructure

- **Regions**: Geographic areas (e.g., us-east-1, ap-south-1). Each region has multiple Availability Zones.
- **Availability Zones (AZs)**: Isolated data centers within a region. Each AZ has independent power, cooling, and networking.
- **Edge Locations**: Used by CloudFront for caching content closer to users.

## AWS IAM (Identity and Access Management)

### What is IAM?
IAM is a web service that helps you securely control access to AWS resources. It lets you manage users, groups, roles, and their permissions.

### Key Components

| Component | Description |
|-----------|-------------|
| Users | Individual people or services that interact with AWS |
| Groups | Collection of users with shared permissions |
| Roles | Set of permissions that can be assumed by users, services, or applications |
| Policies | JSON documents that define permissions (Allow/Deny) |

### Step-by-Step: Create an IAM User

```
Step 1: Sign in to AWS Management Console
Step 2: Navigate to IAM Dashboard → Users → Add Users
Step 3: Enter username (e.g., "deploy-user")
Step 4: Select access type:
        - Programmatic access (Access Key ID + Secret)
        - AWS Management Console access (Password)
Step 5: Set permissions:
        - Add to group (recommended)
        - Attach policies directly
        - Copy from existing user
Step 6: Add tags (optional) → Review → Create User
Step 7: Download credentials (CSV file) - SAVE SECURELY!
```

### IAM Best Practices
1. Enable MFA (Multi-Factor Authentication) on the root account
2. Create individual IAM users (never share root credentials)
3. Use groups to assign permissions
4. Grant least privilege access
5. Use IAM roles for applications on EC2
6. Rotate credentials regularly
7. Use policy conditions for extra security
8. Monitor activity with CloudTrail

### Sample IAM Policy (JSON)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "ec2:StartInstances",
        "ec2:StopInstances"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": "ec2:TerminateInstances",
      "Resource": "*"
    }
  ]
}
```

### AWS CLI Configuration

```bash
# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Configure credentials
aws configure
# Enter: Access Key ID, Secret Access Key, Region, Output format

# Verify
aws sts get-caller-identity
```

---

# CHAPTER 2: AMAZON EC2 (Elastic Compute Cloud)

## What is EC2?
Amazon EC2 provides resizable compute capacity in the cloud. It allows you to launch virtual servers (instances) on demand.

## EC2 Instance Types

| Family | Purpose | Example Use Case |
|--------|---------|-----------------|
| t3/t4g | General purpose (burstable) | Web servers, small databases |
| m5/m6i | General purpose | Application servers |
| c5/c6i | Compute optimized | Batch processing, gaming |
| r5/r6i | Memory optimized | In-memory databases |
| p4/g5 | Accelerated computing | Machine learning, GPU tasks |
| i3/d3 | Storage optimized | Data warehousing |

## EC2 Pricing Models

| Model | Description | Savings |
|-------|-------------|---------|
| On-Demand | Pay by the hour/second, no commitment | Baseline |
| Reserved | 1 or 3 year commitment | Up to 72% |
| Spot | Bid for unused capacity | Up to 90% |
| Savings Plans | Flexible pricing with commitment | Up to 72% |
| Dedicated Hosts | Physical server dedicated to you | Compliance needs |

## Step-by-Step: Launch an EC2 Instance

```
Step 1:  Sign in to AWS Console → Navigate to EC2 Dashboard
Step 2:  Click "Launch Instance"
Step 3:  Name your instance (e.g., "MyWebServer")
Step 4:  Choose an AMI (Amazon Machine Image):
         - Amazon Linux 2023 (recommended for general use)
         - Ubuntu Server 22.04 LTS
         - Windows Server 2022
Step 5:  Choose Instance Type (e.g., t3.micro for free tier)
Step 6:  Create or select a Key Pair:
         - Click "Create new key pair"
         - Name it (e.g., "my-key")
         - Choose RSA / .pem format
         - Download and save securely
Step 7:  Network Settings:
         - Select VPC and Subnet
         - Enable Auto-assign public IP
         - Create Security Group:
           * SSH (port 22) from your IP
           * HTTP (port 80) from anywhere
           * HTTPS (port 443) from anywhere
Step 8:  Configure Storage:
         - Root volume: 8-30 GB (gp3 recommended)
         - Add additional volumes if needed
Step 9:  Advanced Details (optional):
         - IAM instance profile
         - User data script (runs on first boot)
Step 10: Review and Launch
```

### User Data Script Example (Auto-install web server on launch)

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>Hello from EC2!</h1>" > /var/www/html/index.html
```

### Connect to EC2 Instance

```bash
# Linux/Mac - SSH
chmod 400 my-key.pem
ssh -i "my-key.pem" ec2-user@<PUBLIC-IP>

# For Ubuntu AMI
ssh -i "my-key.pem" ubuntu@<PUBLIC-IP>
```

### EC2 Security Groups (Firewall Rules)

```
Inbound Rules:
  Type          Protocol  Port    Source
  SSH           TCP       22      Your IP (x.x.x.x/32)
  HTTP          TCP       80      0.0.0.0/0 (Anywhere)
  HTTPS         TCP       443     0.0.0.0/0 (Anywhere)
  Custom TCP    TCP       3000    0.0.0.0/0 (for Node.js apps)
  Custom TCP    TCP       8080    0.0.0.0/0 (for Tomcat/Jenkins)

Outbound Rules:
  All traffic   All       All     0.0.0.0/0
```

### EC2 Instance Lifecycle

```
pending → running → stopping → stopped → terminated
                  → shutting-down → terminated
                  → running (restart)
```

### Elastic IP Address

```bash
# Allocate Elastic IP
aws ec2 allocate-address --domain vpc

# Associate with instance
aws ec2 associate-address --instance-id i-1234567890 --allocation-id eipalloc-xxx

# Release when done (to avoid charges)
aws ec2 release-address --allocation-id eipalloc-xxx
```

---

# CHAPTER 3: AMAZON S3 (Simple Storage Service)

## What is S3?
Amazon S3 is an object storage service offering scalability, data availability, security, and performance. You can store and retrieve any amount of data from anywhere.

## S3 Key Concepts

| Concept | Description |
|---------|-------------|
| Bucket | Container for objects (like a top-level folder) |
| Object | File + metadata stored in a bucket |
| Key | Unique identifier for an object within a bucket |
| Region | Geographic location of the bucket |
| Versioning | Keep multiple versions of an object |

## S3 Storage Classes

| Class | Use Case | Availability |
|-------|----------|-------------|
| S3 Standard | Frequently accessed data | 99.99% |
| S3 Standard-IA | Infrequently accessed | 99.9% |
| S3 One Zone-IA | Non-critical infrequent data | 99.5% |
| S3 Glacier Instant | Archive with instant retrieval | 99.9% |
| S3 Glacier Flexible | Archive (minutes to hours) | 99.99% |
| S3 Glacier Deep Archive | Long-term archive (12 hours) | 99.99% |
| S3 Intelligent-Tiering | Auto-moves between tiers | 99.9% |

## Step-by-Step: Create an S3 Bucket

```
Step 1: AWS Console → S3 → Create Bucket
Step 2: Enter bucket name (globally unique, e.g., "mycompany-app-assets-2024")
Step 3: Select AWS Region
Step 4: Object Ownership → ACLs disabled (recommended)
Step 5: Block Public Access settings:
        - Block ALL public access (for private buckets)
        - Uncheck for static website hosting
Step 6: Versioning → Enable (recommended for production)
Step 7: Encryption → SSE-S3 (default) or SSE-KMS
Step 8: Create Bucket
```

### S3 Static Website Hosting

```
Step 1: Create bucket with your domain name (e.g., "www.example.com")
Step 2: Upload your website files (index.html, styles.css, etc.)
Step 3: Bucket Properties → Static website hosting → Enable
Step 4: Set index document: index.html
Step 5: Set error document: error.html
Step 6: Bucket Permissions → Unblock public access
Step 7: Add Bucket Policy:
```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::www.example.com/*"
    }
  ]
}
```

### AWS CLI - S3 Commands

```bash
# Create bucket
aws s3 mb s3://my-bucket-name

# Upload file
aws s3 cp myfile.txt s3://my-bucket-name/

# Upload folder recursively
aws s3 sync ./my-folder s3://my-bucket-name/my-folder

# Download file
aws s3 cp s3://my-bucket-name/myfile.txt ./

# List bucket contents
aws s3 ls s3://my-bucket-name/

# Delete file
aws s3 rm s3://my-bucket-name/myfile.txt

# Delete bucket (must be empty)
aws s3 rb s3://my-bucket-name

# Sync with delete (mirror local to S3)
aws s3 sync ./build s3://my-bucket-name --delete
```

### S3 Lifecycle Rules

```
Rule: Move objects through storage classes automatically
  Day 0-30:   S3 Standard
  Day 30-60:  S3 Standard-IA
  Day 60-180: S3 Glacier Flexible
  Day 180+:   S3 Glacier Deep Archive (or Delete)
```

---

# CHAPTER 4: AMAZON VPC (Virtual Private Cloud)

## What is VPC?
Amazon VPC lets you launch AWS resources in a logically isolated virtual network. You have complete control over your virtual networking environment.

## VPC Components

| Component | Description |
|-----------|-------------|
| VPC | Your isolated virtual network (e.g., 10.0.0.0/16) |
| Subnet | Segment of VPC IP range (public or private) |
| Internet Gateway (IGW) | Connects VPC to the internet |
| NAT Gateway | Allows private subnets to access internet |
| Route Table | Rules for directing network traffic |
| NACL | Network Access Control List (subnet-level firewall) |
| Security Group | Instance-level firewall (stateful) |
| VPC Peering | Connect two VPCs privately |

## VPC Architecture Diagram (Text)

```
                    INTERNET
                       |
                [Internet Gateway]
                       |
        +--------------+--------------+
        |          VPC (10.0.0.0/16)  |
        |                             |
        |  +--------+  +--------+    |
        |  |Public  |  |Public  |    |
        |  |Subnet  |  |Subnet  |    |
        |  |10.0.1.0|  |10.0.2.0|   |
        |  |  AZ-a  |  |  AZ-b  |   |
        |  | [EC2]  |  | [EC2]  |   |
        |  | [ALB]  |  | [ALB]  |   |
        |  +---+----+  +---+----+   |
        |      |            |        |
        |  [NAT Gateway]             |
        |      |            |        |
        |  +---+----+  +---+----+   |
        |  |Private |  |Private |   |
        |  |Subnet  |  |Subnet  |   |
        |  |10.0.3.0|  |10.0.4.0|  |
        |  |  AZ-a  |  |  AZ-b  |  |
        |  | [RDS]  |  | [RDS]  |  |
        |  | [App]  |  | [App]  |  |
        |  +--------+  +--------+   |
        +----------------------------+
```

## Step-by-Step: Create a VPC

```
Step 1: AWS Console → VPC → Create VPC
Step 2: Choose "VPC and more" (creates subnets, route tables, etc.)
Step 3: Configure:
        - Name: MyProductionVPC
        - IPv4 CIDR: 10.0.0.0/16
        - Number of AZs: 2
        - Public subnets: 2 (10.0.1.0/24, 10.0.2.0/24)
        - Private subnets: 2 (10.0.3.0/24, 10.0.4.0/24)
        - NAT Gateways: 1 per AZ (for high availability)
        - VPC endpoints: S3 Gateway
Step 4: Create VPC
```

### Security Groups vs NACLs

| Feature | Security Group | NACL |
|---------|---------------|------|
| Level | Instance level | Subnet level |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and Deny |
| Evaluation | All rules evaluated | Rules in order |
| Default | Deny all inbound | Allow all |

---

# CHAPTER 5: AWS ELASTIC BEANSTALK

## What is Elastic Beanstalk?
AWS Elastic Beanstalk is a PaaS (Platform as a Service) that automatically handles deployment, capacity provisioning, load balancing, auto-scaling, and health monitoring.

## Supported Platforms
- Java (Tomcat)
- .NET (IIS)
- PHP (Apache)
- Node.js
- Python (Apache)
- Ruby (Passenger/Puma)
- Go
- Docker (Single & Multi-container)

## Step-by-Step: Deploy Application with Elastic Beanstalk

### Method 1: AWS Console

```
Step 1:  AWS Console → Elastic Beanstalk → Create Application
Step 2:  Application name: "MyWebApp"
Step 3:  Platform: Node.js (or your language)
Step 4:  Platform branch: Node.js 18
Step 5:  Application code:
         - Sample application (to test)
         - Upload your code (.zip file)
Step 6:  Configure more options:
         - Preset: High availability (load balanced)
         - Instances: t3.small
         - Capacity: Min 2, Max 4
         - Load balancer: Application Load Balancer
         - Database: Add RDS if needed
Step 7:  Create Application
Step 8:  Wait for environment to launch (5-10 minutes)
Step 9:  Access via the provided URL
```

### Method 2: EB CLI (Command Line)

```bash
# Install EB CLI
pip install awsebcli

# Initialize project
cd my-project
eb init
# Select region, application name, platform

# Create environment
eb create my-env --instance-type t3.small

# Deploy updates
eb deploy

# Open in browser
eb open

# View logs
eb logs

# SSH into instance
eb ssh

# Terminate environment
eb terminate my-env
```

### Elastic Beanstalk Configuration File (.ebextensions)

Create a folder `.ebextensions/` in your project root:

```yaml
# .ebextensions/01-packages.config
packages:
  yum:
    git: []
    postgresql-devel: []

# .ebextensions/02-env.config
option_settings:
  aws:elasticbeanstalk:application:environment:
    NODE_ENV: production
    DB_HOST: mydb.xxxx.rds.amazonaws.com

# .ebextensions/03-scaling.config
option_settings:
  aws:autoscaling:asg:
    MinSize: 2
    MaxSize: 6
  aws:autoscaling:trigger:
    MeasureName: CPUUtilization
    UpperThreshold: 70
    LowerThreshold: 30
```

### Deployment Strategies in Elastic Beanstalk

| Strategy | Downtime | Speed | Rollback |
|----------|----------|-------|----------|
| All at once | Yes | Fastest | Re-deploy |
| Rolling | Minimal | Slow | Re-deploy |
| Rolling with additional batch | No | Slower | Re-deploy |
| Immutable | No | Slowest | Quick (terminate new) |
| Blue/Green | No | Medium | Swap URLs |

---

# CHAPTER 6: AMAZON ECS (Elastic Container Service)

## What is ECS?
Amazon ECS is a fully managed container orchestration service that helps you run, stop, and manage Docker containers on a cluster.

## ECS Key Concepts

| Concept | Description |
|---------|-------------|
| Cluster | Logical grouping of tasks/services |
| Task Definition | Blueprint for your application (like docker-compose) |
| Task | Running instance of a task definition |
| Service | Maintains desired count of tasks |
| Container | Docker container running within a task |
| Launch Type | EC2 (you manage servers) or Fargate (serverless) |

## ECS Architecture

```
                    [Application Load Balancer]
                           |
                    [ECS Service]
                    (Desired: 3 tasks)
                    /      |      \
              [Task 1] [Task 2] [Task 3]
              /    \   /    \   /    \
          [Web] [App] [Web] [App] [Web] [App]

          Running on:
          - Fargate (serverless) OR
          - EC2 Instances (self-managed)
```

## Step-by-Step: Deploy with ECS Fargate

### Step 1: Create a Docker Image

```dockerfile
# Dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

### Step 2: Push to ECR (Elastic Container Registry)

```bash
# Create ECR repository
aws ecr create-repository --repository-name my-app

# Login to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com

# Build and tag
docker build -t my-app .
docker tag my-app:latest \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest

# Push
docker push \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
```

### Step 3: Create ECS Cluster

```
AWS Console → ECS → Create Cluster
  - Cluster name: my-production-cluster
  - Infrastructure: AWS Fargate
  - Create
```

### Step 4: Create Task Definition

```json
{
  "family": "my-app-task",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "my-app",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest",
      "portMappings": [
        {
          "containerPort": 3000,
          "protocol": "tcp"
        }
      ],
      "environment": [
        { "name": "NODE_ENV", "value": "production" }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/my-app",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

### Step 5: Create ECS Service

```
AWS Console → ECS → Cluster → Create Service
  - Launch type: Fargate
  - Task definition: my-app-task
  - Service name: my-app-service
  - Desired tasks: 3
  - Networking:
    - VPC and subnets (private subnets recommended)
    - Security group: Allow port 3000
  - Load balancer:
    - Application Load Balancer
    - Target group: Create new
    - Health check path: /health
  - Auto Scaling:
    - Min: 2, Max: 10
    - Target CPU utilization: 70%
  - Create Service
```

---

# CHAPTER 7: AMAZON EKS (Elastic Kubernetes Service)

## What is EKS?
Amazon EKS is a managed Kubernetes service that makes it easy to run Kubernetes on AWS without installing and operating your own Kubernetes control plane.

## EKS vs ECS

| Feature | ECS | EKS |
|---------|-----|-----|
| Orchestrator | AWS proprietary | Kubernetes |
| Learning curve | Lower | Higher |
| Portability | AWS only | Multi-cloud |
| Community | AWS community | Huge K8s community |
| Cost | Lower | Higher (control plane fee) |
| Best for | AWS-native apps | Multi-cloud, complex workloads |

## Step-by-Step: Create an EKS Cluster

### Using eksctl (Recommended)

```bash
# Install eksctl
curl --silent --location \
  "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
  | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Create cluster
eksctl create cluster \
  --name my-cluster \
  --region us-east-1 \
  --nodegroup-name my-nodes \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 2 \
  --nodes-max 5 \
  --managed

# Verify
kubectl get nodes
```

### Deploy Application on EKS

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest
        ports:
        - containerPort: 3000
        resources:
          requests:
            memory: "128Mi"
            cpu: "250m"
          limits:
            memory: "256Mi"
            cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 3000
```

```bash
# Apply deployment
kubectl apply -f deployment.yaml

# Check status
kubectl get pods
kubectl get services
```

---

# CHAPTER 8: AWS LAMBDA (Serverless)

## What is Lambda?
AWS Lambda lets you run code without provisioning servers. You pay only for the compute time you consume. It scales automatically from a few requests per day to thousands per second.

## Lambda Key Features

| Feature | Detail |
|---------|--------|
| Languages | Node.js, Python, Java, Go, .NET, Ruby, Custom Runtime |
| Max execution | 15 minutes |
| Memory | 128 MB to 10,240 MB |
| Deployment package | 50 MB (zipped), 250 MB (unzipped) |
| Concurrent executions | 1,000 (default, can increase) |
| Triggers | API Gateway, S3, DynamoDB, SQS, SNS, CloudWatch, etc. |

## Step-by-Step: Create a Lambda Function

### Method 1: AWS Console

```
Step 1: AWS Console → Lambda → Create Function
Step 2: Author from scratch
Step 3: Function name: myFunction
Step 4: Runtime: Node.js 18.x (or Python 3.11)
Step 5: Architecture: x86_64
Step 6: Permissions: Create new role with basic Lambda permissions
Step 7: Create Function
Step 8: Write code in the inline editor
Step 9: Deploy → Test
```

### Lambda Function Examples

#### Node.js Example
```javascript
export const handler = async (event) => {
  console.log('Event:', JSON.stringify(event));

  const name = event.queryStringParameters?.name || 'World';

  return {
    statusCode: 200,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      message: `Hello, ${name}!`,
      timestamp: new Date().toISOString()
    })
  };
};
```

#### Python Example
```python
import json
from datetime import datetime

def handler(event, context):
    name = event.get('queryStringParameters', {}).get('name', 'World')

    return {
        'statusCode': 200,
        'headers': { 'Content-Type': 'application/json' },
        'body': json.dumps({
            'message': f'Hello, {name}!',
            'timestamp': datetime.utcnow().isoformat()
        })
    }
```

### Lambda + API Gateway (REST API)

```
Step 1: Create Lambda function (as above)
Step 2: API Gateway → Create API → REST API
Step 3: Create Resource: /hello
Step 4: Create Method: GET
Step 5: Integration type: Lambda Function
Step 6: Select your Lambda function
Step 7: Deploy API → Create stage: "prod"
Step 8: Invoke URL: https://xxxx.execute-api.region.amazonaws.com/prod/hello
```

### Deploy Lambda with AWS CLI

```bash
# Create deployment package
zip function.zip index.mjs

# Create function
aws lambda create-function \
  --function-name myFunction \
  --runtime nodejs18.x \
  --handler index.handler \
  --role arn:aws:iam::role/lambda-role \
  --zip-file fileb://function.zip

# Update function code
aws lambda update-function-code \
  --function-name myFunction \
  --zip-file fileb://function.zip

# Invoke function
aws lambda invoke \
  --function-name myFunction \
  --payload '{"name":"AWS"}' \
  output.json
```

---

# CHAPTER 9: AMAZON RDS (Relational Database Service)

## What is RDS?
Amazon RDS makes it easy to set up, operate, and scale relational databases in the cloud. It handles backups, patching, and replication.

## Supported Engines

| Engine | Use Case |
|--------|----------|
| MySQL | General purpose, web applications |
| PostgreSQL | Complex queries, extensions |
| MariaDB | MySQL-compatible, open source |
| Oracle | Enterprise applications |
| SQL Server | Microsoft/.NET applications |
| Aurora (MySQL/PostgreSQL) | High performance, AWS-optimized |

## Step-by-Step: Create an RDS Instance

```
Step 1:  AWS Console → RDS → Create Database
Step 2:  Choose method: Standard create
Step 3:  Engine: MySQL 8.0 (or your choice)
Step 4:  Template: Production / Free tier
Step 5:  Settings:
         - DB instance identifier: my-database
         - Master username: admin
         - Master password: (strong password)
Step 6:  Instance configuration:
         - db.t3.micro (free tier) or db.r6g.large (production)
Step 7:  Storage:
         - Type: gp3
         - Allocated: 20 GB
         - Enable auto scaling: Max 100 GB
Step 8:  Connectivity:
         - VPC: Select your VPC
         - Subnet group: Create new
         - Public access: No (recommended)
         - Security group: Create new
           → Allow port 3306 (MySQL) from your app's security group
Step 9:  Additional configuration:
         - Initial database name: myappdb
         - Automated backups: 7 days
         - Enable encryption
         - Enable deletion protection
Step 10: Create Database
Step 11: Wait 5-10 minutes for creation
```

### Connect to RDS from EC2

```bash
# Install MySQL client
sudo yum install -y mysql

# Connect
mysql -h my-database.xxxx.us-east-1.rds.amazonaws.com \
      -u admin -p myappdb
```

### RDS Multi-AZ and Read Replicas

```
Multi-AZ Deployment (High Availability):
  Primary DB (AZ-a) ←→ Standby DB (AZ-b)
  - Synchronous replication
  - Automatic failover
  - Same endpoint

Read Replicas (Performance):
  Primary DB → Read Replica 1
             → Read Replica 2
             → Read Replica 3
  - Asynchronous replication
  - Separate endpoints
  - Can be cross-region
```

---

# CHAPTER 10: AWS CODECOMMIT

## What is CodeCommit?
AWS CodeCommit is a fully managed source control service that hosts Git-based repositories. (Note: AWS announced CodeCommit is no longer accepting new customers as of 2024, but existing users can continue.)

## Alternative: Using GitHub/GitLab with AWS

```bash
# For new projects, AWS recommends using GitHub or GitLab
# Connect GitHub to AWS CodePipeline:

Step 1: AWS Console → CodePipeline → Settings → Connections
Step 2: Create connection → GitHub
Step 3: Authorize AWS Connector for GitHub
Step 4: Install the AWS Connector GitHub App
Step 5: Use this connection in your pipeline
```

---

# CHAPTER 11: AWS CODEBUILD

## What is CodeBuild?
AWS CodeBuild is a fully managed continuous integration service that compiles source code, runs tests, and produces software packages ready to deploy.

## Key Features
- Fully managed (no build servers to maintain)
- Scales automatically
- Pay per build minute
- Pre-built environments for popular languages
- Custom Docker build environments

## Step-by-Step: Create a CodeBuild Project

```
Step 1: AWS Console → CodeBuild → Create build project
Step 2: Project name: my-app-build
Step 3: Source:
        - Provider: GitHub
        - Repository: Connect and select repo
        - Branch: main
Step 4: Environment:
        - Managed image
        - OS: Ubuntu
        - Runtime: Standard
        - Image: aws/codebuild/standard:7.0
        - Privileged: Enable (for Docker builds)
Step 5: Service role: New service role
Step 6: Buildspec: Use a buildspec file
Step 7: Artifacts:
        - Type: S3
        - Bucket: my-artifacts-bucket
Step 8: Logs: CloudWatch Logs
Step 9: Create build project
```

### buildspec.yml (Build Configuration)

```yaml
version: 0.2

env:
  variables:
    NODE_ENV: "production"
  parameter-store:
    DB_PASSWORD: "/myapp/db/password"

phases:
  install:
    runtime-versions:
      nodejs: 18
    commands:
      - echo "Installing dependencies..."
      - npm ci

  pre_build:
    commands:
      - echo "Running tests..."
      - npm test
      - echo "Logging into ECR..."
      - aws ecr get-login-password --region $AWS_DEFAULT_REGION |
        docker login --username AWS --password-stdin
        $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com

  build:
    commands:
      - echo "Building application..."
      - npm run build
      - echo "Building Docker image..."
      - docker build -t my-app:$CODEBUILD_RESOLVED_SOURCE_VERSION .
      - docker tag my-app:$CODEBUILD_RESOLVED_SOURCE_VERSION
        $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/my-app:latest

  post_build:
    commands:
      - echo "Pushing Docker image..."
      - docker push
        $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/my-app:latest
      - echo "Creating image definitions file..."
      - printf '[{"name":"my-app","imageUri":"%s"}]'
        $AWS_ACCOUNT_ID.dkr.ecr.$AWS_DEFAULT_REGION.amazonaws.com/my-app:latest
        > imagedefinitions.json

artifacts:
  files:
    - imagedefinitions.json
    - appspec.yml
    - scripts/**/*

cache:
  paths:
    - node_modules/**/*

reports:
  jest-reports:
    files:
      - "coverage/clover.xml"
    file-format: CLOVERXML
```

---

# CHAPTER 12: AWS CODEDEPLOY

## What is CodeDeploy?
AWS CodeDeploy automates code deployments to any instance, including EC2, on-premises servers, Lambda functions, and ECS services.

## Deployment Types

| Type | Platform | Description |
|------|----------|-------------|
| In-place | EC2/On-premises | Updates existing instances one at a time |
| Blue/Green | EC2 | Creates new instances, shifts traffic |
| Blue/Green | ECS | Creates new task set, shifts traffic |
| Lambda | Lambda | Shifts traffic between function versions |

## appspec.yml for EC2 Deployment

```yaml
version: 0.0
os: linux

files:
  - source: /
    destination: /var/www/myapp

permissions:
  - object: /var/www/myapp
    owner: ec2-user
    group: ec2-user
    mode: "755"

hooks:
  BeforeInstall:
    - location: scripts/before_install.sh
      timeout: 300
      runas: root

  AfterInstall:
    - location: scripts/after_install.sh
      timeout: 300
      runas: root

  ApplicationStart:
    - location: scripts/start_server.sh
      timeout: 300
      runas: root

  ValidateService:
    - location: scripts/validate_service.sh
      timeout: 300
      runas: root
```

### Deployment Scripts

```bash
# scripts/before_install.sh
#!/bin/bash
# Stop existing application
systemctl stop myapp || true
rm -rf /var/www/myapp

# scripts/after_install.sh
#!/bin/bash
cd /var/www/myapp
npm ci --only=production
chown -R ec2-user:ec2-user /var/www/myapp

# scripts/start_server.sh
#!/bin/bash
systemctl start myapp
systemctl enable myapp

# scripts/validate_service.sh
#!/bin/bash
sleep 10
curl -f http://localhost:3000/health || exit 1
echo "Application is healthy!"
```

## CodeDeploy Lifecycle Events (EC2)

```
ApplicationStop
  → DownloadBundle
    → BeforeInstall
      → Install
        → AfterInstall
          → ApplicationStart
            → ValidateService
```

---

# CHAPTER 13: AWS CODEPIPELINE (CI/CD)

## What is CodePipeline?
AWS CodePipeline is a fully managed continuous delivery service that automates your release pipelines for fast and reliable application updates.

## Pipeline Architecture

```
[Source]     →    [Build]      →    [Test]       →    [Deploy]
 GitHub           CodeBuild         CodeBuild          CodeDeploy
 CodeCommit       Jenkins           (test stage)       ECS
 S3               Third-party                          Elastic Beanstalk
 ECR                                                   Lambda
                                                       S3
```

## Step-by-Step: Create a CI/CD Pipeline

```
Step 1:  AWS Console → CodePipeline → Create pipeline
Step 2:  Pipeline name: my-app-pipeline
Step 3:  Service role: New service role

STAGE 1 - SOURCE:
Step 4:  Source provider: GitHub (Version 2)
Step 5:  Connection: Select or create GitHub connection
Step 6:  Repository: your-org/your-repo
Step 7:  Branch: main
Step 8:  Detection: Start pipeline on push

STAGE 2 - BUILD:
Step 9:  Build provider: AWS CodeBuild
Step 10: Project: Select your CodeBuild project
Step 11: Build type: Single build

STAGE 3 - DEPLOY:
Step 12: Deploy provider: (choose one)
         Option A: Amazon ECS
           - Cluster: my-cluster
           - Service: my-service
           - Image definitions file: imagedefinitions.json
         Option B: AWS CodeDeploy
           - Application: my-app
           - Deployment group: my-deployment-group
         Option C: Elastic Beanstalk
           - Application: my-app
           - Environment: my-env
         Option D: Amazon S3
           - Bucket: my-website-bucket
           - Extract file before deploy: Yes

Step 13: Review → Create Pipeline
```

### Adding Manual Approval Stage

```
Between Test and Deploy stages:
  - Add stage: "Approval"
  - Add action: Manual approval
  - SNS topic: notify-approvers
  - Comments: "Please review staging deployment"
```

### Complete Pipeline Example (CloudFormation)

```yaml
Resources:
  Pipeline:
    Type: AWS::CodePipeline::Pipeline
    Properties:
      Name: my-app-pipeline
      RoleArn: !GetAtt PipelineRole.Arn
      Stages:
        - Name: Source
          Actions:
            - Name: GitHub
              ActionTypeId:
                Category: Source
                Owner: AWS
                Provider: CodeStarSourceConnection
                Version: 1
              Configuration:
                ConnectionArn: !Ref GitHubConnection
                FullRepositoryId: "my-org/my-repo"
                BranchName: main
              OutputArtifacts:
                - Name: SourceOutput

        - Name: Build
          Actions:
            - Name: CodeBuild
              ActionTypeId:
                Category: Build
                Owner: AWS
                Provider: CodeBuild
                Version: 1
              Configuration:
                ProjectName: !Ref BuildProject
              InputArtifacts:
                - Name: SourceOutput
              OutputArtifacts:
                - Name: BuildOutput

        - Name: Deploy
          Actions:
            - Name: DeployToECS
              ActionTypeId:
                Category: Deploy
                Owner: AWS
                Provider: ECS
                Version: 1
              Configuration:
                ClusterName: my-cluster
                ServiceName: my-service
                FileName: imagedefinitions.json
              InputArtifacts:
                - Name: BuildOutput
```

---

# CHAPTER 14: AWS CLOUDFORMATION (Infrastructure as Code)

## What is CloudFormation?
AWS CloudFormation gives you an easy way to model and provision AWS resources using templates (JSON/YAML). You describe what you want, and CloudFormation creates it.

## Key Concepts

| Concept | Description |
|---------|-------------|
| Template | JSON/YAML file describing resources |
| Stack | Collection of AWS resources created from a template |
| Change Set | Preview of changes before applying |
| Drift Detection | Detect manual changes to stack resources |
| Nested Stacks | Templates that reference other templates |

## CloudFormation Template Structure

```yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: "My application infrastructure"

Parameters:
  EnvironmentType:
    Type: String
    Default: dev
    AllowedValues: [dev, staging, prod]
  InstanceType:
    Type: String
    Default: t3.micro

Mappings:
  RegionAMI:
    us-east-1:
      AMI: ami-0c55b159cbfafe1f0
    us-west-2:
      AMI: ami-0892d3c7ee96c0bf7

Conditions:
  IsProduction: !Equals [!Ref EnvironmentType, prod]

Resources:
  # VPC
  MyVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: !Sub "${EnvironmentType}-vpc"

  # Public Subnet
  PublicSubnet:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref MyVPC
      CidrBlock: 10.0.1.0/24
      MapPublicIpOnLaunch: true
      AvailabilityZone: !Select [0, !GetAZs ""]

  # Internet Gateway
  InternetGateway:
    Type: AWS::EC2::InternetGateway

  AttachGateway:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref MyVPC
      InternetGatewayId: !Ref InternetGateway

  # Security Group
  WebSecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Allow HTTP and SSH
      VpcId: !Ref MyVPC
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 443
          ToPort: 443
          CidrIp: 0.0.0.0/0
        - IpProtocol: tcp
          FromPort: 22
          ToPort: 22
          CidrIp: 0.0.0.0/0

  # EC2 Instance
  WebServer:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !If [IsProduction, t3.large, !Ref InstanceType]
      ImageId: !FindInMap [RegionAMI, !Ref "AWS::Region", AMI]
      SubnetId: !Ref PublicSubnet
      SecurityGroupIds:
        - !Ref WebSecurityGroup
      UserData:
        Fn::Base64: |
          #!/bin/bash
          yum update -y
          yum install -y httpd
          systemctl start httpd

  # RDS Database (only in production)
  Database:
    Type: AWS::RDS::DBInstance
    Condition: IsProduction
    Properties:
      DBInstanceClass: db.t3.medium
      Engine: mysql
      MasterUsername: admin
      MasterUserPassword: !Ref DBPassword
      AllocatedStorage: 20

Outputs:
  WebServerIP:
    Description: Public IP of web server
    Value: !GetAtt WebServer.PublicIp
    Export:
      Name: !Sub "${EnvironmentType}-WebServerIP"

  VPCId:
    Description: VPC ID
    Value: !Ref MyVPC
```

### CloudFormation CLI Commands

```bash
# Create stack
aws cloudformation create-stack \
  --stack-name my-stack \
  --template-body file://template.yaml \
  --parameters ParameterKey=EnvironmentType,ParameterValue=prod \
  --capabilities CAPABILITY_IAM

# Update stack
aws cloudformation update-stack \
  --stack-name my-stack \
  --template-body file://template.yaml

# Delete stack
aws cloudformation delete-stack --stack-name my-stack

# Describe stack
aws cloudformation describe-stacks --stack-name my-stack

# List stack events
aws cloudformation describe-stack-events --stack-name my-stack

# Validate template
aws cloudformation validate-template --template-body file://template.yaml
```

---

# CHAPTER 15: AMAZON CLOUDFRONT (CDN)

## What is CloudFront?
Amazon CloudFront is a Content Delivery Network (CDN) that delivers data, videos, applications, and APIs globally with low latency and high transfer speeds.

## How CloudFront Works

```
User (Mumbai) → Edge Location (Mumbai) → [Cache Hit?]
                                           Yes → Return cached content
                                           No  → Origin (S3/EC2/ALB) → Cache → Return
```

## Step-by-Step: Create a CloudFront Distribution

```
Step 1: AWS Console → CloudFront → Create Distribution
Step 2: Origin:
        - Origin domain: my-bucket.s3.amazonaws.com (or ALB DNS)
        - Origin access: Origin Access Control (OAC) for S3
Step 3: Default cache behavior:
        - Viewer protocol: Redirect HTTP to HTTPS
        - Cache policy: CachingOptimized
        - Compress objects: Yes
Step 4: Settings:
        - Price class: Use all edge locations (or select regions)
        - Alternate domain name (CNAME): www.example.com
        - Custom SSL certificate: Select from ACM
        - Default root object: index.html
Step 5: Create Distribution
Step 6: Update DNS (Route 53) to point to CloudFront domain
```

### CloudFront + S3 Static Website

```bash
# 1. Create S3 bucket (no public access needed with OAC)
# 2. Create CloudFront distribution pointing to S3
# 3. Update S3 bucket policy (auto-generated by CloudFront):

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/EDFDVBD6EXAMPLE"
        }
      }
    }
  ]
}
```

### Invalidate CloudFront Cache

```bash
# Invalidate specific files
aws cloudfront create-invalidation \
  --distribution-id EDFDVBD6EXAMPLE \
  --paths "/index.html" "/css/*"

# Invalidate everything
aws cloudfront create-invalidation \
  --distribution-id EDFDVBD6EXAMPLE \
  --paths "/*"
```

---

# CHAPTER 16: AMAZON ROUTE 53 (DNS)

## What is Route 53?
Amazon Route 53 is a highly available and scalable DNS web service. It performs domain registration, DNS routing, and health checking.

## Route 53 Routing Policies

| Policy | Use Case |
|--------|----------|
| Simple | Single resource (default) |
| Weighted | Distribute traffic by percentage |
| Latency | Route to lowest latency region |
| Failover | Active-passive failover |
| Geolocation | Route based on user location |
| Geoproximity | Route based on geographic distance |
| Multivalue | Return multiple healthy records |

## Step-by-Step: Configure Domain with Route 53

```
Step 1: Route 53 → Registered domains → Register domain
        (or transfer existing domain)
Step 2: Create Hosted Zone (auto-created with registration)
Step 3: Create Record Sets:

  A Record (for EC2/ALB):
    - Record name: www.example.com
    - Type: A
    - Alias: Yes → ALB/CloudFront/S3
    - Routing: Simple

  CNAME Record:
    - Record name: api.example.com
    - Type: CNAME
    - Value: my-alb-xxxxx.us-east-1.elb.amazonaws.com

  MX Record (Email):
    - Record name: example.com
    - Type: MX
    - Value: 10 mail.example.com

Step 4: If using external registrar:
        - Copy NS records from Route 53
        - Update nameservers at your registrar
```

---

# CHAPTER 17: AMAZON ECR (Elastic Container Registry)

## What is ECR?
Amazon ECR is a fully managed Docker container registry that makes it easy to store, manage, and deploy Docker container images.

## Step-by-Step: Use ECR

```bash
# Create repository
aws ecr create-repository \
  --repository-name my-app \
  --image-scanning-configuration scanOnPush=true

# Authenticate Docker to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-east-1.amazonaws.com

# Build image
docker build -t my-app .

# Tag image
docker tag my-app:latest \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest

# Push image
docker push \
  123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest

# List images
aws ecr list-images --repository-name my-app

# Delete image
aws ecr batch-delete-image \
  --repository-name my-app \
  --image-ids imageTag=latest
```

### ECR Lifecycle Policy (Auto-cleanup old images)

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Keep last 10 images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 10
      },
      "action": {
        "type": "expire"
      }
    }
  ]
}
```

---

# CHAPTER 18: AWS AUTO SCALING

## What is Auto Scaling?
AWS Auto Scaling monitors your applications and automatically adjusts capacity to maintain steady, predictable performance at the lowest possible cost.

## Auto Scaling Components

```
                 [Auto Scaling Group]
                 Min: 2 | Desired: 3 | Max: 6
                 /    |    \
           [EC2-1] [EC2-2] [EC2-3]
               ↑
         [Scaling Policies]
         - Target Tracking: CPU < 70%
         - Step Scaling: Add 2 if CPU > 90%
         - Scheduled: Scale to 5 at 9 AM
```

## Step-by-Step: Create Auto Scaling Group

```
Step 1: Create Launch Template
  - AWS Console → EC2 → Launch Templates → Create
  - Name: my-app-template
  - AMI: Amazon Linux 2023
  - Instance type: t3.small
  - Key pair: my-key
  - Security group: my-sg
  - User data: (startup script)

Step 2: Create Auto Scaling Group
  - EC2 → Auto Scaling Groups → Create
  - Name: my-app-asg
  - Launch template: my-app-template
  - VPC: Select VPC and subnets (multiple AZs)
  - Load balancer: Attach to existing ALB target group
  - Health check: ELB health check
  - Group size: Min 2, Desired 3, Max 6
  - Scaling policies:
    - Target tracking: Average CPU = 70%

Step 3: Configure Notifications (optional)
  - SNS topic for scaling events
```

### Scaling Policy Examples

```bash
# Target Tracking Policy
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name my-asg \
  --policy-name cpu-tracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "TargetValue": 70.0
  }'

# Scheduled Scaling
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name my-asg \
  --scheduled-action-name scale-up-morning \
  --recurrence "0 9 * * MON-FRI" \
  --desired-capacity 5

aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name my-asg \
  --scheduled-action-name scale-down-evening \
  --recurrence "0 18 * * MON-FRI" \
  --desired-capacity 2
```

---

# CHAPTER 19: ELASTIC LOAD BALANCING (ELB)

## Types of Load Balancers

| Type | Layer | Use Case |
|------|-------|----------|
| Application LB (ALB) | Layer 7 (HTTP/HTTPS) | Web apps, microservices, path-based routing |
| Network LB (NLB) | Layer 4 (TCP/UDP) | Ultra-low latency, static IP needed |
| Gateway LB (GWLB) | Layer 3 | Third-party virtual appliances |
| Classic LB (CLB) | Layer 4/7 | Legacy (not recommended) |

## Step-by-Step: Create Application Load Balancer

```
Step 1: EC2 → Load Balancers → Create Load Balancer
Step 2: Application Load Balancer
Step 3: Name: my-app-alb
Step 4: Scheme: Internet-facing
Step 5: Listeners: HTTP (80), HTTPS (443)
Step 6: Availability Zones: Select 2+ AZs
Step 7: Security Groups: Allow 80, 443
Step 8: Target Group:
        - Name: my-app-targets
        - Target type: Instances
        - Protocol: HTTP, Port: 3000
        - Health check: /health
Step 9: Register targets (EC2 instances)
Step 10: Create Load Balancer

For HTTPS:
Step 11: Request SSL certificate from ACM
Step 12: Add HTTPS listener with certificate
Step 13: Redirect HTTP to HTTPS
```

### ALB Path-Based Routing

```
Rules:
  IF path = /api/*    → Forward to API target group (port 3000)
  IF path = /admin/*  → Forward to Admin target group (port 8080)
  IF path = /static/* → Forward to S3 (via redirect)
  Default             → Forward to Web target group (port 80)
```

---

# CHAPTER 20: AMAZON CLOUDWATCH (Monitoring)

## What is CloudWatch?
Amazon CloudWatch monitors AWS resources and applications in real-time. It collects metrics, logs, and events.

## Key Features

| Feature | Description |
|---------|-------------|
| Metrics | CPU, Memory, Network, Custom metrics |
| Alarms | Trigger actions based on thresholds |
| Logs | Collect, monitor, and analyze log files |
| Dashboards | Custom visualizations |
| Events/EventBridge | React to state changes |

## Step-by-Step: Set Up CloudWatch Alarm

```
Step 1: CloudWatch → Alarms → Create Alarm
Step 2: Select Metric:
        - EC2 → Per-Instance Metrics
        - CPUUtilization → Select instance
Step 3: Conditions:
        - Threshold type: Static
        - Whenever CPUUtilization is Greater than 80%
        - Datapoints: 2 out of 3 (to avoid flapping)
Step 4: Actions:
        - Notification: Create SNS topic → Add email
        - Auto Scaling: Scale up action
        - EC2 action: Reboot/Stop/Terminate
Step 5: Name: HighCPU-WebServer
Step 6: Create Alarm
```

### CloudWatch Agent (for Memory/Disk metrics)

```bash
# Install CloudWatch Agent on EC2
sudo yum install -y amazon-cloudwatch-agent

# Create config
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-config-wizard

# Start agent
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 \
  -c file:/opt/aws/amazon-cloudwatch-agent/bin/config.json -s
```

### CloudWatch Logs

```bash
# Create log group
aws logs create-log-group --log-group-name /myapp/production

# Push logs from application
# (Use AWS SDK or CloudWatch Agent)

# Query logs with CloudWatch Logs Insights
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 20
```

---

# CHAPTER 21: AWS SECRETS MANAGER & PARAMETER STORE

## Secrets Manager vs Parameter Store

| Feature | Secrets Manager | Parameter Store |
|---------|----------------|-----------------|
| Purpose | Secrets (DB creds, API keys) | Config values and secrets |
| Rotation | Automatic rotation | Manual |
| Cost | $0.40/secret/month | Free (standard) |
| Size limit | 64 KB | 8 KB (standard), 8 KB (advanced) |
| Best for | Database credentials, API keys | Feature flags, config values |

## Using Secrets Manager

```bash
# Create secret
aws secretsmanager create-secret \
  --name myapp/database \
  --secret-string '{"username":"admin","password":"MyStr0ngP@ss"}'

# Retrieve secret
aws secretsmanager get-secret-value --secret-id myapp/database

# Update secret
aws secretsmanager update-secret \
  --secret-id myapp/database \
  --secret-string '{"username":"admin","password":"NewP@ssw0rd"}'
```

## Using Parameter Store

```bash
# Store parameter
aws ssm put-parameter \
  --name "/myapp/prod/db-host" \
  --value "mydb.xxxxx.rds.amazonaws.com" \
  --type String

# Store secure parameter (encrypted)
aws ssm put-parameter \
  --name "/myapp/prod/db-password" \
  --value "MyStr0ngP@ss" \
  --type SecureString

# Retrieve parameter
aws ssm get-parameter \
  --name "/myapp/prod/db-host"

# Retrieve with decryption
aws ssm get-parameter \
  --name "/myapp/prod/db-password" \
  --with-decryption

# Get all parameters by path
aws ssm get-parameters-by-path \
  --path "/myapp/prod/" \
  --with-decryption
```

---

# CHAPTER 22: REAL-WORLD DEPLOYMENT ARCHITECTURES

## Architecture 1: Simple Web Application

```
Route 53 (DNS)
    → CloudFront (CDN)
        → S3 (Static frontend: React/Angular)
        → ALB (API requests)
            → EC2 Auto Scaling Group
                → RDS MySQL (Multi-AZ)
```

## Architecture 2: Containerized Microservices

```
Route 53
    → CloudFront
        → ALB
            → ECS Fargate Cluster
                → Service A (User API)
                → Service B (Order API)
                → Service C (Payment API)
            → ElastiCache (Redis)
            → RDS Aurora (PostgreSQL)
            → S3 (File storage)
    → API Gateway
        → Lambda (Serverless functions)
```

## Architecture 3: Full CI/CD Pipeline

```
Developer pushes code to GitHub
    → CodePipeline triggered
        → Stage 1: Source (GitHub)
        → Stage 2: Build (CodeBuild)
            - Run tests
            - Build Docker image
            - Push to ECR
        → Stage 3: Deploy to Staging (ECS)
            - Run integration tests
        → Stage 4: Manual Approval
        → Stage 5: Deploy to Production (ECS Blue/Green)
    → CloudWatch monitors
    → SNS alerts on failures
```

## Architecture 4: Serverless Application

```
Route 53
    → CloudFront
        → S3 (Frontend SPA)
    → API Gateway
        → Lambda (Business logic)
            → DynamoDB (NoSQL database)
            → S3 (File uploads)
            → SES (Email)
            → SQS (Message queue)
            → SNS (Notifications)
    → Cognito (Authentication)
```

## Complete Deployment Script Example

```bash
#!/bin/bash
# deploy.sh - Complete deployment script

set -e

APP_NAME="my-app"
AWS_REGION="us-east-1"
AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
ECR_REPO="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${APP_NAME}"
CLUSTER_NAME="production-cluster"
SERVICE_NAME="${APP_NAME}-service"

echo "=== Step 1: Run Tests ==="
npm test

echo "=== Step 2: Build Docker Image ==="
docker build -t ${APP_NAME}:latest .

echo "=== Step 3: Login to ECR ==="
aws ecr get-login-password --region ${AWS_REGION} | \
  docker login --username AWS --password-stdin ${ECR_REPO}

echo "=== Step 4: Tag and Push Image ==="
GIT_SHA=$(git rev-parse --short HEAD)
docker tag ${APP_NAME}:latest ${ECR_REPO}:${GIT_SHA}
docker tag ${APP_NAME}:latest ${ECR_REPO}:latest
docker push ${ECR_REPO}:${GIT_SHA}
docker push ${ECR_REPO}:latest

echo "=== Step 5: Update ECS Service ==="
aws ecs update-service \
  --cluster ${CLUSTER_NAME} \
  --service ${SERVICE_NAME} \
  --force-new-deployment

echo "=== Step 6: Wait for Deployment ==="
aws ecs wait services-stable \
  --cluster ${CLUSTER_NAME} \
  --services ${SERVICE_NAME}

echo "=== Deployment Complete! ==="
echo "Image: ${ECR_REPO}:${GIT_SHA}"
```

---

# CHAPTER 23: TOP 100+ INTERVIEW QUESTIONS & ANSWERS

## SECTION A: AWS General & IAM (Questions 1-15)

**Q1: What is AWS and why do companies use it?**
AWS (Amazon Web Services) is a cloud computing platform offering 200+ services. Companies use it for:
- Cost savings (pay-as-you-go, no upfront hardware costs)
- Scalability (scale up/down based on demand)
- Global reach (deploy in 30+ regions worldwide)
- Reliability (99.99% uptime SLA for most services)
- Security (compliance certifications, encryption, IAM)
- Speed of innovation (launch infrastructure in minutes)

**Q2: What is the difference between a Region and an Availability Zone?**
- Region: A geographic area (e.g., us-east-1 in Virginia). Each region is completely independent.
- Availability Zone (AZ): A data center (or group of data centers) within a region. Each region has 2-6 AZs. AZs are connected with low-latency networking but are physically separated for fault isolation.

**Q3: What is IAM and why is it important?**
IAM (Identity and Access Management) is AWS's security service for managing access. It's important because:
- Controls WHO can access WHAT in your AWS account
- Follows principle of least privilege
- Enables multi-factor authentication (MFA)
- Provides temporary credentials via Roles
- Free to use
- Central place for all access management

**Q4: What is the difference between IAM Users, Groups, and Roles?**
- Users: Permanent identities for people/services with long-term credentials
- Groups: Collection of users sharing the same permissions (e.g., Developers, Admins)
- Roles: Temporary identities assumed by users, services, or applications. No permanent credentials. Best for EC2 instances, Lambda functions, cross-account access.

**Q5: What is an IAM Policy? Explain with an example.**
An IAM Policy is a JSON document defining permissions. It specifies:
- Effect: Allow or Deny
- Action: What API calls are permitted (e.g., s3:GetObject)
- Resource: Which resources (ARN) the policy applies to
- Condition: Optional conditions (IP range, time, MFA, etc.)

Example: Allow read-only access to a specific S3 bucket:
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["s3:GetObject", "s3:ListBucket"],
    "Resource": [
      "arn:aws:s3:::my-bucket",
      "arn:aws:s3:::my-bucket/*"
    ]
  }]
}
```

**Q6: What are the best practices for AWS root account security?**
1. Never use root account for daily tasks
2. Enable MFA on root account immediately
3. Create IAM admin user for administrative tasks
4. Don't create access keys for root
5. Enable CloudTrail to log root account activity
6. Use a strong, unique password
7. Store root credentials in a secure vault

**Q7: What is AWS STS (Security Token Service)?**
STS provides temporary, limited-privilege credentials for IAM users or federated users. Key operations:
- AssumeRole: Get temporary credentials for a role
- GetSessionToken: Get temporary credentials with MFA
- AssumeRoleWithSAML: Federation with SAML providers
- AssumeRoleWithWebIdentity: Federation with web identity providers (Google, Facebook)

**Q8: What is the Shared Responsibility Model?**
AWS and the customer share security responsibilities:
- AWS is responsible for: Security OF the cloud (hardware, networking, facilities, managed services infrastructure)
- Customer is responsible for: Security IN the cloud (data, IAM, OS patching, network/firewall config, encryption, application code)

**Q9: What is AWS Organizations?**
AWS Organizations lets you centrally manage multiple AWS accounts. Features:
- Consolidated billing (one bill for all accounts)
- Service Control Policies (SCPs) to restrict account actions
- Organizational Units (OUs) for grouping accounts
- Automated account creation

**Q10: What is the difference between Authentication and Authorization in AWS?**
- Authentication: Proving who you are (username/password, access keys, MFA)
- Authorization: Determining what you're allowed to do (IAM policies, resource policies)
Example: You authenticate with your access key (prove identity), then IAM policies authorize whether you can create an EC2 instance.

**Q11: What is an ARN (Amazon Resource Name)?**
ARN is a unique identifier for any AWS resource. Format:
```
arn:partition:service:region:account-id:resource-type/resource-id
Example: arn:aws:s3:::my-bucket/my-key
Example: arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0
```

**Q12: What are Service Control Policies (SCPs)?**
SCPs are organization-level policies that set maximum permissions for member accounts. They don't grant permissions but set guardrails. Even if an IAM user has admin access, the SCP can restrict what services or actions are available.

**Q13: What is AWS CloudTrail?**
CloudTrail records all API calls made in your AWS account. It answers: Who did what, when, and from where? Used for security auditing, compliance, and troubleshooting.

**Q14: What is the difference between AWS managed policies and customer managed policies?**
- AWS managed: Created and maintained by AWS (e.g., AmazonS3ReadOnlyAccess). Automatically updated. Good for common use cases.
- Customer managed: Created by you. Full control over permissions. Best for specific organizational needs.

**Q15: What is cross-account access and how do you set it up?**
Cross-account access allows users in one AWS account to access resources in another. Setup:
1. Account B creates an IAM role with trust policy allowing Account A
2. Account A user assumes the role in Account B using STS AssumeRole
3. Temporary credentials are returned for access

---

## SECTION B: EC2 & Compute (Questions 16-30)

**Q16: What is EC2 and what are its key features?**
EC2 (Elastic Compute Cloud) provides resizable virtual servers. Key features:
- Multiple instance types for different workloads
- Multiple pricing options (On-Demand, Reserved, Spot)
- Elastic IPs for static public addresses
- Security groups for firewall rules
- EBS volumes for persistent storage
- AMIs for preconfigured images
- Placement groups for network performance

**Q17: What is an AMI (Amazon Machine Image)?**
An AMI is a template containing OS, application server, and applications needed to launch an EC2 instance. Types:
- Public AMIs: Available to all AWS users
- AWS Marketplace AMIs: From third-party vendors
- Custom AMIs: Created by you from existing instances

**Q18: Explain EC2 instance pricing models.**
- On-Demand: Pay per hour/second. No commitment. Best for unpredictable workloads.
- Reserved (1-3 years): Up to 72% discount. Best for steady-state workloads.
- Spot: Up to 90% discount. Can be interrupted. Best for fault-tolerant batch jobs.
- Savings Plans: Flexible commitment to compute usage. Up to 72% savings.
- Dedicated Hosts: Physical servers. For licensing compliance.

**Q19: What is the difference between Spot Instances and On-Demand?**
- On-Demand: Fixed price, guaranteed availability, pay by the second
- Spot: Variable price (bid-based), can be interrupted with 2-minute notice, up to 90% cheaper. Use for batch processing, CI/CD, data analysis, and workloads that can handle interruption.

**Q20: What is an Elastic IP and when would you use it?**
An Elastic IP is a static public IPv4 address. Use cases:
- When you need a fixed IP that survives instance stop/start
- For DNS records pointing to your instance
- For failover (quickly remap to another instance)
Note: Free when associated with a running instance. Charged when not in use.

**Q21: What are EC2 Security Groups?**
Security Groups are virtual firewalls for EC2 instances:
- Stateful: Return traffic is automatically allowed
- Allow rules only (no deny rules)
- Applied at instance level
- Default: Deny all inbound, allow all outbound
- Can reference other security groups
- Changes take effect immediately

**Q22: What is EBS (Elastic Block Store)?**
EBS provides persistent block storage for EC2 instances. Types:
- gp3/gp2: General purpose SSD (most workloads)
- io2/io1: Provisioned IOPS SSD (databases)
- st1: Throughput optimized HDD (big data)
- sc1: Cold HDD (infrequently accessed)
Key features: Snapshots, encryption, resizing, multi-attach (io1/io2)

**Q23: What is the difference between EBS and Instance Store?**
- EBS: Persistent storage, survives stop/start, can be detached/reattached, supports snapshots
- Instance Store: Temporary (ephemeral) storage, physically attached to host, data lost on stop/terminate, very high I/O performance, no extra cost

**Q24: What is an EC2 Placement Group?**
Placement Groups control how instances are placed on hardware:
- Cluster: Instances in single AZ, low-latency networking (HPC)
- Spread: Instances on different hardware, max 7 per AZ (critical apps)
- Partition: Instances in logical partitions on separate racks (Hadoop, Kafka)

**Q25: How do you troubleshoot an EC2 instance that won't start?**
1. Check instance state and status checks in console
2. Review system log (Actions → Monitor → Get System Log)
3. Check instance screenshot (Actions → Monitor → Get Screenshot)
4. Verify instance type is available in the AZ
5. Check EBS volume limits and status
6. Verify security group and network configuration
7. Check IAM permissions
8. Try stopping and starting (not just rebooting)

**Q26: What is EC2 User Data?**
User Data is a script that runs when an instance first launches. Used to:
- Install software packages
- Start services
- Download application code
- Configure the instance
Runs as root. Executes only on first boot (unless configured otherwise).

**Q27: What is an EC2 Launch Template?**
A Launch Template stores instance configuration for reuse:
- AMI ID, instance type, key pair
- Security groups, network settings
- Storage configuration
- User data script
- IAM instance profile
Used with Auto Scaling Groups and for consistent instance launches.

**Q28: What are EC2 Status Checks?**
Two types of status checks:
- System Status Check: AWS infrastructure issues (hardware, network, power). Solution: Stop and start instance (moves to new hardware).
- Instance Status Check: Software/OS issues. Solution: Reboot, fix OS configuration.

**Q29: How do you connect to an EC2 instance?**
Methods:
- SSH (Linux): ssh -i key.pem ec2-user@ip
- RDP (Windows): Remote Desktop with public IP and password
- EC2 Instance Connect: Browser-based SSH from console
- Session Manager (SSM): No SSH/ports needed, uses IAM for auth, logs all commands
- EC2 Serial Console: For boot-level troubleshooting

**Q30: What is EC2 Hibernate?**
Hibernate saves the in-memory (RAM) contents to EBS before stopping. On restart:
- RAM contents are loaded back
- Processes resume where they left off
- Faster boot than fresh start
Requirements: Encrypted EBS root volume, RAM < 150 GB, supported instance families.

---

## SECTION C: S3 & Storage (Questions 31-40)

**Q31: What is S3 and what are its key features?**
S3 (Simple Storage Service) is object storage with:
- 99.999999999% (11 nines) durability
- Unlimited storage capacity
- Objects up to 5 TB each
- Versioning, lifecycle management
- Multiple storage classes
- Server-side encryption
- Access control (policies, ACLs)
- Static website hosting
- Event notifications

**Q32: What is the difference between S3 storage classes?**
- S3 Standard: Frequently accessed, 99.99% availability
- S3 Standard-IA: Infrequent access, lower cost, retrieval fee
- S3 One Zone-IA: Single AZ, 20% cheaper than Standard-IA
- S3 Glacier Instant: Archive with millisecond retrieval
- S3 Glacier Flexible: Archive, minutes to hours retrieval
- S3 Glacier Deep Archive: Cheapest, 12-48 hour retrieval
- S3 Intelligent-Tiering: Auto-moves objects between tiers based on access patterns

**Q33: How does S3 versioning work?**
Versioning keeps multiple variants of an object:
- Must be explicitly enabled on the bucket
- Once enabled, cannot be disabled (only suspended)
- Each upload creates a new version with unique version ID
- Deleting adds a "delete marker" (previous versions remain)
- Protects against accidental deletion
- MFA Delete can require MFA for permanent deletions

**Q34: What is an S3 Lifecycle Policy?**
Lifecycle policies automate transitioning objects between storage classes or deleting them:
- Transition actions: Move to cheaper storage class after X days
- Expiration actions: Delete objects after X days
Example: Standard → Standard-IA (30 days) → Glacier (90 days) → Delete (365 days)

**Q35: What is S3 Cross-Region Replication (CRR)?**
CRR automatically replicates objects from a source bucket to a destination bucket in a different region. Requirements:
- Both buckets must have versioning enabled
- IAM role with replication permissions
- Can replicate entire bucket or specific prefixes/tags
Use cases: Compliance, latency reduction, disaster recovery

**Q36: How do you secure an S3 bucket?**
1. Block public access (default)
2. Bucket policies for resource-based access
3. IAM policies for user-based access
4. Enable encryption (SSE-S3, SSE-KMS, SSE-C)
5. Enable access logging
6. Use VPC endpoints for private access
7. Enable MFA Delete
8. Use pre-signed URLs for temporary access
9. Enable versioning
10. Use Object Lock for compliance

**Q37: What is a Pre-signed URL?**
A pre-signed URL grants temporary access to a private S3 object:
```bash
aws s3 presign s3://my-bucket/my-file.pdf --expires-in 3600
```
The URL includes credentials, expiration, and signature. Anyone with the URL can access the object until it expires.

**Q38: What is S3 Transfer Acceleration?**
S3 Transfer Acceleration uses CloudFront edge locations to speed up uploads:
- Client uploads to nearest edge location
- AWS backbone network transfers to S3 bucket
- Can be 50-500% faster for long-distance transfers
- Additional cost per GB transferred

**Q39: What is S3 Event Notification?**
S3 can trigger actions when events occur (object created, deleted, etc.):
- Lambda function (process uploaded files)
- SQS queue (queue for processing)
- SNS topic (fan-out notifications)
- EventBridge (complex event routing)

**Q40: What is the difference between S3 and EBS and EFS?**
- S3: Object storage, unlimited capacity, accessed via HTTP/API, cheapest
- EBS: Block storage, attached to single EC2 instance, like a hard drive
- EFS: File storage (NFS), shared across multiple EC2 instances, auto-scaling

---

## SECTION D: VPC & Networking (Questions 41-50)

**Q41: What is a VPC and why is it important?**
VPC (Virtual Private Cloud) is your isolated virtual network in AWS. Important because:
- Network isolation for security
- Control over IP addressing, subnets, routing
- Connect to on-premises networks (VPN/Direct Connect)
- Control inbound/outbound traffic
- Required for most AWS services

**Q42: What is the difference between public and private subnets?**
- Public subnet: Has route to Internet Gateway. Instances can have public IPs. Used for web servers, load balancers.
- Private subnet: No direct internet access. Uses NAT Gateway for outbound internet. Used for databases, application servers, backend services.

**Q43: What is a NAT Gateway?**
NAT (Network Address Translation) Gateway allows instances in private subnets to access the internet for updates, patches, etc., while preventing inbound connections from the internet. Managed by AWS, highly available within an AZ.

**Q44: What is the difference between Security Groups and NACLs?**
- Security Groups: Instance-level, stateful, allow rules only, evaluates all rules
- NACLs: Subnet-level, stateless, allow and deny rules, rules evaluated in order
Best practice: Use security groups as primary firewall, NACLs as additional defense layer.

**Q45: What is VPC Peering?**
VPC Peering connects two VPCs privately using AWS network (no internet). Rules:
- Can be same or different accounts/regions
- No transitive peering (A↔B, B↔C does NOT mean A↔C)
- CIDR ranges must not overlap
- Must update route tables in both VPCs

**Q46: What is AWS Transit Gateway?**
Transit Gateway is a central hub connecting multiple VPCs and on-premises networks. Unlike VPC Peering (point-to-point), Transit Gateway enables:
- Hub-and-spoke architecture
- Transitive routing
- Thousands of VPC connections
- Simplified management

**Q47: What is AWS VPN and Direct Connect?**
- VPN: Encrypted connection over public internet. Quick to set up. Variable performance.
- Direct Connect: Dedicated physical connection from on-premises to AWS. Consistent performance. Lower latency. Higher bandwidth (1-100 Gbps). Takes weeks to provision.

**Q48: What is a VPC Endpoint?**
VPC Endpoint allows private connection to AWS services without going through the internet:
- Gateway Endpoint: For S3 and DynamoDB (free, route table entry)
- Interface Endpoint: For other AWS services (uses ENI, has private IP, costs money)

**Q49: What is an Elastic Network Interface (ENI)?**
ENI is a virtual network card. Features:
- Primary private IP, one or more secondary IPs
- One Elastic IP per private IP
- One or more security groups
- MAC address
- Can be detached and attached to another instance (for failover)

**Q50: How do you design a highly available VPC architecture?**
- Use at least 2 AZs (preferably 3)
- Public and private subnets in each AZ
- Load balancer across AZs
- NAT Gateway in each AZ (for high availability)
- RDS Multi-AZ deployment
- Auto Scaling Group across AZs
- Route 53 health checks and failover routing

---

## SECTION E: Deployment & CI/CD (Questions 51-70)

**Q51: What is CI/CD and why is it important?**
- CI (Continuous Integration): Automatically build and test code on every commit
- CD (Continuous Delivery): Automatically deploy tested code to staging/production
Benefits: Faster releases, fewer bugs, consistent deployments, quick rollback, developer productivity

**Q52: What are the AWS CI/CD services?**
- CodeCommit: Git repository (deprecated for new users)
- CodeBuild: Build and test (compile, run tests, create artifacts)
- CodeDeploy: Deploy to EC2, ECS, Lambda
- CodePipeline: Orchestrate the entire CI/CD pipeline
- CodeArtifact: Package management (npm, pip, Maven)

**Q53: What is a buildspec.yml file?**
buildspec.yml is the configuration file for CodeBuild. It defines:
- Environment variables
- Install phase (install dependencies)
- Pre-build phase (run tests, login to registries)
- Build phase (compile code, build Docker images)
- Post-build phase (push images, create artifacts)
- Artifacts (files to output)
- Cache (speed up future builds)

**Q54: What is an appspec.yml file?**
appspec.yml is the configuration file for CodeDeploy. It defines:
- Files to copy and where
- Permissions to set
- Lifecycle hooks (scripts to run at each deployment stage)
- For ECS: Task definition, container name/port, load balancer info

**Q55: What are CodeDeploy deployment strategies?**
- In-place: Update instances one by one (downtime possible)
- Blue/Green (EC2): New instances created, traffic shifted, old terminated
- Blue/Green (ECS): New task set, traffic shifted via ALB
- Canary: Deploy to small percentage first, then all
- Linear: Gradually shift traffic in equal increments
- All-at-once: Deploy to all instances simultaneously

**Q56: How do you set up a Blue/Green deployment?**
For ECS:
1. Create two target groups in ALB
2. CodeDeploy application with ECS compute platform
3. Deployment group with Blue/Green config
4. Specify original (blue) and replacement (green) task sets
5. Configure traffic shifting (Canary, Linear, or All-at-once)
6. Set rollback triggers (CloudWatch alarms)
7. Deploy: New task set created → Health checks → Traffic shifts → Old task set terminated

**Q57: What is the difference between Rolling and Immutable deployments?**
- Rolling: Updates instances in batches. Some run old code, some new during deployment. Risk of inconsistency.
- Immutable: Creates entirely new instances with new code. Old instances untouched until verified. Safer, slower, more expensive temporarily.

**Q58: How does CodePipeline work?**
CodePipeline orchestrates CI/CD in stages:
1. Source stage: Detects code changes (GitHub, S3, ECR)
2. Build stage: Compiles and tests (CodeBuild)
3. Test stage: Additional testing (optional)
4. Approval stage: Manual approval (optional)
5. Deploy stage: Deploys to target (ECS, EC2, Lambda, S3)
Each stage has actions. Artifacts pass between stages.

**Q59: How do you handle secrets in CI/CD pipelines?**
Never hardcode secrets! Use:
- AWS Secrets Manager: For database credentials, API keys
- SSM Parameter Store: For configuration values (SecureString type)
- CodeBuild environment variables (from Secrets Manager/Parameter Store)
- IAM roles for service-to-service authentication
- buildspec.yml can reference Parameter Store values

**Q60: What is Infrastructure as Code (IaC)?**
IaC manages infrastructure using configuration files instead of manual processes:
- AWS CloudFormation (native AWS)
- Terraform (multi-cloud)
- AWS CDK (programming languages)
- Pulumi (programming languages)
Benefits: Version control, reproducibility, consistency, automation, documentation

**Q61: What is AWS CloudFormation?**
CloudFormation provisions AWS resources using templates (YAML/JSON):
- Declare resources in a template
- CloudFormation creates them in a stack
- Update stack by modifying template
- Delete stack removes all resources
- Supports drift detection, change sets, rollback

**Q62: What is the difference between CloudFormation and Terraform?**
- CloudFormation: AWS-only, free, native integration, YAML/JSON, AWS support
- Terraform: Multi-cloud, open source, HCL language, large community, state management
Choose CloudFormation for AWS-only. Choose Terraform for multi-cloud or team preference.

**Q63: What is AWS CDK (Cloud Development Kit)?**
CDK lets you define infrastructure using programming languages (TypeScript, Python, Java, C#, Go):
```typescript
const vpc = new ec2.Vpc(this, 'MyVpc', { maxAzs: 2 });
const cluster = new ecs.Cluster(this, 'Cluster', { vpc });
```
CDK synthesizes to CloudFormation templates. Best for developers who prefer code over YAML.

**Q64: What is Elastic Beanstalk and when would you use it?**
Elastic Beanstalk is a PaaS that handles deployment automatically:
- Upload code → Beanstalk handles: capacity, load balancing, auto-scaling, health monitoring
- Supports: Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker
- Use when: You want to deploy quickly without managing infrastructure
- Don't use when: You need fine-grained control over every resource

**Q65: What is the difference between ECS and EKS?**
- ECS: AWS-native container orchestrator. Simpler. Tighter AWS integration. Lower cost.
- EKS: Managed Kubernetes. More complex. Portable across clouds. Larger community.
Choose ECS for AWS-native, simpler deployments. Choose EKS for Kubernetes expertise, multi-cloud, or complex orchestration needs.

**Q66: What is AWS Fargate?**
Fargate is serverless compute for containers (ECS/EKS):
- No EC2 instances to manage
- Pay for vCPU and memory used
- Automatic scaling
- Each task runs in its own kernel
Best for: Variable workloads, small teams, when you don't want to manage servers

**Q67: How do you handle database migrations in deployments?**
Strategies:
1. Pre-deployment hook: Run migration script before new code deploys
2. Backward-compatible migrations: New code works with old AND new schema
3. Blue/Green database: Replicate DB, migrate replica, switch
4. Feature flags: Deploy code that supports both schemas, toggle after migration
5. Tools: Flyway, Liquibase, Prisma Migrate, Alembic

**Q68: What is a rollback strategy and how do you implement it?**
Rollback reverts to the previous working version:
- ECS: CodeDeploy automatically rolls back if health checks fail
- Elastic Beanstalk: Swap environment URLs (Blue/Green)
- Lambda: Shift traffic back to previous version
- EC2: Re-deploy previous artifact
- CloudFormation: Automatic rollback on stack failure
Always test rollback procedures before you need them!

**Q69: How do you monitor deployments?**
- CloudWatch Alarms: CPU, memory, error rates, latency
- CloudWatch Logs: Application logs, deployment logs
- X-Ray: Distributed tracing across services
- CodeDeploy deployment status and logs
- ALB target group health checks
- Custom health check endpoints (/health, /ready)
- SNS notifications for deployment events

**Q70: What is GitOps?**
GitOps uses Git as the single source of truth for infrastructure and application deployments:
- All changes go through Git (pull requests, reviews)
- Automated sync between Git and deployed state
- Tools: ArgoCD, Flux (for Kubernetes)
- AWS approach: CodePipeline triggered by Git events

---

## SECTION F: Containers & Serverless (Questions 71-85)

**Q71: What is Docker and why is it used in AWS deployments?**
Docker packages applications with all dependencies into containers:
- Consistent environments (dev = staging = production)
- Lightweight compared to VMs
- Fast startup times
- Easy to scale
AWS services: ECS, EKS, Fargate, ECR, App Runner

**Q72: What is a Dockerfile? Explain key instructions.**
```dockerfile
FROM node:18-alpine        # Base image
WORKDIR /app               # Set working directory
COPY package*.json ./      # Copy dependency files
RUN npm ci --production    # Install dependencies
COPY . .                   # Copy application code
EXPOSE 3000                # Document the port
USER node                  # Run as non-root user
CMD ["node", "server.js"]  # Default command
```

**Q73: What is Amazon ECR?**
ECR (Elastic Container Registry) is a managed Docker registry:
- Stores Docker images securely
- Integrated with ECS, EKS, Lambda
- Image vulnerability scanning
- Lifecycle policies (auto-delete old images)
- Cross-region and cross-account replication
- Encryption at rest

**Q74: What is an ECS Task Definition?**
Task Definition is a blueprint for running containers in ECS:
- Container image and tag
- CPU and memory allocation
- Port mappings
- Environment variables
- IAM role (task role for AWS API access)
- Log configuration
- Health check
- Volumes and mount points

**Q75: What is the difference between ECS Tasks and Services?**
- Task: A single running instance of a task definition. Can be short-lived.
- Service: Maintains a desired number of running tasks. Replaces unhealthy tasks. Integrates with load balancer. Supports rolling updates.

**Q76: How does ECS Service Auto Scaling work?**
ECS Service Auto Scaling adjusts the desired task count:
- Target tracking: Maintain CPU/memory at target value
- Step scaling: Add/remove tasks based on CloudWatch alarms
- Scheduled scaling: Scale at specific times
Works with Fargate (just tasks) or EC2 (tasks + EC2 Auto Scaling for instances)

**Q77: What is AWS Lambda?**
Lambda is serverless compute:
- Run code without provisioning servers
- Automatic scaling (0 to thousands of concurrent executions)
- Pay per request and compute time (millisecond billing)
- Supports: Node.js, Python, Java, Go, .NET, Ruby, custom runtimes
- Max: 15 minutes execution, 10 GB memory, 10 GB /tmp storage

**Q78: What are Lambda triggers?**
Common triggers:
- API Gateway (HTTP requests)
- S3 (file uploads)
- DynamoDB Streams (data changes)
- SQS (message queue)
- SNS (notifications)
- CloudWatch Events/EventBridge (scheduled, event-driven)
- ALB (HTTP requests)
- Cognito (authentication events)
- Kinesis (streaming data)

**Q79: What is Lambda Cold Start and how to minimize it?**
Cold start: Delay when Lambda creates a new execution environment (download code, start runtime, initialize).
Minimize by:
- Use smaller deployment packages
- Use Provisioned Concurrency (keeps instances warm)
- Choose lighter runtimes (Node.js, Python over Java)
- Keep initialization code minimal
- Use Lambda SnapStart (for Java)
- Use ARM architecture (Graviton2) for better performance

**Q80: What is API Gateway?**
API Gateway is a managed service for creating REST, HTTP, and WebSocket APIs:
- Request routing and transformation
- Authentication and authorization
- Rate limiting and throttling
- Caching
- API versioning
- SDK generation
- Integration with Lambda, HTTP endpoints, AWS services

**Q81: What is the difference between REST API and HTTP API in API Gateway?**
- REST API: Full-featured, more expensive, supports more features (caching, request validation, WAF)
- HTTP API: Simpler, cheaper (up to 71%), lower latency, supports JWT authorizers, OIDC
Choose HTTP API unless you need REST API-specific features.

**Q82: What is AWS Step Functions?**
Step Functions orchestrates multiple Lambda functions and AWS services into workflows:
- Visual workflow designer
- State machine based
- Error handling and retries
- Parallel execution
- Wait states (delays)
- Choice states (branching)
Use for: Order processing, data pipelines, ETL, microservice orchestration

**Q83: What is Amazon EventBridge?**
EventBridge is a serverless event bus:
- Routes events from AWS services, SaaS, custom applications
- Pattern matching rules
- Multiple targets per rule
- Schema registry for event schemas
- Archive and replay events

**Q84: What is AWS App Runner?**
App Runner is the simplest way to deploy containers or source code:
- Provide source code or container image
- App Runner handles: build, deploy, scale, load balance, encrypt
- Auto-scales based on traffic (including scale to zero)
- Best for simple web applications and APIs

**Q85: What is the difference between Fargate and Lambda?**
- Fargate: Runs containers (Docker), minutes to hours duration, choose CPU/memory, always running (or scale to 0 with ECS)
- Lambda: Runs functions (code), max 15 minutes, event-driven, scales per request, true pay-per-use
Choose Lambda for short, event-driven tasks. Choose Fargate for long-running containerized services.

---

## SECTION G: Database & Caching (Questions 86-95)

**Q86: What database services does AWS offer?**
- RDS: Managed relational (MySQL, PostgreSQL, Oracle, SQL Server, MariaDB)
- Aurora: High-performance MySQL/PostgreSQL compatible
- DynamoDB: Managed NoSQL (key-value and document)
- ElastiCache: In-memory caching (Redis, Memcached)
- DocumentDB: MongoDB compatible
- Neptune: Graph database
- Redshift: Data warehouse
- Keyspaces: Apache Cassandra compatible
- Timestream: Time-series database

**Q87: What is Amazon Aurora and how is it different from RDS?**
Aurora is AWS's MySQL/PostgreSQL compatible database:
- 5x faster than MySQL, 3x faster than PostgreSQL
- Storage auto-scales up to 128 TB
- 6 copies of data across 3 AZs
- Up to 15 read replicas (vs 5 for RDS)
- Continuous backup to S3
- Aurora Serverless for variable workloads
- Higher cost than standard RDS

**Q88: What is RDS Multi-AZ?**
Multi-AZ creates a standby replica in a different AZ:
- Synchronous replication
- Automatic failover (60-120 seconds)
- Same DNS endpoint (failover is transparent)
- Not for read scaling (standby is not accessible)
- Used for high availability and disaster recovery

**Q89: What is the difference between Multi-AZ and Read Replicas?**
- Multi-AZ: High availability. Synchronous. Automatic failover. Same region.
- Read Replicas: Read scaling. Asynchronous. Manual promotion. Can be cross-region.
You can use both together: Multi-AZ for HA + Read Replicas for performance.

**Q90: What is DynamoDB?**
DynamoDB is a fully managed NoSQL database:
- Single-digit millisecond latency at any scale
- Supports key-value and document data models
- Auto-scales throughput capacity
- Global tables (multi-region replication)
- DAX (in-memory caching for DynamoDB)
- Streams for change data capture
- On-demand or provisioned capacity pricing

**Q91: When would you choose DynamoDB over RDS?**
Choose DynamoDB: Key-value lookups, high traffic, simple queries, flexible schema, serverless architectures, massive scale
Choose RDS: Complex queries with JOINs, transactions, ACID compliance, structured data, reporting/analytics, existing SQL expertise

**Q92: What is ElastiCache and when do you use it?**
ElastiCache is managed in-memory caching:
- Redis: Rich data types, persistence, pub/sub, Lua scripting
- Memcached: Simple caching, multi-threaded
Use cases: Session storage, database query caching, real-time analytics, leaderboards, rate limiting

**Q93: What is the caching strategy for databases?**
- Lazy Loading: Load into cache on cache miss. Stale data possible.
- Write-Through: Write to cache on every database write. Always fresh. More writes.
- TTL (Time to Live): Expire cached data after time period. Balance freshness vs performance.
- Cache-Aside: Application manages cache directly. Most flexible.

**Q94: How do you handle database backups in AWS?**
- RDS: Automated backups (1-35 days retention), manual snapshots (indefinite)
- Aurora: Continuous backup to S3, point-in-time recovery
- DynamoDB: On-demand backups, continuous backups with PITR
- Cross-region: Copy snapshots to other regions for disaster recovery
Best practice: Test restore procedures regularly!

**Q95: What is Amazon RDS Proxy?**
RDS Proxy is a managed database proxy:
- Pools and shares database connections
- Reduces database connection overhead
- Improves application resilience to database failures
- Supports IAM authentication
- Best for Lambda (many short-lived connections) and applications with many database connections

---

## SECTION H: Monitoring, Logging & Security (Questions 96-110)

**Q96: What is CloudWatch and its key components?**
CloudWatch is AWS's monitoring service:
- Metrics: CPU, memory, disk, network, custom metrics
- Alarms: Trigger actions on threshold breaches
- Logs: Collect and analyze log files
- Dashboards: Custom visualizations
- Events/EventBridge: React to changes
- Insights: Anomaly detection, log queries
- Synthetics: Canary tests for endpoints

**Q97: What is the difference between CloudWatch and CloudTrail?**
- CloudWatch: Performance monitoring (metrics, logs, alarms). Answers: "How is my app performing?"
- CloudTrail: API activity logging (who did what). Answers: "Who made changes to my infrastructure?"
Both are essential. Use CloudWatch for ops, CloudTrail for security/audit.

**Q98: What is AWS X-Ray?**
X-Ray provides distributed tracing:
- Traces requests across services (Lambda, EC2, ECS, API Gateway)
- Identifies performance bottlenecks
- Visualizes service map
- Analyzes request patterns and errors
- Helps debug microservice architectures

**Q99: What is AWS WAF (Web Application Firewall)?**
WAF protects web applications from common exploits:
- SQL injection protection
- Cross-site scripting (XSS) protection
- Rate limiting
- IP whitelisting/blacklisting
- Geo-blocking
- Bot control
- Integrates with CloudFront, ALB, API Gateway

**Q100: What is AWS Shield?**
Shield protects against DDoS attacks:
- Shield Standard: Free, automatic, protects against common attacks
- Shield Advanced: Paid, enhanced protection, DDoS response team, cost protection

**Q101: What is AWS KMS (Key Management Service)?**
KMS manages encryption keys:
- Create and manage encryption keys
- Encrypt/decrypt data
- Key rotation (automatic yearly)
- Audit key usage via CloudTrail
- Integrated with most AWS services
- Customer managed keys vs AWS managed keys

**Q102: What is AWS Certificate Manager (ACM)?**
ACM provides free SSL/TLS certificates:
- Free public certificates
- Automatic renewal
- Integrated with ALB, CloudFront, API Gateway
- DNS or email validation
- Cannot be exported (used only with AWS services)

**Q103: What is Amazon GuardDuty?**
GuardDuty is an intelligent threat detection service:
- Analyzes CloudTrail, VPC Flow Logs, DNS logs
- Machine learning-based anomaly detection
- Detects: Unauthorized access, cryptocurrency mining, compromised instances
- No infrastructure to manage
- Findings sent to EventBridge for automation

**Q104: What is AWS Config?**
AWS Config tracks resource configurations:
- Records configuration changes over time
- Evaluates compliance against rules
- Alerts on non-compliant resources
- Auto-remediation via SSM Automation
- Example: Alert if S3 bucket becomes public

**Q105: How do you implement logging best practices in AWS?**
1. Enable CloudTrail in all regions
2. Send logs to centralized S3 bucket with encryption
3. Use CloudWatch Logs for application logs
4. Set retention policies to manage costs
5. Use CloudWatch Logs Insights for analysis
6. Set up alarms for critical log patterns
7. Use VPC Flow Logs for network monitoring
8. Enable access logging on ALB, S3, CloudFront

**Q106: What is AWS Systems Manager (SSM)?**
SSM manages infrastructure at scale:
- Session Manager: Secure shell access without SSH
- Parameter Store: Configuration and secrets
- Patch Manager: OS patching automation
- Run Command: Execute commands on instances
- Automation: Automate operational tasks
- Inventory: Collect instance metadata

**Q107: What are VPC Flow Logs?**
VPC Flow Logs capture IP traffic information:
- Capture at VPC, subnet, or ENI level
- Source/destination IPs and ports
- Accept/reject status
- Sent to CloudWatch Logs or S3
- Used for security analysis and troubleshooting

**Q108: What is AWS Trusted Advisor?**
Trusted Advisor inspects your environment and provides recommendations:
- Cost optimization (idle resources, reserved instance optimization)
- Performance (overutilized instances)
- Security (open ports, IAM issues)
- Fault tolerance (backups, Multi-AZ)
- Service limits (approaching quotas)

**Q109: How do you handle incident response in AWS?**
1. Detection: CloudWatch alarms, GuardDuty findings
2. Analysis: CloudTrail logs, VPC Flow Logs, CloudWatch Logs
3. Containment: Security group changes, IAM policy changes, instance isolation
4. Eradication: Remove compromised resources, rotate credentials
5. Recovery: Restore from backups, redeploy from clean AMIs
6. Lessons learned: Update procedures, improve monitoring

**Q110: What is AWS Organizations and how does it help with security?**
AWS Organizations centrally manages multiple accounts:
- Service Control Policies (SCPs) set permission boundaries
- Consolidated billing
- Organizational Units for account grouping
- Security benefits: Account isolation, centralized logging, consistent policies
- Example: SCP to prevent disabling CloudTrail in any account

---

## SECTION I: Advanced & Scenario-Based (Questions 111-120)

**Q111: Design a highly available web application on AWS.**
Architecture:
- Route 53 for DNS with health checks
- CloudFront for CDN
- ALB in 2+ AZs
- Auto Scaling Group (min 2 instances across AZs)
- Private subnets for app servers
- RDS Multi-AZ for database
- ElastiCache for session storage
- S3 for static assets
- CloudWatch for monitoring
- WAF for protection

**Q112: How would you migrate an on-premises application to AWS?**
AWS Migration Strategy (6 Rs):
1. Rehost (Lift & Shift): Move as-is to EC2
2. Replatform: Move with minor optimizations (e.g., to RDS)
3. Repurchase: Move to SaaS (e.g., to Salesforce)
4. Refactor: Re-architect for cloud-native
5. Retire: Decommission unnecessary apps
6. Retain: Keep on-premises (not ready to migrate)

**Q113: How do you optimize AWS costs?**
1. Right-size instances (CloudWatch metrics analysis)
2. Use Reserved Instances/Savings Plans for steady workloads
3. Use Spot Instances for fault-tolerant workloads
4. Delete unused resources (EIPs, old snapshots, idle LBs)
5. Use S3 lifecycle policies
6. Enable auto-scaling
7. Use Cost Explorer and Budgets
8. Consider Graviton (ARM) instances (20% cheaper)
9. Use CloudFront to reduce data transfer
10. Use VPC endpoints to avoid NAT Gateway costs

**Q114: How do you handle a sudden traffic spike?**
1. Auto Scaling Group increases instances (reactive)
2. Pre-warm ALB for expected spikes (contact AWS)
3. CloudFront caches static content at edge
4. ElastiCache reduces database load
5. DynamoDB auto-scaling or on-demand mode
6. Lambda auto-scales (increase concurrency limit if needed)
7. RDS Read Replicas for read-heavy traffic
8. SQS to queue requests during spike

**Q115: How do you implement disaster recovery on AWS?**
Strategies (cheapest to most expensive):
1. Backup & Restore: Store backups in another region. RTO: Hours.
2. Pilot Light: Minimal resources running in DR region. RTO: 10s of minutes.
3. Warm Standby: Scaled-down version running in DR region. RTO: Minutes.
4. Multi-Site Active/Active: Full production in multiple regions. RTO: Near zero.

**Q116: How do you secure a multi-tier application on AWS?**
- Web tier (public subnet): ALB + WAF, Security group allows 80/443
- App tier (private subnet): EC2/ECS, Security group allows traffic only from ALB
- DB tier (private subnet): RDS, Security group allows traffic only from app tier
- Encryption: In transit (TLS) and at rest (KMS)
- IAM roles for service-to-service auth
- VPC endpoints for AWS service access
- NACLs as additional defense layer

**Q117: How do you handle configuration management across environments?**
- SSM Parameter Store: Store config per environment (/myapp/prod/db-host)
- Secrets Manager: Rotate database credentials automatically
- CloudFormation parameters: Different values per stack
- Environment variables: Set in task definitions, Lambda config
- Feature flags: LaunchDarkly, AWS AppConfig
- Never hardcode environment-specific values in code!

**Q118: How would you set up a multi-region deployment?**
1. Route 53 latency-based routing
2. CloudFront for global CDN
3. Aurora Global Database (cross-region replication)
4. S3 Cross-Region Replication
5. DynamoDB Global Tables
6. CodePipeline deploying to multiple regions
7. Parameter Store in each region
8. Health checks and automatic failover

**Q119: What happens when an EC2 instance fails in an Auto Scaling Group?**
1. Health check fails (EC2 or ELB health check)
2. Auto Scaling marks instance as unhealthy
3. Instance is terminated
4. New instance launched from launch template
5. New instance registered with target group
6. Traffic starts flowing to new instance
Total time: 3-5 minutes typically

**Q120: How do you debug a deployment failure?**
1. Check CodePipeline execution history
2. Review CodeBuild logs in CloudWatch
3. Check CodeDeploy deployment events and logs
4. Review appspec.yml and lifecycle hook scripts
5. Check target group health in ALB
6. Review application logs in CloudWatch
7. Check security groups and network connectivity
8. Verify IAM roles and permissions
9. Check resource limits and quotas
10. Use X-Ray for distributed tracing

---

# QUICK REFERENCE: AWS CLI CHEAT SHEET

## EC2
```bash
aws ec2 describe-instances
aws ec2 start-instances --instance-ids i-xxxxx
aws ec2 stop-instances --instance-ids i-xxxxx
aws ec2 terminate-instances --instance-ids i-xxxxx
aws ec2 create-security-group --group-name MySG --description "My SG"
```

## S3
```bash
aws s3 ls
aws s3 mb s3://bucket-name
aws s3 cp file.txt s3://bucket-name/
aws s3 sync ./folder s3://bucket-name/folder
aws s3 rb s3://bucket-name --force
```

## ECS
```bash
aws ecs list-clusters
aws ecs describe-services --cluster my-cluster --services my-service
aws ecs update-service --cluster my-cluster --service my-service --desired-count 3
aws ecs register-task-definition --cli-input-json file://task-def.json
```

## Lambda
```bash
aws lambda list-functions
aws lambda invoke --function-name myFunc output.json
aws lambda update-function-code --function-name myFunc --zip-file fileb://code.zip
```

## CloudFormation
```bash
aws cloudformation create-stack --stack-name myStack --template-body file://template.yaml
aws cloudformation update-stack --stack-name myStack --template-body file://template.yaml
aws cloudformation delete-stack --stack-name myStack
aws cloudformation describe-stacks --stack-name myStack
```

## IAM
```bash
aws iam create-user --user-name myuser
aws iam create-role --role-name myrole --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name myrole --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
```

---

# SUMMARY TABLE: WHICH SERVICE TO USE WHEN

| Scenario | Service |
|----------|---------|
| Host a website | EC2 + ALB or S3 + CloudFront |
| Run containers | ECS Fargate or EKS |
| Serverless API | Lambda + API Gateway |
| CI/CD pipeline | CodePipeline + CodeBuild + CodeDeploy |
| Infrastructure as Code | CloudFormation or CDK |
| Managed database | RDS or Aurora |
| NoSQL database | DynamoDB |
| Caching | ElastiCache |
| DNS management | Route 53 |
| CDN | CloudFront |
| Container registry | ECR |
| Monitoring | CloudWatch |
| Secrets | Secrets Manager |
| Configuration | SSM Parameter Store |
| File storage | S3 |
| Auto scaling | EC2 Auto Scaling + ALB |
| Simple deployment | Elastic Beanstalk |
| Simple container deploy | App Runner |

---

Document prepared for comprehensive AWS deployment and build services study.
Covers 20+ AWS services with step-by-step guides and 120 interview questions with detailed answers.
