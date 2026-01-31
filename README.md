# my-footwear-web
Perfect 👍
---

# 🌐 Yogesh Footwear Company – Website Hosting on AWS EC2 (Apache)

This project hosts the **Yogesh Footwear Company** website on an **AWS EC2 instance** using the **Apache Web Server**.

---

## 🧰 Prerequisites

* AWS Account
* Basic knowledge of Linux commands
* SSH client (Git Bash / PowerShell)
* `.pem` key file for EC2 access

---

## 🚀 Steps to Host Website on AWS EC2 Using Apache

### 1️⃣ Launch an EC2 Instance

* Login to AWS Console
* Go to **EC2 → Launch Instance**
* Choose **Amazon Linux 2 AMI**
* Instance type: `t2.micro` (Free Tier)
* Create or select a key pair (`.pem`)
* Allow **HTTP (port 80)** and **SSH (port 22)** in Security Group
* Launch the instance

---

### 2️⃣ Connect to EC2 Instance

```bash
ssh -i your-key.pem ec2-user@<EC2-Public-IP>
```

---

### 3️⃣ Update the System

```bash
sudo yum update -y
```

---

### 4️⃣ Install Apache Web Server

```bash
sudo yum install httpd -y
```

---

### 5️⃣ Start and Enable Apache

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
```

---

### 6️⃣ Deploy Website Files

* Navigate to Apache root directory:

```bash
cd /var/www/html
```

* Upload or create `index.html`:

```bash
sudo nano index.html
```

* Paste your website HTML code and save

---

### 7️⃣ Set Permissions

```bash
sudo chown apache:apache /var/www/html/index.html
```

---

### 8️⃣ Access the Website

Open browser and visit:

```
http://<EC2-Public-IP>
```

Your website should now be live 🎉

---

## 🔐 Security Group Configuration

Ensure the EC2 Security Group allows:

* **Port 22** – SSH
* **Port 80** – HTTP

---

## 🛠 Technologies Used

* AWS EC2
* Apache HTTP Server
* HTML & CSS
* Amazon Linux 2

---

## 📌 Author

**Yogesh Footwear Company**

---

## 🧠 Interview Tip

> Apache is a web server used to host static websites, while EC2 provides scalable virtual servers in AWS.

---

Apache Server Configuration
<img width="557" height="295" alt="image" src="https://github.com/user-attachments/assets/c744f865-42be-4719-ba33-d3fd00553b33" />

My Live Website
<img width="1903" height="623" alt="image" src="https://github.com/user-attachments/assets/52d57cf8-510b-4b03-8f9c-5ac1c28922a3" />

