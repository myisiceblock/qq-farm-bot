# QQ Farm Bot Permanent Deployment Guide

This guide provides instructions on how to deploy the `qq-farm-bot` project to a permanent hosting solution. The recommended platform for this project is **Railway**, due to its excellent support for Node.js applications and persistent volumes for SQLite databases. Other options like Render or a Virtual Private Server (VPS) are also discussed for advanced users.

## 1. Recommended Deployment: Railway

Railway is a modern cloud platform that simplifies the deployment of applications. It offers persistent volumes, which are crucial for SQLite databases to retain data across deployments and restarts.

### Prerequisites

*   A Gitee account (where your `qq-farm-bot` repository is hosted).
*   A Railway account (with a verified payment method for persistent volumes, as the free tier might have limitations).

### Step-by-Step Deployment on Railway

1.  **Fork the Repository (if not already done):**
    If you haven't already, fork the `qq-farm-bot` repository to your own Gitee account. This allows you to make changes and deploy your version.

2.  **Create a New Project on Railway:**
    *   Go to your [Railway Dashboard](https://railway.app/dashboard).
    *   Click "New Project" and then "Deploy from Git Repo".
    *   Connect your Gitee account and select your forked `qq-farm-bot` repository.

3.  **Configure Service Settings:**
    *   Railway will automatically detect your `Dockerfile` and `package.json`.
    *   **Environment Variables:** Add the `BOT_ENCRYPT_KEY` environment variable. You can generate a strong key using `openssl rand -hex 16` in your terminal. This key is vital for encrypting sensitive session data.
        *   `BOT_ENCRYPT_KEY`: `your_32_character_hex_key` (e.g., `8765cae12aa8d1ea2aa64a74980bcbec`)
    *   **Volumes:** Railway will automatically detect the `railway.toml` file I've added to your project, which configures a persistent volume for the `/app/data` directory where the SQLite database (`farm-bot.db`) is stored. This ensures your bot's data (user accounts, logs, etc.) is saved permanently.

4.  **Deployment:**
    *   Once configured, Railway will start building and deploying your service.
    *   Monitor the deployment logs in the Railway dashboard. The first deployment might take a few minutes as it builds the Docker image and installs dependencies.

5.  **Access Your Bot:**
    *   After successful deployment, Railway will provide you with a public URL for your service.
    *   Navigate to this URL in your browser.
    *   Log in with the default credentials:
        *   **Username:** `admin`
        *   **Password:** `admin123`
    *   **Immediately change your password after logging in!**

## 2. Alternative Deployment Options

### Render

Render is another platform similar to Railway, offering managed services for web applications and databases. It also supports persistent disks for SQLite. The deployment process would be similar to Railway, involving connecting your Git repository, configuring environment variables, and setting up a persistent disk for the `/data` directory.

### Virtual Private Server (VPS)

For users who prefer more control or have specific requirements, deploying on a VPS (e.g., DigitalOcean, AWS EC2, Vultr) is a viable option. This involves:

1.  **Provisioning a VPS:** Choose a Linux-based VPS and set it up.
2.  **Installing Dependencies:** Install Node.js, npm, and Git on your VPS.
3.  **Cloning the Repository:** Clone your `qq-farm-bot` repository to the VPS.
4.  **Building and Running:** Follow the manual build and run steps:
    ```bash
    cd qq-farm-bot
    npm run setup
    npm run build:web
    export BOT_ENCRYPT_KEY=your_32_character_hex_key
    npm start
    ```
5.  **Process Management:** Use a process manager like PM2 to keep your Node.js application running continuously and restart it on crashes or reboots.
6.  **Reverse Proxy (Optional but Recommended):** Set up Nginx or Apache as a reverse proxy to handle incoming traffic and serve your application, especially if you plan to use a custom domain and SSL.

## 3. Important Considerations

*   **Security:** Always use strong, unique `BOT_ENCRYPT_KEY` values and change default passwords immediately.
*   **Data Persistence:** Ensure that the directory containing `farm-bot.db` (which is `/app/data` in this project) is configured as a persistent volume or disk on your chosen hosting platform.
*   **Monitoring:** Regularly monitor your deployed application for any errors or unexpected behavior.
*   **Updates:** Keep your `qq-farm-bot` repository updated with the latest changes from the upstream project to benefit from new features and bug fixes.

This guide should help you get your QQ Farm Bot running permanently. If you have any questions during the process, refer to the documentation of your chosen hosting provider or seek assistance from their support channels.

## 4. Deploying to Your Own Server (VPS) with a Custom Domain

Deploying to your own Virtual Private Server (VPS) gives you the most control and flexibility, especially when using a custom domain. This method is recommended if you are comfortable with server administration.

### Prerequisites

*   A VPS (e.g., from DigitalOcean, AWS EC2, Vultr, Linode, etc.) with a fresh installation of Ubuntu 22.04 (or a similar Linux distribution).
*   A registered domain name (e.g., `yourdomain.com`).
*   SSH access to your VPS.
*   Basic knowledge of Linux command line.

### Step-by-Step Guide

1.  **Connect to Your VPS via SSH**

    Open your terminal and connect to your server:

    ```bash
    ssh your_username@your_vps_ip_address
    ```

    Replace `your_username` and `your_vps_ip_address` with your actual server credentials.

2.  **Update and Install Dependencies**

    First, update your server's package list and install necessary tools:

    ```bash
    sudo apt update
    sudo apt upgrade -y
    sudo apt install -y git curl nodejs npm nginx
    ```

    Verify Node.js and npm installation:

    ```bash
    node -v
    npm -v
    ```

    Ensure Node.js version is 16 or higher.

3.  **Clone Your Repository**

    Navigate to a suitable directory (e.g., `/var/www/`) and clone your `qq-farm-bot` repository:

    ```bash
    sudo mkdir -p /var/www/qq-farm-bot
    sudo chown -R $USER:$USER /var/www/qq-farm-bot
    cd /var/www/qq-farm-bot
    git clone https://github.com/myisiceblock/qq-farm-bot.git .
    ```

4.  **Install Project Dependencies and Build Frontend**

    ```bash
    npm run setup
    npm run build:web
    ```

5.  **Configure Environment Variables**

    Create a `.env` file in the project root (`/var/www/qq-farm-bot/.env`) and add your `BOT_ENCRYPT_KEY`:

    ```bash
    echo 
BOT_ENCRYPT_KEY=your_32_character_hex_key
PORT=3000
    ``` > .env
    ```

    Replace `your_32_character_hex_key` with a strong, randomly generated key (e.g., using `openssl rand -hex 16`).

6.  **Install PM2 for Process Management**

    PM2 is a production process manager for Node.js applications with a built-in load balancer. It allows your application to run continuously and automatically restart if it crashes.

    ```bash
    sudo npm install -g pm2
    pm2 start server/index.js --name qq-farm-bot
    pm2 save
    pm2 startup
    ```

    Follow the instructions provided by `pm2 startup` to enable PM2 to start your application automatically on server reboot.

7.  **Configure Nginx as a Reverse Proxy**

    Nginx will act as a reverse proxy, forwarding requests from your domain to your Node.js application running on `localhost:3000`.

    Create a new Nginx configuration file for your domain:

    ```bash
    sudo nano /etc/nginx/sites-available/yourdomain.com
    ```

    Add the following content, replacing `yourdomain.com` with your actual domain:

    ```nginx
    server {
        listen 80;
        server_name yourdomain.com www.yourdomain.com;

        location / {
            proxy_pass http://localhost:3000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_cache_bypass $http_upgrade;
        }
    }
    ```

    Enable the Nginx configuration and restart Nginx:

    ```bash
    sudo ln -s /etc/nginx/sites-available/yourdomain.com /etc/nginx/sites-enabled/
    sudo nginx -t
    sudo systemctl restart nginx
    ```

8.  **Configure DNS Records**

    Go to your domain registrar (where you bought your domain) and create `A` records that point your domain (`yourdomain.com` and `www.yourdomain.com`) to your VPS's public IP address.

9.  **Install SSL Certificate with Certbot (Recommended)**

    To secure your website with HTTPS, use Certbot to obtain a free SSL certificate from Let's Encrypt.

    ```bash
    sudo snap install core
    sudo snap refresh core
    sudo snap install --classic certbot
    sudo ln -s /snap/bin/certbot /usr/bin/certbot
    sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
    ```

    Follow the prompts from Certbot. It will automatically configure Nginx to use the SSL certificate.

10. **Access Your Bot**

    After completing these steps, you should be able to access your QQ Farm Bot at `https://yourdomain.com`.

    Log in with the default credentials:
    *   **Username:** `admin`
    *   **Password:** `admin123`

    **Immediately change your password after logging in!**

This guide provides a robust setup for self-hosting. Remember to keep your server and application updated for security and performance.
