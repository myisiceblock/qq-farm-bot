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
