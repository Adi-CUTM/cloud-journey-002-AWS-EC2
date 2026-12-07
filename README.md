<div align="center">

<img src="assets/banner-ec2.png" alt="Project 002 - AWS EC2 Instance Launch, Access and Management" width="100%">

**AWS CLOUD ENGINEERING | COMPUTE | LINUX SERVER ADMINISTRATION**

<p>
  <img src="https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge&logo=amazonec2" alt="AWS EC2">
  <img src="https://img.shields.io/badge/Project-002-blue?style=for-the-badge" alt="Project 002">
  <img src="https://img.shields.io/badge/OS-Amazon%20Linux%202023-green?style=for-the-badge&logo=amazonlinux" alt="Amazon Linux 2023">
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Status Completed">
</p>

*Learn by Building. Secure by Design. Improve with Every Project.*

</div>

---

## 🧭 Project Navigation

| Section                                        | Description                      |
| ---------------------------------------------- | -------------------------------- |
| [📌 Overview](#-overview)                      | Introduction to the project      |
| [🎯 Objectives](#-objectives)                  | Learning goals                   |
| [🧰 Services](#-services-and-technologies)     | AWS services and tools used      |
| [🧩 Architecture](#-architecture)              | How the pieces fit together      |
| [🔧 Configuration](#-ec2-instance-configuration) | Instance settings              |
| [🚀 Implementation](#-implementation)          | Step-by-step walkthrough         |
| [✅ Status](#-project-status)                  | Task completion                  |
| [📸 Assets](#-project-assets)        | Visual project evidence          |
| [🔐 Security](#-security-and-cost-considerations) | Security and cost notes       |
| [🧠 Learnings](#-key-learnings)                | Key takeaways                    |
| [🎤 Interview Prep](#-interview-preparation)   | Interview questions              |
| [🔮 Future](#-future-improvements)             | Next steps                       |

---

## 📌 Overview

This project demonstrates how to launch, configure, access, manage, and monitor an Amazon EC2 instance using the AWS Management Console.

I deployed a Linux-based EC2 instance, established secure SSH access from Windows PowerShell, installed and configured the Apache web server, and hosted a custom website accessible through the instance's public IPv4 address.

I also practiced EC2 lifecycle operations, reviewed CloudWatch monitoring metrics, inspected EBS storage, and checked AWS billing information.

This project is part of my **AWS Cloud Journey**, focused on developing practical cloud engineering and cloud security skills.

---

## 🎯 Objectives

- [x] Understand the fundamentals of Amazon EC2.
- [x] Launch and configure an EC2 instance.
- [x] Create and configure an SSH key pair.
- [x] Configure security group inbound rules.
- [x] Connect to an EC2 Linux instance using SSH.
- [x] Install and configure Apache HTTP Server.
- [x] Host a custom HTML website.
- [x] Understand EC2 reboot, stop, and start operations.
- [x] Review CloudWatch monitoring metrics.
- [x] Understand EBS storage and AWS billing considerations.
- [x] Practice basic AWS resource management.

---

## 🧰 Services and Technologies

| Service / Technology | Purpose                               |
| -------------------- | ------------------------------------- |
| Amazon EC2           | Virtual server hosting                |
| Amazon Linux 2023    | Operating system                      |
| Security Groups      | Instance-level network access control |
| SSH                  | Secure remote server access           |
| Apache HTTP Server   | Web server                            |
| Amazon EBS           | Persistent block storage              |
| Amazon CloudWatch    | Instance monitoring                   |
| AWS Billing          | Cost awareness and usage review       |
| HTML                 | Custom website content                |
| Windows PowerShell   | SSH client                            |

---

## 🧩 Architecture

A browser reaches the website hosted on an Apache web server running inside an EC2 instance. The administrator connects separately over SSH. Both paths are filtered by the same security group.

```text
                  Internet
                     |
               Web Browser
                     |
                  HTTP :80
                     |
             AWS Security Group
                     |
              Amazon EC2
             Amazon Linux 2023
                     |
              Apache HTTPD
                     |
             /var/www/html/
                     |
                 index.html


Administrator (Windows PowerShell)
                     |
                  SSH :22
                     |
             AWS Security Group
                     |
                 Amazon EC2
```

---

## 🔧 EC2 Instance Configuration

| Configuration          | Value                   |
| ---------------------- | ----------------------- |
| Instance Name          | Project-002-First-EC2   |
| AWS Region             | Asia Pacific (Mumbai)   |
| Region Code            | `ap-south-1`            |
| Operating System       | Amazon Linux 2023       |
| Key Pair               | `project-002-ec2-key`   |
| Security Group         | `project-002-ec2-sg`    |
| Web Server             | Apache HTTP Server      |
| Website Protocol / Port | HTTP / 80              |
| Remote Access Protocol / Port | SSH / 22         |

---

## 🚀 Implementation

### Step 1: Launching the EC2 Instance

Created an EC2 instance using the AWS Management Console.

Selected Amazon Linux 2023 as the operating system and configured the required instance settings.

Created a new key pair named `project-002-ec2-key` for SSH authentication.

### Step 2: Configuring the Security Group

Created a security group named `project-002-ec2-sg` with the following inbound rules:

| Type | Protocol | Port | Source      | Purpose                     |
| ---- | -------- | ---: | ----------- | --------------------------- |
| SSH  | TCP      |   22 | My IP       | Secure administrator access |
| HTTP | TCP      |   80 | 0.0.0.0/0   | Public website access       |

SSH access was restricted to my IP address, while HTTP traffic was allowed from the internet to make the website publicly accessible.

### Step 3: Connecting to EC2 Using SSH

Used Windows PowerShell to connect to the EC2 instance:

```powershell
ssh -i ".\project-002-ec2-key.pem" ec2-user@<EC2-PUBLIC-DNS>
```

Verified the Linux login:

```bash
whoami
```

Expected output:

```text
ec2-user
```

> ⚠️ **Never commit the `.pem` private key to GitHub.** Add `*.pem` to your `.gitignore`.

### Step 4: Installing Apache HTTP Server

```bash
# Update package information
sudo dnf update -y

# Install Apache
sudo dnf install httpd -y

# Start the service
sudo systemctl start httpd

# Start automatically after boot
sudo systemctl enable httpd

# Verify the service
sudo systemctl status httpd
```

### Step 5: Creating a Custom Website

Created a custom HTML page in the Apache document root:

```text
/var/www/html/index.html
```

Verified the website locally from the EC2 terminal:

```bash
curl http://localhost
```

Then opened it in a browser using the instance's public IPv4 address:

```text
http://<EC2-PUBLIC-IP>
```

The custom website loaded successfully.

### Step 6: EC2 Lifecycle Management

Practiced the following operations:

- Rebooted the EC2 instance.
- Stopped the EC2 instance.
- Started the EC2 instance again.
- Checked the instance state after each operation.
- Retrieved the updated public IPv4 address after restarting.
- Verified that the custom website was accessible after the stop/start operation.

**Result:** The website was working after the stop/start test, because Apache was enabled to start automatically at boot.

### Step 7: Monitoring and Cost Awareness

Reviewed the EC2 Monitoring tab and basic CloudWatch metrics:

- CPU utilization
- Network input
- Network output
- Instance status checks

Also reviewed the attached EBS volume and AWS Billing information.

Learned that stopping an EC2 instance does not remove all associated costs. EBS storage and certain other resources may continue to generate charges.

---

## ✅ Project Status

| Task                               | Status        |
| ---------------------------------- | ------------- |
| EC2 instance launched              | ✅ Completed   |
| Security group configured          | ✅ Completed   |
| SSH access established             | ✅ Completed   |
| Apache installed                   | ✅ Completed   |
| Custom website deployed            | ✅ Completed   |
| Website accessed through public IP | ✅ Completed   |
| EC2 reboot operation               | ✅ Completed   |
| EC2 stop/start operation           | ✅ Completed   |
| Website verified after restart     | ✅ Completed   |
| CloudWatch monitoring reviewed     | ✅ Completed   |
| EBS storage reviewed               | ✅ Completed   |
| AWS billing reviewed               | ✅ Completed   |
| EC2 instance terminated            | ✅ Completed   |
| Associated resources reviewed      | ✅ Completed   |
| Assets collected                   | ✅ Completed   |
| GitHub documentation               | ✅ Completed   |

---

## 📸 Project Assets

### Launch and Network Access

**01. EC2 instance launched**

![EC2 instance running](assets/01-ec2-instance-running.png)

**02. Security group inbound rules**

![Security group inbound rules](assets/02-security-group-inbound-rules.png)

### SSH Access

**03. Successful SSH connection**

![SSH connection success](assets/03-ssh-connection-success.png)

**04. Linux terminal verification**

![Linux system information](assets/04-linux-system-information.png)

### Apache Web Server

**05. Apache installation**

![Apache installation](assets/05-apache-installation.png)

**06. Apache service running**

![Apache service running](assets/06-apache-service-running.png)

**07. Custom HTML website created**

![Custom website created](assets/07-custom-website-created.png)

**08. HTTP inbound rule**

![Security group HTTP rule](assets/08-security-group-http-rule.png)

**09. Website live in the browser**

![First website live](assets/09-first-website-live.png)

### Lifecycle Management

**10. Instance before lifecycle tests**

![Instance running before lifecycle tests](assets/10-ec2-instance-running-before-lifecycle.png)

**11. Reboot operation**

![Instance rebooted](assets/11-ec2-instance-rebooted.png)

**12. Stop operation**

![Instance stopped](assets/12-ec2-instance-stopped.png)

**13. Start operation**

![Instance started again](assets/13-ec2-instance-started-again.png)

### Monitoring and Storage

**14. CloudWatch monitoring**

![CloudWatch monitoring](assets/14-ec2-cloudwatch-monitoring.png)

**15. EBS volume details**

![EBS volume details](assets/15-ec2-ebs-volume-details.png)

**16. EC2 instance terminated**

![EC2 instance terminated](assets/16-ec2-instance-terminated.png)

> ⚠️ Before publishing assets, blur or remove account IDs, public IP addresses you do not want exposed, and any key or credential information.

---

## 🔐 Security and Cost Considerations

**Security**

- Restricted SSH access to my IP address.
- Used SSH key-based authentication.
- Did not publish private keys or credentials.
- Allowed public HTTP access only for website testing.

**Cost**

- Reviewed AWS monitoring and billing information.
- The EC2 instance has been terminated, ending its instance compute runtime.
- Associated resources were reviewed for unnecessary ongoing costs.
- EBS volumes, snapshots, Elastic IP addresses, and other resources can incur charges independently; verify their state in the AWS console.
- AWS Billing was reviewed after cleanup.

> 💡 Public IPv4 addresses change after a stop/start unless an Elastic IP is attached.

---

## 🧠 Key Learnings

1. Launching and configuring cloud-based virtual machines.
2. How EC2 instance access and authentication work.
3. Controlling network access through security groups.
4. Connecting to Linux servers using SSH.
5. Installing and managing software on Amazon Linux.
6. Hosting a website using Apache HTTP Server.
7. Understanding EC2 instance lifecycle operations.
8. Reviewing basic CloudWatch monitoring metrics.
9. Understanding EBS storage persistence.
10. Recognizing AWS resource costs and the importance of cleanup.

---

## 🎤 Interview Preparation

**1. What is Amazon EC2?**

A service that provides resizable virtual servers (instances) in the AWS cloud.

**2. What is a security group?**

A virtual firewall that controls inbound and outbound traffic at the instance level. Security groups are stateful.

**3. Why restrict SSH to your own IP?**

It reduces exposure to brute-force attempts and unauthorized access from the internet.

**4. What is a key pair?**

A public/private key pair for SSH authentication. AWS stores the public key, and you keep the private key.

**5. What is the difference between stopping and terminating an instance?**

Stopping preserves the instance and its EBS volume so it can be restarted. Terminating permanently deletes the instance.

**6. Why did the public IP change after stop/start?**

Public IPv4 addresses are released when an instance stops, unless an Elastic IP is attached.

**7. Does a stopped instance still cost money?**

Compute charges stop, but attached EBS volumes and some other resources continue to be billed.

**8. What does `systemctl enable httpd` do?**

It makes Apache start automatically at boot.

---

## 🧹 Cleanup Checklist

Cleanup is complete for this project:

- [x] Terminated the EC2 instance.
- [x] Reviewed associated resources for unnecessary ongoing costs.
- [x] Reviewed AWS Billing.
- [x] Preserved the website source code in this repository.
- [x] Preserved implementation screenshots in `assets/`.

The termination state is documented in [screenshot 16](assets/16-ec2-instance-terminated.png). Review the AWS console and Billing dashboard for any remaining resources or charges, since resources such as EBS snapshots can exist independently of an instance.

---

## 🔮 Future Improvements

- Configure HTTPS using SSL/TLS.
- Register and connect a custom domain.
- Configure a more restrictive network architecture.
- Explore IAM roles for EC2.
- Automate infrastructure deployment.
- Introduce additional CloudWatch monitoring and alerting.

---

## 🏁 Conclusion

Successfully completed a hands-on AWS EC2 project covering instance deployment, secure SSH access, Apache installation, custom website hosting, lifecycle operations, monitoring, and cost review. The instance was terminated after implementation, and associated resources and AWS Billing were reviewed. The website source code and implementation screenshots remain preserved in this repository.

**Project Status: Completed.**

---

## 📚 Official AWS References

- [Amazon EC2 Documentation](https://docs.aws.amazon.com/ec2/)
- [Security Groups for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-security-groups.html)
- [Connect to Your Linux Instance](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-to-linux-instance.html)
- [EC2 Instance Lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
- [Amazon EBS](https://docs.aws.amazon.com/ebs/)
- [AWS Pricing](https://aws.amazon.com/pricing/)

---

## 👨‍💻 Author

**Aditya Srichandan**

☁️ Cloud Journey — AWS Cloud Engineering & Cloud Security

---

<div align="center">

⭐ **Learn by Building. Secure by Design. Improve with Every Project.**

<sub>Project 002 | AWS EC2: Instance Launch, Access & Management | Cloud Journey</sub>

</div>