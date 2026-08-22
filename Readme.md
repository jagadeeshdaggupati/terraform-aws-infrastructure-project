# Terraform AWS EC2 + Application Load Balancer Project

## 📌 Project Overview

This project demonstrates how to use **Terraform** to provision AWS infrastructure using **Infrastructure as Code (IaC)**.

Using Terraform, I created multiple **Amazon EC2 web servers** and configured an **Application Load Balancer (ALB)** to distribute incoming HTTP traffic between the servers.

Each EC2 instance hosts a simple web page with different content, allowing the load balancing behavior to be demonstrated through the ALB DNS name.

The entire infrastructure was provisioned using Terraform instead of manually creating the resources through the AWS Management Console.

---

## 🏗️ Architecture

```text
                         Internet
                            |
                            |
                            v
                +-----------------------+
                | Application Load      |
                | Balancer (ALB)        |
                +-----------+-----------+
                            |
                     Target Group
                            |
                 +----------+----------+
                 |                     |
                 v                     v
          +-------------+       +-------------+
          | EC2 Server 1|       | EC2 Server 2|
          +-------------+       +-------------+
                 |                     |
                 v                     v
           Web Application       Web Application
```

---

## 🚀 Technologies Used

* **Terraform**
* **Amazon Web Services (AWS)**
* **Amazon EC2**
* **Application Load Balancer (ALB)**
* **Target Groups**
* **Security Groups**
* **AWS VPC**
* **Linux / Ubuntu**
* **Git**
* **GitHub**

---

## 🎯 Project Objectives

The main objectives of this project were:

* Understand Terraform fundamentals.
* Implement Infrastructure as Code using Terraform.
* Provision EC2 instances using Terraform.
* Configure EC2 instances using user-data scripts.
* Create AWS Security Groups using Terraform.
* Create an Application Load Balancer.
* Create and configure a Target Group.
* Register EC2 instances with the Target Group.
* Configure an ALB Listener.
* Expose the application through the ALB DNS name.
* Verify that traffic can reach the backend EC2 instances.

---

## 📂 Project Structure

```text
Terraform/
│
├── main.tf
├── provider.tf
├── variable.tf
├── userdata1.sh
├── userdata2.sh
├── README.md
├── .gitignore
├── .terraform.lock.hcl
│
└── screenshots/
    ├── 01-ec2-instances.png
    ├── 02-target-group.png
    ├── 03-load-balancer.png
    ├── 04-server-1.png
    └── 05-server-2.png
```

---

## ⚙️ Terraform Configuration Files

### `provider.tf`

Defines the AWS provider used by Terraform and specifies the AWS region in which the infrastructure is deployed.

### `main.tf`

Contains the main AWS infrastructure configuration, including resources such as:

* EC2 instances
* Security Groups
* Application Load Balancer
* Target Group
* ALB Listener

### `variable.tf`

Contains variables used by the Terraform configuration to make the infrastructure more flexible and reusable.

### `userdata1.sh`

Bootstrap script used to configure the first EC2 instance and deploy its web page.

### `userdata2.sh`

Bootstrap script used to configure the second EC2 instance and deploy its web page.

---

# 🔄 Deployment Process

## 1. Terraform Initialization

Terraform was initialized using:

```bash
terraform init
```

This initializes the working directory and downloads the required Terraform provider plugins.

---

## 2. Terraform Validation

The configuration can be validated using:

```bash
terraform validate
```

This verifies that the Terraform configuration is syntactically valid.

---

## 3. Terraform Plan

Before creating the infrastructure, the Terraform execution plan can be reviewed using:

```bash
terraform plan
```

This shows the AWS resources Terraform intends to create.

---

## 4. Terraform Apply

The infrastructure is deployed using:

```bash
terraform apply
```

After reviewing the plan, Terraform creates the configured AWS resources.

---

# ☁️ AWS Infrastructure

## EC2 Instances

Two EC2 instances are provisioned as backend web servers.

Each server runs a simple web application using the corresponding user-data script.

The servers display different content so that the load balancing behavior can be easily identified.

---

## Target Group

The EC2 instances are registered with an AWS Target Group.

The Target Group acts as the collection of backend servers that can receive traffic from the Application Load Balancer.

The ALB forwards incoming requests to healthy targets in this Target Group.

---

## Application Load Balancer

An AWS Application Load Balancer is configured as the public entry point for the application.

Instead of directly accessing the EC2 instances, users access the application using the ALB DNS name.

Example:

```text
http://<ALB-DNS-NAME>
```

The ALB then forwards the request to a healthy backend EC2 instance.

---

# 🌐 Application Demonstration

The two EC2 servers host different web pages.

### Server 1

Displays:

```text
Terraform Project Server 1
```

### Server 2

Displays:

```text
My First Terraform Project
```

When accessing the application through the ALB DNS name, requests can be forwarded to the configured backend instances.

This provides a simple demonstration of traffic distribution through an AWS Application Load Balancer.

---

# 📸 Project Screenshots

## 1. EC2 Instances

This screenshot shows the EC2 instances created for the project.

![EC2 Instances](screenshots/05-ec2-instances.png)

---

## 2. Target Group

This screenshot shows the Target Group configured to route traffic to the EC2 backend instances.

![Target Group](screenshots/06-target-group.png)

---

## 3. Application Load Balancer

This screenshot shows the Application Load Balancer created for the project.

![Application Load Balancer](screenshots/07-load-balancer.png)

---

## 4. Server 1 Application

The first EC2 instance serves a web page displaying:

**Terraform Project Server 1**

![Server 1](screenshots/08-server-1.png)

---

## 5. Server 2 Application

The second EC2 instance serves a different web page displaying:

**My First Terraform Project**

![Server 2](screenshots/09-server-2.png)

---

# 🔐 Security Considerations

Terraform state files are intentionally excluded from the GitHub repository.

The `.gitignore` file excludes:

```text
terraform.tfstate
terraform.tfstate.backup
.terraform/
*.tfvars
```

The Terraform provider lock file:

```text
.terraform.lock.hcl
```

is intentionally **not ignored** and can be committed to GitHub so that provider versions remain consistent.

AWS credentials should never be hard-coded into Terraform configuration files or committed to GitHub.

---

# 🧹 Destroying the Infrastructure

After completing the project, the AWS resources can be removed using:

```bash
terraform destroy
```

Review the resources that Terraform plans to remove and confirm with:

```text
yes
```

This helps prevent unnecessary AWS charges.

---

# 💡 Important Terraform Commands

```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform show
terraform destroy
```

---

# 🎓 What I Learned

Through this project, I gained hands-on experience with:

* Infrastructure as Code using Terraform
* Terraform providers
* Terraform resources
* Terraform variables
* Terraform state management
* EC2 provisioning
* EC2 user-data
* AWS Security Groups
* Application Load Balancers
* Target Groups
* ALB Listeners
* AWS networking
* Deploying infrastructure using Terraform
* Git and GitHub

---

# ⭐ Project Summary

This project demonstrates how Terraform can be used to provision and manage AWS infrastructure using Infrastructure as Code.

Two EC2 web servers were provisioned and placed behind an AWS Application Load Balancer. The ALB provides a single public endpoint and forwards incoming HTTP requests to the backend EC2 instances through a Target Group.

### Architecture Summary

```text
Terraform
    ↓
AWS Infrastructure
    ↓
EC2 Server 1 + EC2 Server 2
    ↓
Target Group
    ↓
Application Load Balancer
    ↓
ALB DNS
    ↓
Web Application
```

This project provided practical experience in combining **Terraform + AWS EC2 + Application Load Balancer** into a working cloud infrastructure deployment.

---

## 👨‍💻 Author

**Jagadeesh D**

DevOps / Cloud Engineering Portfolio Project

