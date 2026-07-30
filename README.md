# EC2 Web Server Deployment on AWS

A beginner-friendly AWS project demonstrating how to deploy a web server on an Amazon EC2 instance.

---

## 📖 Project Overview

This project covers the complete deployment of a web server on AWS using Amazon EC2. It includes networking, security, server configuration, and website deployment.

---

## 🏗️ Architecture

<p align="center">
  <img src="screenshots/architecture.png" alt="Architecture Diagram" width="800">
</p>

---

## ☁️ AWS Services Used

- Amazon VPC
- Amazon EC2
- Security Groups
- IAM Role
- Amazon EBS

---

## 💻 Software Installed

- NGINX
- Apache
- PHP

---

## 🚀 Project Steps

1. Create a VPC
2. Create a Public Subnet
3. Attach an Internet Gateway
4. Configure Route Table
5. Create a Security Group
6. Launch an EC2 Instance
7. Connect using SSH
8. Install NGINX
9. Install Apache
10. Install PHP
11. Deploy a Sample Website

---

## ⚙️ Installation Commands

### Update the System

```bash
sudo dnf update -y
```

### Install NGINX

```bash
sudo dnf install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

### Install Apache

```bash
sudo dnf install httpd -y
sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl status httpd
```

### Install PHP

```bash
sudo dnf install php php-fpm php-mysqlnd -y
php -v
```

> **Note:** NGINX and Apache both use **port 80**, so run only one web server at a time unless you change the configuration.

---

## 📸 Screenshots

### VPC

![VPC](screenshots/vpc.png)

---


### Public Subnet

![Subnet](screenshots/subnet.png)

---


### EC2 Instance

![EC2](screenshots/ec2.png)

---


### NGINX Running

![NGINX](screenshots/nginx-server-running.png)

---


### Apache Running

![Apache](screenshots/apache-server-running.png)

---


## ✅ Verification

- EC2 Instance Running
- SSH Connected Successfully
- NGINX Installed
- Apache Installed
- PHP Installed
- Website Accessible via Public IP

---

## 📁 Project Structure

```text
ec2-web-server-deployment/
│
├── .gitignore
├── README.md
├── screenshots/
│   ├── architecture.png
│   ├── vpc.png
│   ├── subnet.png
│   ├── ec2.png
│   ├── apache-server-running.png
│   └── nginx-server-running.png
│
└── website/
    └── index.html
```

---

## 📚 Learning Outcomes

- Built a custom VPC and Public Subnet
- Configured an Internet Gateway and Route Table
- Secured the EC2 instance using Security Groups
- Connected to the instance using SSH
- Installed and managed NGINX, Apache, and PHP
- Deployed and verified a sample web application

---

## 📝 Conclusion

This project demonstrates how to deploy a web server on AWS using Amazon EC2, VPC, Security Groups, IAM, and EBS. It also covers installing NGINX, Apache, PHP, and hosting a sample website, providing a solid foundation in AWS infrastructure and Linux server management.