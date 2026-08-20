<div align="center">

# ☁️ AWS Three-Tier Architecture

### Secure and Scalable Cloud Application Architecture

Built using AWS VPC, Application Load Balancer, EC2, RDS MySQL, private subnets, and Security Groups.

<br>

![AWS](https://img.shields.io/badge/AWS-Cloud-orange?style=for-the-badge&logo=amazonaws)
![EC2](https://img.shields.io/badge/Amazon%20EC2-Compute-orange?style=for-the-badge&logo=amazonec2)
![VPC](https://img.shields.io/badge/Amazon%20VPC-Networking-blue?style=for-the-badge&logo=amazonaws)
![RDS](https://img.shields.io/badge/Amazon%20RDS-MySQL-blue?style=for-the-badge&logo=amazonrds)
![Linux](https://img.shields.io/badge/Linux-Server-black?style=for-the-badge&logo=linux)

</div>

---

## 📌 Project Overview

This project demonstrates the design and implementation of a **three-tier application architecture on AWS**.

The architecture separates the application into three logical layers:

- **Presentation Layer** – Application Load Balancer
- **Application Layer** – Private EC2 instance running the application
- **Database Layer** – Amazon RDS MySQL

The infrastructure was designed using AWS networking and security best practices, with public and private subnets and controlled communication between the different layers.

---

## 🏗️ Architecture Diagram

```mermaid
flowchart TD
    User["🌐 Internet / User"]

    subgraph AWS["☁️ AWS Cloud"]
        ALB["⚖️ Application Load Balancer"]

        subgraph VPC["🔷 Amazon VPC"]
            subgraph Public["🌐 Public Subnet"]
                ALB
            end

            subgraph PrivateApp["🔒 Private Application Subnet"]
                EC2["🖥️ EC2 Application Server"]
            end

            subgraph PrivateDB["🔐 Private Database Subnet"]
                RDS["🗄️ Amazon RDS MySQL"]
            end
        end
    end

    User --> ALB
    ALB --> EC2
    EC2 --> RDS
```

### 🔄 Request Flow

```text
User
  │
  ▼
Application Load Balancer
  │
  ▼
Private EC2 Application Server
  │
  ▼
Amazon RDS MySQL
```

---

## ☁️ AWS Services Used

| AWS Service | Role in Project |
|---|---|
| **Amazon VPC** | Created the isolated cloud network |
| **Amazon EC2** | Hosted the application server |
| **Application Load Balancer** | Distributed incoming application traffic |
| **Amazon RDS MySQL** | Provided the database layer |
| **Security Groups** | Controlled inbound and outbound traffic |
| **Public Subnets** | Hosted public-facing infrastructure |
| **Private Subnets** | Hosted application and database resources |
| **Route Tables** | Controlled traffic routing |
| **Internet Gateway** | Provided internet connectivity |
| **EC2 Instance Connect Endpoint** | Enabled private EC2 access |

---

## 🧩 Architecture Components

### 1. Presentation Layer

**Application Load Balancer**

- Receives incoming HTTP requests.
- Distributes traffic to the application server.
- Uses a Target Group to manage the application instance.
- Performs health checks to verify application availability.

### 2. Application Layer

**Private EC2 Instance**

- Runs the application.
- Deployed inside a private subnet.
- Does not require a public IP.
- Communicates with the RDS database through controlled security rules.

### 3. Database Layer

**Amazon RDS MySQL**

- Provides the application database.
- Deployed inside the private network.
- Not directly exposed to the internet.
- Database access is restricted to the application layer.

---

## 🌐 Network Architecture

The VPC is divided into public and private network segments.

### Public Network

Contains resources that need internet-facing access, such as the Application Load Balancer.

### Private Application Network

Contains the EC2 application server and prevents direct internet access to the application instance.

### Private Database Network

Contains the RDS MySQL database and restricts access to authorized application traffic.

---

## 🔐 Security Configuration

Security Groups were configured to control communication between the different layers.

### Load Balancer

Allows incoming application traffic from users.

### EC2 Application Server

Allows application traffic only from the Application Load Balancer.

### RDS MySQL

Allows database traffic only from the application server.

This creates a controlled communication flow:

**Internet → ALB → EC2 → RDS**

---

## ⚙️ Implementation

### Step 1 — VPC Configuration

- Created the VPC.
- Created public and private subnets.
- Configured route tables.
- Attached the Internet Gateway.
- Configured subnet routing.

### Step 2 — Security Groups

Created and configured Security Groups for:

- Application Load Balancer
- EC2 application server
- RDS database

### Step 3 — Database Setup

- Created an Amazon RDS MySQL database.
- Configured the database within the private network.
- Configured database connectivity from the application layer.

### Step 4 — EC2 Application Server

- Launched an EC2 instance.
- Placed the instance inside a private subnet.
- Configured the application server.
- Connected the application to the RDS database.

### Step 5 — Application Load Balancer

- Created an Application Load Balancer.
- Created a Target Group.
- Registered the EC2 instance.
- Configured the listener.
- Configured health checks.

### Step 6 — Private EC2 Access

Configured an **EC2 Instance Connect Endpoint** to access the private EC2 instance without assigning a public IP address.

### Step 7 — Testing

- Tested the application through the Load Balancer.
- Verified Target Group health.
- Verified application-to-database connectivity.
- Confirmed the application was accessible through the Load Balancer.

---

## 🧪 Testing & Validation

| Test | Result |
|---|---|
| Load Balancer access | ✅ Successful |
| Target Group health check | ✅ Healthy |
| EC2 application connectivity | ✅ Successful |
| EC2 → RDS connectivity | ✅ Successful |
| Private subnet configuration | ✅ Verified |
| Security Group communication | ✅ Verified |
| Database connectivity | ✅ Successful |

---

## 🎯 Project Outcome

Successfully designed and implemented a **secure three-tier AWS application architecture** with:

- ⚖️ Load-balanced application traffic
- 🔒 Private application infrastructure
- 🗄️ Private MySQL database
- 🔐 Layered network security
- 🌐 VPC-based network segmentation
- 🔑 Private EC2 access
- ❤️ Application health monitoring

---

## 📚 Key Learning Outcomes

Through this project, I gained hands-on experience with:

- AWS VPC
- Public and private subnet design
- Amazon EC2
- Application Load Balancer
- Target Groups
- Health Checks
- Amazon RDS MySQL
- Security Groups
- Route Tables
- Internet Gateway
- EC2 Instance Connect Endpoint
- Private network communication
- Three-tier cloud architecture

---

## 🚀 Skills Demonstrated

**Cloud:** AWS

**Compute:** Amazon EC2

**Networking:** VPC, Subnets, Route Tables, Internet Gateway, Security Groups, VPC Peering concepts

**Load Balancing:** Application Load Balancer, Target Groups, Health Checks

**Database:** Amazon RDS, MySQL

**Operating System:** Linux

**Cloud Architecture:** Three-Tier Architecture, Public/Private Network Design

---

## ⭐ Project Highlights

- Designed a production-style three-tier architecture.
- Separated application and database layers using private subnets.
- Implemented traffic distribution using Application Load Balancer.
- Connected a private EC2 application to Amazon RDS MySQL.
- Implemented layered security using Security Groups.
- Used EC2 Instance Connect Endpoint for private server access.
- Tested end-to-end application and database connectivity.

---

<div align="center">

## ☁️ AWS Cloud Infrastructure Project

**Designed • Deployed • Tested • Documented**

⭐ Thanks for visiting this project!

</div>
