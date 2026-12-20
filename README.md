<div align="center">

# SmileCraft Dental Studio

**A responsive, static demo website for a dental clinic.**

Introduce clinic services, share verified information, and give prospective
patients a starting point for a general enquiry.

![HTML5](https://img.shields.io/badge/HTML5-static-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-responsive-1572B6?logo=css3&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Nginx-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue.svg)

</div>

---

## Contents

- [What's included](#whats-included)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Docker](#docker)
- [Ubuntu Server deployment](#ubuntu-server-deployment)
- [Windows Server deployment](#windows-server-deployment)
- [Project layout](#project-layout)
- [Before publishing](#before-publishing)
- [License](#license)

---

## What's included

- Responsive landing page with navigation and clinic information sections.
- Illustrative dental services and a simple visit journey.
- Contact section with a labelled demo appointment enquiry form.
- Docker image that serves the static site using Nginx.
- Redirect rules for legacy demo URLs on hosts that support `_redirects`.
- Deployment instructions for Docker, Ubuntu Server, and Windows Server.

The clinic images are loaded from Unsplash and require an internet connection.
They are illustrative only and do not represent a real clinic.

## Tech stack

- HTML5
- CSS3
- Nginx (Docker deployment)

There is no build step, package manager, application server, or database.

## Quick start

From the project directory, start Python's built-in static web server:

```sh
python3 -m http.server 8000
```

On Windows, run `py -m http.server 8000`. Open <http://localhost:8000>.

## Docker

Install Docker Engine or Docker Desktop, then build and start the container from
the project directory:

```sh
docker build -t smilecraft-dental .
docker run -d --name smilecraft-dental --restart unless-stopped -p 8080:80 smilecraft-dental
```

Open <http://localhost:8080>. On a remote server, use
`http://SERVER_ADDRESS:8080` and allow inbound TCP port 8080 in the server and
cloud firewalls. For public production use, serve the site through a reverse
proxy with HTTPS instead of exposing an unencrypted port.

To publish changes after editing the files:

```sh
docker build -t smilecraft-dental .
docker stop smilecraft-dental
docker rm smilecraft-dental
docker run -d --name smilecraft-dental --restart unless-stopped -p 8080:80 smilecraft-dental
```

## Ubuntu Server deployment

These steps serve the static files directly with Nginx.

### 1. Install Nginx

Connect to the server over SSH, then install Nginx:

```sh
sudo apt update
sudo apt install -y nginx
```

### 2. Copy the site files

Run these commands from the project directory:

```sh
sudo mkdir -p /var/www/smilecraft-dental
sudo cp index.html styles.css /var/www/smilecraft-dental/
sudo chown -R www-data:www-data /var/www/smilecraft-dental
```

### 3. Configure the Nginx site

Replace `example.com` with the domain name, or use `_` to serve the default
site for the server IP:

```sh
sudo tee /etc/nginx/sites-available/smilecraft-dental >/dev/null <<'EOF'
server {
    listen 80;
    listen [::]:80;
    server_name example.com;
    root /var/www/smilecraft-dental;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

### 4. Enable and test the site

```sh
sudo ln -sfn /etc/nginx/sites-available/smilecraft-dental /etc/nginx/sites-enabled/smilecraft-dental
sudo nginx -t
sudo systemctl reload nginx
```

If another site already uses the same IP and hostname-less binding, disable the
default site or configure distinct hostnames before reloading Nginx. If UFW is
enabled, allow web traffic:

```sh
sudo ufw allow 'Nginx Full'
```

### 5. Configure HTTPS

Point the domain's DNS records to the server, then install Certbot and request
a certificate:

```sh
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d example.com
```

To update the site later, copy the changed `index.html` and `styles.css` to
`/var/www/smilecraft-dental`. Nginx does not normally need to be reloaded for
static-file changes.

## Windows Server deployment

These steps use Internet Information Services (IIS) to serve the static files.

### 1. Install IIS

In **Server Manager**, choose **Add roles and features** and install the
**Web Server (IIS)** role with **Static Content** enabled. Alternatively, run
this from an elevated PowerShell prompt:

```powershell
Install-WindowsFeature Web-Server, Web-Static-Content -IncludeManagementTools
```

### 2. Copy the site files

Create `C:\inetpub\smilecraft-dental` and copy `index.html` and `styles.css`
into that folder. Keep the two files together.

### 3. Add an IIS website

Open **Internet Information Services (IIS) Manager**, right-click **Sites**,
and choose **Add Website**. Configure:

- **Site name:** `SmileCraft Dental Studio`
- **Physical path:** `C:\inetpub\smilecraft-dental`
- **Binding type:** `http`
- **IP address:** the server address or **All Unassigned**
- **Port:** `80` (choose another port if it is already in use)
- **Host name:** your domain, if configured

If IIS does not select `index.html` automatically, open the site's **Default
Document** feature and add `index.html`.

### 4. Allow web traffic and verify

Ensure Windows Firewall and any cloud firewall allow inbound TCP traffic on the
chosen port. Browse to `http://SERVER_ADDRESS/` or the configured domain.

### 5. Configure HTTPS

For public use, point the domain's DNS to the server and bind a valid TLS
certificate in IIS (**Bindings** → **Add** → `https`). Replace the files in the
site's physical path when publishing updates.

## Project layout

```text
.
├── Dockerfile
├── README.md
├── _redirects
├── index.html
└── styles.css
```

## Before publishing

- Replace fictional clinic details, placeholder contact information, clinician
  descriptions, and treatment details with accurate, clinic-approved content.
- Use only images the clinic has permission to publish.
- The appointment form is a demo only: it displays a notice and does not send
  or store enquiries. Do not enter real patient or health information.
- Connect an appropriate secure backend and provide a suitable privacy notice
  before collecting any patient information.
- Have clinical claims reviewed by qualified clinicians and configure HTTPS
  before making the site publicly available.

## License

MIT License

Copyright (c) 2026 biswajitghosh01

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
