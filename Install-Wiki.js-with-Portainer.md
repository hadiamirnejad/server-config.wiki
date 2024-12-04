> [!TIP]
> For Portainer installation visit [Portainer Installation](https://github.com/hadiamirnejad/server-config/wiki/Ubuntu-Server-Setup-Guide:-Step%E2%80%90by%E2%80%90Step-Instructions#install-portainer)
1. Open Portainer and navigate to your environment
2. Click on "Stacks" in the left sidebar
3. Click "+ Add stack"
4. Give your stack a name (e.g., "wikijs")
5. In the "Web editor" tab, paste the Docker Compose configuration:
```ruby
version: "3"
services:
  wiki:
    image: ghcr.io/requarks/wiki:2
    environment:
      DB_TYPE: postgres
      DB_HOST: postgres    # Name of your PostgreSQL service in the network
      DB_PORT: 5432
      DB_USER: your-db-user
      DB_PASS: your-db-password
      DB_NAME: wikijs
    ports:
      - "3000:3000"
    networks:
      - my_network               # Connect to the network where PostgreSQL is located
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "5"
    restart: unless-stopped

networks:
  my_network:                    # Define existing network
    external: true        # Use external network that was previously created
```

6. Click "Deploy the stack"
> [!NOTE]
> Important notes:
> * The default port is 3000. You can change this in the ports section if needed
> * Make sure to change the database password (POSTGRES_PASSWORD and DB_PASS) to something secure
> * The configuration includes volume persistence for the database
> * Wiki.js will be accessible at http://your-server-ip:3000/ after deployment

Once deployed:
1. Visit the Wiki.js URL
2. Follow the initial setup wizard
3. Create your admin account
4. Start building your wiki!
