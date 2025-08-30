
# Pixel Streaming Setup on Windows using Cloudflare and Docker

This guide helps you set up **Pixel Streaming** on your Windows system, use **Cloudflare** for domain and SSL management, and manage services with **Docker**.

## Step 1: Retrieve Network IP

1. Open the Command Prompt (CMD) on Windows and enter the following command to retrieve your network IP:
   ```bash
   ipconfig
   ```
2. Note the **IPv4 Address**. This will be used later for Cloudflare settings.

## Step 2: Configure Cloudflare

1. Log in to [Cloudflare](https://www.cloudflare.com/) with your account.
2. Select the domain you want to use.
3. Go to **DNS Records** and create a new **Subdomain**.
   - **Name**: Choose a name for your subdomain (e.g., `stream.yourdomain.com`).
   - **Content**: Enter the IP address you obtained in Step 1.
   - Set the **Proxy status** to **Off**.

4. To verify the settings, open the Command Prompt and run:
   ```bash
   nslookup <subdomain>
   ```
   The IP address you set should be returned.

## Step 3: Create API Token in Cloudflare

1. Go to the **Profile** section in Cloudflare and navigate to **API Tokens**.
2. Create a new **API Token** and select the **Edit zone DNS** permission.
3. In the **Zone Resources** section, select your domain, then save the generated token.

## Step 4: Install Docker

1. Visit [Docker](https://www.docker.com/) and download Docker Desktop.
2. If needed, follow the instructions to install **WSL** (Windows Subsystem for Linux) to enable Docker on your system.
3. Once installed, restart your system to ensure Docker works properly.

## Step 5: Install Nginx Proxy Manager with Docker

1. Create a folder called `nginx_proxy_manager`.
2. Inside this folder, create a file named `docker-compose.yml` and paste the following code into it:
   ```yaml
   services:
     db:
       image: mariadb:10.11
       environment:
         MYSQL_ROOT_PASSWORD: "supersecret"
         MYSQL_DATABASE: "npm"
         MYSQL_USER: "npm"
         MYSQL_PASSWORD: "supersecret"
       volumes:
         - ./mysql:/var/lib/mysql
       restart: unless-stopped

     npm:
       image: jc21/nginx-proxy-manager:latest
       ports:
         - "81:81"    # UI
         - "443:443"  # HTTPS
       environment:
         DB_MYSQL_HOST: "db"
         DB_MYSQL_PORT: 3306
         DB_MYSQL_USER: "npm"
         DB_MYSQL_PASSWORD: "supersecret"
         DB_MYSQL_NAME: "npm"
       volumes:
         - ./data:/data
         - ./letsencrypt:/etc/letsencrypt
       depends_on:
         - db
       restart: unless-stopped
   ```

3. Navigate to the directory where the `docker-compose.yml` file is located and run the following command:
   ```bash
   docker compose up -d
   ```

4. Once the installation is successful, open your browser and visit:
   ```bash
   http://localhost:81/
   ```
   - **Email**: `admin@example.com`
   - **Password**: `changeme`

## Step 6: Configure Nginx Proxy Manager

1. After logging into Nginx Proxy Manager, go to the **Proxy Hosts** menu and create a **New Proxy Host**.
   - **Domain Names**: Enter the subdomain you created in Step 2 (e.g., `stream.yourdomain.com`).
   - **Scheme**: `http`
   - **Forward Hostname / IP**: `host.docker.internal`
   - **Port**: 80
   - Enable the following options:
     - **Block Common Exploits** > True
     - **Websockets Support** > True
     - **Cache Assets** > False

2. Go to the **SSL** tab and select **Request a new SSL Certificate**.
   - **Use a DNS Challenge**: True
   - **DNS Provider**: Cloudflare
   - In the **DNS Cloudflare API Token** field, paste the token you generated in Step 3.
   - Click **Save**.

## Step 7: Install and Set Up Unreal Engine Pixel Streaming

1. Download **PixelStreamingInfrastructure** from the following GitHub repository:
   ```bash
   https://github.com/Qoo-Studio/PixelStreamingInfrastructure
   ```
2. Navigate to the `PixelStreamingInfrastructure-main\SignallingWebServer\platform_scripts\cmd` directory.
3. Run the following commands:
   - First, execute `setup`, then run `start` to launch the service.

4. For more information on setting up Pixel Streaming, refer to the official Unreal Engine documentation:
   [Getting Started with Pixel Streaming in Unreal Engine](https://dev.epicgames.com/documentation/en-us/unreal-engine/getting-started-with-pixel-streaming-in-unreal-engine)

## Conclusion

Now, your **Pixel Streaming** setup is complete, and you can access the stream through the subdomain created in Cloudflare. Use the HTTPS link to view the Unreal Engine stream.
