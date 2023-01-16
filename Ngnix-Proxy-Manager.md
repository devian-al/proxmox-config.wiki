# Installation

The first step is to create a network for Nginx Proxy Manager (NPM). Open the **Networks** section and click the button **Add Network** to create a new network.

[![Portainer Networks List](https://www.howtoforge.com/images/how_to_install_and_use_portainer_for_docker_management_with_nginx_proxy_manager/portainer-networks-list.png)](https://www.howtoforge.com/images/how_to_install_and_use_portainer_for_docker_management_with_nginx_proxy_manager/big/portainer-networks-list.png)

Give a name to the network and leave all the settings unchanged. Click the **Create the network** button to finish.

[![Portainer Create Network Page](https://www.howtoforge.com/images/how_to_install_and_use_portainer_for_docker_management_with_nginx_proxy_manager/portainer-create-network-page.png)](https://www.howtoforge.com/images/how_to_install_and_use_portainer_for_docker_management_with_nginx_proxy_manager/big/portainer-create-network-page.png)

Visit the **Stacks** and create a new stack using the **Add stack** button.

[![Portainer Stacks Page](https://www.howtoforge.com/images/how_to_install_and_use_portainer_for_docker_management_with_nginx_proxy_manager/portainer-stacks-page.png)](https://www.howtoforge.com/images/how_to_install_and_use_portainer_for_docker_management_with_nginx_proxy_manager/big/portainer-stacks-page.png)

Name the stack as `nginx-proxy-manager` and paste the following code into it.

```
version: "3.3"
services:
  npm-app:
    image: 'jc21/nginx-proxy-manager:latest'
    container_name: npm-app
    restart: unless-stopped
    ports:
      - '80:80' # Public HTTP Port
      - '443:443' # Public HTTPS Port
      - '81:81' # Admin Web Port
      # Add any other Stream port you want to expose
      # - '21:21' # FTP
    environment:
      DB_MYSQL_HOST: "npm-db"
      DB_MYSQL_PORT: 3306
      DB_MYSQL_USER: "npm"
      DB_MYSQL_PASSWORD: ${DB_MYSQL_PASSWORD}
      DB_MYSQL_NAME: "npm"
      # Uncomment the line below if IPv6 is not enabled on your host
      # DISABLE_IPV6: 'true'
    volumes:
      - ./npm-data:/data:Z
      - ./letsencrypt:/etc/letsencrypt:Z
    depends_on:
      - npm-db
    networks:
      - npm-network
      - npm-internal

  npm-db:
    image: 'mariadb:latest'
    container_name: npm-db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: 'npm'
      MYSQL_USER: 'npm'
      MYSQL_PASSWORD: ${DB_MYSQL_PASSWORD}
    volumes:
      - ./npm-data/mysql:/var/lib/mysql:Z
    networks:
      - npm-internal

networks:
  npm-internal:
  npm-network:
    external: true
```

[Reference](https://www.howtoforge.com/how-to-install-and-use-portainer-for-docker-management-with-nginx-proxy-manager/)