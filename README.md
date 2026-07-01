# Application Load Balancer (ALB) Configuration on AWS using Round Robin Algorithm

##  Project Overview
This project demonstrates the configuration of an **Application Load Balancer (ALB)** on  using multiple Amazon EC2 instances.

The main objective of this project is to distribute incoming traffic across multiple servers using the **Round Robin algorithm**, ensuring high availability and efficient load balancing.

In this project:
- 6 EC2 instances were created using **User Data Script**
- 3 Target Groups were created (**Home**, **Laptop**, **Mobile**)
- Listener rules were configured for path-based routing
- ALB DNS was tested to verify traffic switches between backend servers after refresh

This project was completed as part of my **Cloud Internship**.

---

#  Technologies Used

| Technology | Purpose |
|------------|---------|
| AWS EC2 | Virtual Servers |
| Application Load Balancer | Traffic Distribution |
| Amazon Linux | Operating System |
| Apache | Web Server |
| User Data Script | Automatic Server Setup |
| Target Groups | Backend Grouping |

---

#  Project Architecture

```text
                    User Request
                         ↓
              Application Load Balancer
                   (Round Robin)
                         ↓
        -------------------------------------
        |                |                 |
        ↓                ↓                 ↓
   Home Target      Laptop Target      Mobile Target
      Group            Group             Group
    (2 EC2)           (2 EC2)           (2 EC2)
```

---

#  Implementation Steps

---

## Step 1: Launch 6 EC2 Instances

Created 6 EC2 instances:

- Home Server 1
- Home Server 2
- Laptop Server 1
- Laptop Server 2
- Mobile Server 1
- Mobile Server 2

All instances were launched using **User Data Script**.

![Project Screenshot](images/launchinstanceec2.png)

---

## Step 2: Configure User Data Script

Used User Data Script to:
- install Apache
- start service
- enable service
- create webpage automatically

Example:

```bash
### Home

#!/bin/bash

sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd
echo "<h1>This is Home page $(hostname -f)</h1>" > /var/www/html/index.html 

### Mobile

#!/bin/bash

sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd

sudo mkdir /var/www/html/mobile
echo "<h1>This is mobile page $(hostname -f)</h1>" > /var/www/html/mobile/index.html 

### Laptop

#!/bin/bash

sudo yum update -y
sudo yum install -y httpd
sudo systemctl start httpd
sudo systemctl enable httpd

sudo mkdir /var/www/html/laptop
echo "<h1>This is laptop page $(hostname -f)</h1>" > /var/www/html/laptop/index.html
```

Different messages used for:
- Home Server 1 / 2
- Laptop Server 1 / 2
- Mobile Server 1 / 2

![Project Screenshot](images/userscripthome.png)
![Project Screenshot](images/userscriptlaptop.png)
![Project Screenshot](images/userscriptmobile.png)
---

## Step 3: Create Target Groups

Created 3 Target Groups:

### Home Target Group
- Home Server 1
- Home Server 2

### Laptop Target Group
- Laptop Server 1
- Laptop Server 2

### Mobile Target Group
- Mobile Server 1
- Mobile Server 2

Health Check Path:
```text
/
```

![Project Screenshot](images/createtargetgroup.png)

---

## Step 4: Create Application Load Balancer

Created **Application Load Balancer**:
- Internet Facing
- IPv4
- HTTP Listener (Port 80)

Algorithm used:
**Round Robin**

Round Robin means:
- First request → Server 1
- Second request → Server 2
- Third request → Server 1
- Continues rotating

![Project Screenshot](images/createapplicationlb.png)

---

## Step 5: Create Listener Rule

Configured listener rules:

| Path | Target Group |
|------|--------------|
| /home | Home TG |
| /mobile | Mobile TG |
| /laptop | Laptop TG |

![Project Screenshot](images/createrule.png)

---

## Step 6: Add Mobile and Laptop Rules

Added:
- `/mobile`
- `/laptop`

to corresponding target groups.

![Project Screenshot](images/addrule.png)

---

## Step 7: Test ALB DNS

Copy ALB DNS:

```text
application-lb-1216739430.us-east-1.elb.amazonaws.com
```

Test URLs:

```text
application-lb-1216739430.us-east-1.elb.amazonaws.com
application-lb-1216739430.us-east-1.elb.amazonaws.com/mobile
happlication-lb-1216739430.us-east-1.elb.amazonaws.com/laptop
```

---

## Step 8: Verify Home Load Balancing

Open:
```text
application-lb-1216739430.us-east-1.elb.amazonaws.com
```

First hit:
- shows **Home Server 1**

![Project Screenshot](images/hitdnshome1.png)

Refresh:
- switches to **Home Server 2**

![Project Screenshot](images/refrashhome2.png)

---

## Step 9: Verify Mobile Load Balancing

Open:
```text
application-lb-1216739430.us-east-1.elb.amazonaws.com/mobile
```

First hit:
- shows **Mobile Server 1**

![Project Screenshot](images/hitmobile1.png)

Refresh:
- switches to **Mobile Server 2**

![Project Screenshot](images/refrashmobile2.png)

---

## Step 10: Verify Laptop Load Balancing

Open:
```text
application-lb-1216739430.us-east-1.elb.amazonaws.com/laptop
```

First hit:
- shows **Laptop Server 1**

![Project Screenshot](images/hitlaptop1.png)

Refresh:
- switches to **Laptop Server 2**

![Project Screenshot](images/refrashlaptop2.png)

---

# ✅ Result

Successfully verified that:

- ALB distributes traffic using **Round Robin**
- Requests switch between two servers
- Load is balanced automatically
- High availability is achieved

Example:
```text
Refresh 1 → Server 1
Refresh 2 → Server 2
Refresh 3 → Server 1
```

---

#  Learning Outcomes

Through this project I learned:

- EC2 deployment using User Data
- Application Load Balancer setup
- Target Group configuration
- Listener rule creation
- Path-based routing
- Round Robin load balancing
- High availability concepts

---

#  Author

**Onkar**  
 


---

#  GitHub Upload

Upload:
- README.md
- screenshots
- user data script