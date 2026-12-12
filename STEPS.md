# Static Website on AWS EC2 with Nginx, DuckDNS & Let's Encrypt

A hands-on Cloud & DevOps lab: deploying and securing a static website on an AWS EC2 Ubuntu server, built from scratch in the terminal. The site is served by **Nginx**, reachable through a free **DuckDNS** subdomain, and secured with a **Let's Encrypt** TLS certificate issued by **Certbot**, with automatic HTTP → HTTPS redirection and auto-renewal.

![AWS](https://img.shields.io/badge/AWS-EC2-FF9900?logo=amazonaws&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web%20Server-009639?logo=nginx&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's%20Encrypt-SSL-003A70?logo=letsencrypt&logoColor=white)
![DuckDNS](https://img.shields.io/badge/DuckDNS-Dynamic%20DNS-yellow)

---

## Table of Contents

- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Step 1 – Launch the EC2 Instance](#step-1--launch-the-ec2-instance)
- [Step 2 – Install and Configure Nginx](#step-2--install-and-configure-nginx)
- [Step 3 – Configure DuckDNS](#step-3--configure-duckdns)
- [Step 4 – Issue an SSL Certificate with Certbot](#step-4--issue-an-ssl-certificate-with-certbot)
- [Step 5 – Verify Auto-Renewal](#step-5--verify-auto-renewal)
- [Screenshots](#screenshots)
- [Troubleshooting](#troubleshooting)
- [Key Learnings](#key-learnings)
- [Acknowledgments](#acknowledgments)

---

## Architecture

```
  Browser
     │  https://<your-subdomain>.duckdns.org
     ▼
  DuckDNS  ──(A record)──►  EC2 Public IPv4
                                 │
                     Security Group (22 / 80 / 443)
                                 │
                                 ▼
                      Ubuntu EC2 Instance
                      ┌──────────────────────┐
                      │ Nginx                │
                      │  ├─ :80  → 301 HTTPS │
                      │  └─ :443 → TLS       │
                      │ /var/www/html        │
                      │ Let's Encrypt cert   │
                      └──────────────────────┘
```

---

## Tech Stack

| Component        | Purpose                                         |
|------------------|-------------------------------------------------|
| AWS EC2 (Ubuntu) | Virtual server hosting the website              |
| Security Groups  | Instance-level firewall rules                   |
| Nginx            | Web server serving static content               |
| DuckDNS          | Free dynamic DNS subdomain pointing to the EC2  |
| Certbot          | Automates certificate issuance and installation |
| Let's Encrypt    | Free, trusted TLS/SSL certificate authority     |

---

## Prerequisites

- An AWS account
- A DuckDNS account (sign in at [duckdns.org](https://www.duckdns.org))
- An SSH client and the EC2 key pair (`.pem` file)
- Basic familiarity with the Linux terminal

---

## Step 1 – Launch the EC2 Instance

1. In the AWS Console, go to **EC2 → Launch instance**.
2. Choose an **Ubuntu Server** AMI and a free-tier eligible instance type (e.g. `t2.micro` / `t3.micro`).
3. Create or select a key pair for SSH access.
4. Configure the **Security Group** inbound rules:

| Type  | Protocol | Port | Source           | Reason                    |
|-------|----------|------|------------------|---------------------------|
| SSH   | TCP      | 22   | My IP only       | Restricted admin access   |
| HTTP  | TCP      | 80   | 0.0.0.0/0, ::/0  | Web traffic & ACME check  |
| HTTPS | TCP      | 443  | 0.0.0.0/0, ::/0  | Secure web traffic        |

5. Launch the instance and note its **Public IPv4 address**.

Connect over SSH:

```bash
chmod 400 your-key.pem
ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
```

---

## Step 2 – Install and Configure Nginx

Update packages and install Nginx:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install nginx -y
sudo systemctl enable --now nginx
sudo systemctl status nginx
```

Add the website content to the document root:

```bash
sudo nano /var/www/html/index.html
```

Set proper ownership and permissions so Nginx (`www-data`) can serve the files:

```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

Edit the default server block and set the `server_name` to your DuckDNS domain:

```bash
sudo nano /etc/nginx/sites-available/default
```

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.html index.htm;

    server_name <your-subdomain>.duckdns.org;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Test the configuration and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

At this point the site is reachable over **HTTP** at `http://<EC2_PUBLIC_IP>`.

---

## Step 3 – Configure DuckDNS

1. Log in to [DuckDNS](https://www.duckdns.org).
2. Create a subdomain, e.g. `<your-subdomain>.duckdns.org`.
3. Enter the EC2 instance's **Public IPv4 address** in the *current ip* field and click **update ip**.
4. Verify that the domain resolves to the instance:

```bash
nslookup <your-subdomain>.duckdns.org
# or
dig +short <your-subdomain>.duckdns.org
```

The site should now load at `http://<your-subdomain>.duckdns.org`.

> **Note:** A standard EC2 public IP changes when the instance is stopped and started. Either update the IP in DuckDNS afterwards or attach an **Elastic IP** to keep it fixed.

---

## Step 4 – Issue an SSL Certificate with Certbot

Install Certbot with the Nginx plugin:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Request the certificate and let Certbot configure Nginx:

```bash
sudo certbot --nginx -d <your-subdomain>.duckdns.org
```

During the prompts:
- Provide an email address for renewal and security notices
- Agree to the Terms of Service
- Choose to **redirect** HTTP traffic to HTTPS

Certbot updates the Nginx server block with the certificate paths and adds a `301` redirect from port 80 to port 443. Confirm and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

The site is now served securely at `https://<your-subdomain>.duckdns.org` 🔒

---

## Step 5 – Verify Auto-Renewal

Let's Encrypt certificates are valid for **90 days**. Certbot installs a systemd timer that renews them automatically.

```bash
# Check the renewal timer
systemctl list-timers | grep certbot

# Simulate a renewal
sudo certbot renew --dry-run

# View installed certificates and expiry dates
sudo certbot certificates
```

A successful dry run confirms auto-renewal is working.

---

## Screenshots

> Place the images in a `screenshots/` folder in the repository (rename the paths below if your file names differ).

### 1. EC2 Dashboard – Running Ubuntu Instance
<img width="1280" height="704" alt="image" src="https://github.com/user-attachments/assets/fe79ae7d-7876-4333-a644-430fc5cce256" />


### 2. Editing the Nginx Configuration
![Nginx Configuration](<img width="1280" height="704" alt="image" src="https://github.com/user-attachments/assets/6257ed54-001a-48b5-8e86-6be90d4d949e" />)


### 3. Website over HTTP (Before SSL)
![Website over HTTP](<img width="1280" height="704" alt="image" src="https://github.com/user-attachments/assets/32f38829-3b06-4745-9179-ca8e02b3e06f" />)


### 4. Website over HTTPS (After Let's Encrypt)
![Website over HTTPS](<img width="1280" height="704" alt="image" src="https://github.com/user-attachments/assets/d7f7774c-a05c-44a0-b732-d85c99436ed9" />)


---

## Troubleshooting

| Problem | Likely Cause / Fix |
|---|---|
| Site doesn't load at all | Check Security Group allows ports 80/443; run `sudo systemctl status nginx` |
| `nginx -t` fails | Syntax error in the server block, usually a missing `;` or `}` |
| 403 Forbidden | Wrong file ownership/permissions in `/var/www/html`, or missing `index.html` |
| Domain doesn't resolve | DuckDNS IP not updated; wait a minute and re-run `nslookup` |
| Certbot challenge fails | Port 80 blocked, or domain not yet pointing to the instance |
| Site broke after restarting the instance | Public IP changed; update DuckDNS or use an Elastic IP |

Useful logs:

```bash
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/letsencrypt/letsencrypt.log
```

---

## Key Learnings

- Provisioning cloud infrastructure on AWS EC2 and securing it with Security Groups
- Restricting administrative access (SSH) while exposing only the required web ports
- Configuring Nginx server blocks, document roots, and file ownership for `www-data`
- How DNS resolution maps a domain name to a server's public IP
- How the ACME HTTP-01 challenge lets Let's Encrypt verify domain ownership
- Enforcing HTTPS with redirects and keeping certificates valid through automated renewal

---

## Acknowledgments

Special thanks to **Pakistan Japan Centre**, **Plus W株式会社**, and **Hafiz Muhammad Umair Munir** for their support and guidance throughout this lab.

---

**Tags:** `AWS` `EC2` `Nginx` `DuckDNS` `Let's Encrypt` `SSL` `Linux` `DevOps` `Cloud Engineering` `Web Security`
