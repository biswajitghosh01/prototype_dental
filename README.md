# SmileCraft Dental Studio

A small, responsive, static dental-clinic demo built with plain HTML and CSS.
It does not require a build step, package manager, or application server. The
clinic images are loaded from Unsplash and require an internet connection.

## Run locally

From the project directory:

```sh
python3 -m http.server 8000
```

On Windows, use `py -m http.server 8000`. Open <http://localhost:8000>.

## Deploy with Docker

Install Docker Engine or Docker Desktop, then run these commands:

```sh
docker build -t smilecraft-dental .
docker run -d --name smilecraft-dental --restart unless-stopped -p 8080:80 smilecraft-dental
```

Open <http://localhost:8080>, or `http://SERVER_ADDRESS:8080` on a remote
server. Allow inbound TCP port 8080 in the server firewall or cloud network
rules if it is exposed directly. For public production use, put the site behind
a reverse proxy with HTTPS.

To publish changes, rebuild and replace the container:

```sh
docker build -t smilecraft-dental .
docker stop smilecraft-dental
docker rm smilecraft-dental
docker run -d --name smilecraft-dental --restart unless-stopped -p 8080:80 smilecraft-dental
```

## Deploy to Ubuntu Server with Nginx

1. Connect over SSH and install Nginx:

   ```sh
   sudo apt update
   sudo apt install -y nginx
   ```

2. Copy the site files:

   ```sh
   sudo mkdir -p /var/www/smilecraft-dental
   sudo cp index.html styles.css /var/www/smilecraft-dental/
   sudo chown -R www-data:www-data /var/www/smilecraft-dental
   ```

3. Create an Nginx site configuration. Replace `example.com` with the domain,
   or use `_` to serve the default server IP:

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

4. Enable and validate the site:

   ```sh
   sudo ln -sfn /etc/nginx/sites-available/smilecraft-dental /etc/nginx/sites-enabled/smilecraft-dental
   sudo nginx -t
   sudo systemctl reload nginx
   ```

   If another site already claims the same host and IP, disable the conflicting
   default site or configure a distinct hostname. If UFW is enabled:

   ```sh
   sudo ufw allow 'Nginx Full'
   ```

5. Point the domain DNS to the server and use Certbot to configure HTTPS before
   public production use:

   ```sh
   sudo apt install -y certbot python3-certbot-nginx
   sudo certbot --nginx -d example.com
   ```

Later changes can be published by copying `index.html` and `styles.css` again;
Nginx does not normally need to reload for static-file changes.

## Deploy to Windows Server with IIS

1. In **Server Manager**, add the **Web Server (IIS)** role and enable
   **Static Content**. Alternatively, run this in an elevated PowerShell:

   ```powershell
   Install-WindowsFeature Web-Server, Web-Static-Content -IncludeManagementTools
   ```

2. Create `C:\inetpub\smilecraft-dental` and copy `index.html` and `styles.css`
   into that folder.

3. In **Internet Information Services (IIS) Manager**, choose **Sites** →
   **Add Website** and configure:

   - **Site name:** `SmileCraft Dental Studio`
   - **Physical path:** `C:\inetpub\smilecraft-dental`
   - **Binding type:** `http`
   - **IP address:** the server address or **All Unassigned**
   - **Port:** `80`, or another available port
   - **Host name:** the configured domain, if applicable

4. Allow inbound TCP traffic on the chosen port through Windows Firewall and
   cloud firewalls. Open `http://SERVER_ADDRESS/` or the configured domain.
   If IIS does not select `index.html` automatically, add it under **Default
   Document**.

5. Point DNS to the server and add a valid TLS certificate in IIS (**Bindings**
   → **Add** → `https`) before public production use.

## Before publishing

- Replace all fictional clinic details, clinician claims, contact details,
  treatment descriptions, and sample links with information approved by the
  clinic.
- Use only images that the clinic has permission to publish.
- The appointment form is a demo only: it displays an alert and does not send
  or store enquiries.
- Use an appropriate secure backend and privacy notice before collecting real
  patient or health information.
- Configure HTTPS and complete clinical, legal, and accessibility review.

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
