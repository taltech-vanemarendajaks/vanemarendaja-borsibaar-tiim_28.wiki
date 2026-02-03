**Step 1: Server Setup**
- SSH into your server
- Install Docker
- Install NGINX

**Step 2: Manual Deployment**
- Build backend and frontend locally
- Create Docker images
- Copy to server and run
- Verify it works

**Step 3: Domain**
- Register (free) domain (noip.com)
- Add A record pointing to server IP
- Access your app via domain name

**Step 4: CI/CD**
- Add GitHub secrets (SSH key, server IP, etc.)
- Get existing workflow working
- Bonus: modify to use Docker registry instead of tar.gz

**Step 5: HTTPS (if available)**
- Install Certbot
- Get certificate for your domain

Submit citeria: GitHub actionis peab olema näha, et asi töötab + domeeni url