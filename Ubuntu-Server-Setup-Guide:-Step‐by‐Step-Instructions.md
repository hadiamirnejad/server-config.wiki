**Set up your Ubuntu server (or any other Linux server with minor adjustments) step by step following these instructions.**
# Server config
# Update Server
`sudo apt update`.
`sudo apt upgrade`

## Install Docker
Run the following command to uninstall all conflicting packages:
```for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done```

1. First, update your package list and install required dependencies:
   ```ruby
   sudo apt update
   sudo apt install -y ca-certificates curl gnupg lsb-release
   ```
2. Add Docker's official GPG key:
   ```ruby
   sudo mkdir -m 0755 -p /etc/apt/keyrings
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
   ```

3. Set up the Docker repository:

   ```ruby
   echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
   ```

4. Update package list again and install Docker:

   ```ruby
   sudo apt update
   sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
   ```

5. Add your user to the docker group to run Docker without sudo:

   ```ruby
   sudo usermod -aG docker $USER
   ```

6. Verify the installation:

   ```ruby
   docker --version
   docker compose version
   ```

7. Start and enable Docker service:

   ```ruby
   sudo systemctl start docker
   sudo systemctl enable docker
   ```

After these steps, you'll need to log out and log back in for the group changes to take effect.
To test if everything is working, you can run:
   ```ruby
   docker run hello-world
   ```

# Install Portainer
First, create the volume that Portainer Server will use to store its database:
`docker volume create portainer_data`

Then, download and install the Portainer Server container:

```ruby
docker run -d -p 9000:9000 --name portainer \
    --restart=always \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer_data:/data \
    portainer/portainer-ce:2.21.4
```
> [!NOTE]
> By default, Portainer generates and uses a self-signed SSL certificate to secure port 9443. Alternatively you can provide your own SSL certificate during installation or via the Portainer UI after installation is complete.

> [!NOTE]
> If you require HTTP port 9000 open for legacy reasons, add the following to your `docker run` command:
> `-p 9000:9000`

Portainer Server has now been installed (You can access Portainer at `http://[YOUR IP SERVER]:[PORTAINER PORT (default 9000)]`). You can check to see whether the Portainer Server container has started by running `docker ps`

# Install Caddy
Stable releases:

```ruby
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
```
```ruby
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
```
```ruby
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
```
```ruby
sudo apt update
```
```ruby
sudo apt install caddy
```

# Domain Setting
> [!NOTE]
> For each domain or subdomain, an A record must be added to the DNS server.
> ```ruby
> Name/Host: utrend.ir
> Type: A
> Value: Your server's IP address
> TTL: 3600 (or as needed)
> ```
> ![image](https://github.com/user-attachments/assets/908c78ce-dfdb-4a7b-8b78-a7998f840e8b)

1. Go to `/etc/caddy/Caddyfile`
2. Edit `Caddyfile`:
   For example, to set up DNS for utrend.ir:

   ````ruby
   {
    email example@email.com  # Enter your Email
    http_port 80
    https_port 443
   }
   
   utrend.ir {
      root * /var/www/html/utrend-front
      
      # This line is important - it redirects all paths to index.html
      try_files {path} /index.html
  
      # Previous settings
      encode gzip zstd
      
      header {
          Strict-Transport-Security "max-age=31536000; includeSubDomains"
          X-XSS-Protection "1; mode=block"
          X-Frame-Options "SAMEORIGIN"
          X-Content-Type-Options "nosniff"
          -Server
      }
      
      log {
          output file /var/log/caddy/utrend.ir.log {
              roll_size 10MB
              roll_keep 10
          }
      }
  
      file_server
  
      @www host www.utrend.ir
      redir @www https://utrend.ir{uri} permanent
   }
   import conf.d/*
   ````
3. Create a folder
`mkdir -p /etc/caddy/conf.d`

4. Create a file
   `nano /etc/caddy/conf.d/portainer.utrend.ir`
   The add:

   ```ruby
   portainer.utrend.ir {
    reverse_proxy 127.0.0.1:9000 {
        header_up X-Forwarded-Proto {scheme}
    }
    
    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
        X-XSS-Protection "1; mode=block"
        X-Frame-Options "SAMEORIGIN"
        X-Content-Type-Options "nosniff"
        # Adding WebSocket access
        Access-Control-Allow-Origin "*"
        -Server
    }

    # Adding WebSocket support
    @websocket {
        header Connection *Upgrade*
        header Upgrade websocket
    }
    reverse_proxy @websocket 127.0.0.1:9000
   }
   ```
# Install Postgres with Portainer
## First Create Network:
In Portainer:
   1. Go to Networks tab
   2. Click "Add Network"
   3. Name: my-network
   4. Driver: bridge
   5. Click "Create"

## Install Postgres:
In Portainer:
   1. Go to Stacks tab
   2. Click "Add stack"
   3. Copy and paste the code below
   ```ruby
   version: '3'
   services:
    postgres:
      image: postgres:latest
      container_name: db-postgres
      networks:
        - my_network
      ports:
        - "5432:5432"
      environment:
        - POSTGRES_PASSWORD=your_password
        - POSTGRES_USER=your_user
        - POSTGRES_DB=your_db
      volumes:
        - postgres_data:/var/lib/postgresql/data
   networks:
    my_network:
     driver: bridge
   volumes:
    postgres_data:
   ```
> [!IMPORTANT]
> Change `my-network`, `your_password`, `your_user`, `your_db`

> [!TIP]
> You can use DataGrip application to manage databases
