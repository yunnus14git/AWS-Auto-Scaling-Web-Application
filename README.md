# AWS-Auto-Scaling-Web-Application
Highly Available Web Application using AWS EC2, ALB, Auto Scaling and CloudWatch

## Project Overview
This project demonstrates a highly available and scalable web application built using Amazon Web Services (AWS).

The application uses an Application Load Balancer to distribute incoming HTTP traffic across multiple EC2 instances. An Auto Scaling Group automatically adjusts the number of EC2 instances based on CPU utilization.

## Architecture


## Architecture

```mermaid
flowchart TD
    A[User / Internet] --> B[Application Load Balancer]
    B --> C[Target Group]
    C --> D[EC2 Instance 1]
    C --> E[EC2 Instance 2]
    C --> F[EC2 Instance 3]
    G[Auto Scaling Group] --> D
    G --> E
    G --> F
    H[Amazon CloudWatch] --> G
```

**Traffic Flow:** User → Application Load Balancer → Target Group → EC2 Instances

The Auto Scaling Group manages EC2 instances, while CloudWatch monitors CPU utilization and supports automatic scaling.


**User → Application Load Balancer → Target Group → EC2 Instances**

The Auto Scaling Group manages EC2 instances, while CloudWatch monitors CPU utilization and supports automatic scaling.


## AWS Services Used

- **Amazon EC2:** Hosts the web application.
- **Amazon VPC:** Provides network infrastructure.
- **Application Load Balancer:** Distributes incoming traffic.
- **Auto Scaling Group:** Automatically adjusts EC2 capacity.
- **Amazon CloudWatch:** Monitors CPU utilization.
- **IAM:** Provides permissions to AWS resources.
- **Amazon Linux 2023:** Operating system.
- **Apache:** Web server.

## Key Features

- High availability across two Availability Zones.
- Load balancing using an Application Load Balancer.
- Automatic EC2 scaling based on CPU utilization.
- Health checks through the Target Group.
- Static website hosted using Apache.

## Auto Scaling Configuration

- Minimum capacity: 1
- Desired capacity: 2
- Maximum capacity: 3
- CPU target tracking: 50%

*These are the intended project settings; verify the current AWS configuration before using them as final values.*

## Technologies

AWS | Linux | Apache | Git | GitHub

## Learning Outcomes

- Created AWS networking infrastructure.
- Configured EC2 instances and Apache.
- Created an Application Load Balancer.
- Configured an Auto Scaling Group.
- Tested automatic scaling and instance replacement.
- Documented the project using GitHub.

## Project Screenshots

### VPC and Networking
![VPC](screenshots/vpc.png)

### EC2 Instances
![EC2 Instances](screenshots/Running_instances.png)

### Target Group
![Target Group](screenshots/target_group.png)

### Auto Scaling Group
![Auto Scaling Group](screenshots/ASG.png)

### Scaling Policy
![Scaling Policy](screenshots/ASG-Policy.png)

### Live Application
![Live Website](screenshots/ALB.png)

## Author

Yunnus Mangalgiri
Cloud & DevOps Fresher

