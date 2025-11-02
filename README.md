# ERPNext-on-Docker-Swarm-Deployment-Guide
To install and configure a production-ready ERPNext instance on a VPS using Docker Swarm, Traefik, and Portainer.


## Phase 1: Prerequisites & DNS Configuration

**1. VPS Requirements:**

> * A clean VPS running Ubuntu 20.04/22.04 LTS.
> * A minimum of 4GB RAM, 2 vCPUs, and 80GB SSD.
> * Root access.

**2. DNS Configuration:**

> * In your domain's DNS manager, create the following A records pointing to your VPS's public IP address:
> * portainer.excelbd.com
> * traefik.excelbd.com
> * erp.com (or your preferred primary domain)

## Phase 2: Initial Server Setup & Docker Swarm

```
# 1. Switch to root and update system
sudo su
apt update && apt upgrade -y

# 2. Set the hostname (use your domain)
export USE_HOSTNAME=docker.excelbd.com
echo $USE_HOSTNAME > /etc/hostname
hostname -F /etc/hostname

# 3. Install Docker using the official script
curl -fsSL get.docker.com -o get-docker.sh
CHANNEL=stable sh get-docker.sh
rm get-docker.sh

# 4. Initialize the Docker Swarm
docker swarm init

# 5. (Optional) Allow non-root user to manage Docker
sudo groupadd docker
sudo usermod -aG docker $USER
# Log out and log back in for this to take effect.
```


## Phase 3: Deploying Traefik as Reverse Proxy with HTTPS

```
# 1. Create a dedicated overlay network for Traefik
docker network create --driver=overlay traefik-public

# 2. Get the node ID and add a label for Traefik
export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
docker node update --label-add traefik-public.traefik-public-certificates=true $NODE_ID

# 3. Set environment variables (REPLACE WITH YOURS)
export EMAIL=admin@excelbd.com
export DOMAIN=traefik.excelbd.com
export USERNAME=admin
export PASSWORD=AStrongSecurePassword123
export HASHED_PASSWORD=$(openssl passwd -apr1 $PASSWORD)

# 4. Download and deploy the Traefik stack
curl -L dockerswarm.rocks/traefik-host.yml -o traefik-host.yml
docker stack deploy -c traefik-host.yml traefik

# 5. Verify the stack is running
docker stack ps traefik
```


## Phase 4: Deploying Portainer for Management

```
# 1. Set the domain for Portainer
export DOMAIN=portainer.excelbd.com

# 2. Label the node for Portainer data persistence
export NODE_ID=$(docker info -f '{{.Swarm.NodeID}}')
docker node update --label-add portainer.portainer-data=true $NODE_ID

# 3. Download and deploy the Portainer stack
curl -L dockerswarm.rocks/portainer.yml -o portainer.yml
docker stack deploy -c portainer.yml portainer

# 4. Verify deployment
docker stack ps portainer
Post-Installation: Access https://portainer.excelbd.com. You will be guided to set up an admin password for the Portainer interface.
```

# Phase 5: Deploying ERPNext

* **1. Create the Necessary Docker Networks:**

```
docker network create --driver=overlay frappe_erp_overlay_network
# 'traefik-public' and 'frappe_network' are created by their respective stacks
```

* **2. Deploy via Portainer:**

* Log in to Portainer.
* Go to Stacks > Add stack.
* Name the stack `erpnext`.
* Copy and paste the provided docker compose.yml (from your original post) into the web editor.
* In the Environment variables section, add the following crucial variables:

## Environment variables

```
DB_PASSWORD = Choose_A_Very_Secure_Password
DB_NAME = frappe
DB_USER = frappe
SITES = erp.com (This must match your DNS A record!)
```

## Docker Compose  File : 

```
version: "3.8"

x-customizable-image: &customizable_image
  image: frappe/erpnext:latest
  deploy:
    update_config:
      parallelism: 1
    rollback_config:
      parallelism: 1

x-backend-defaults: &backend_defaults
  <<: [*customizable_image]
  volumes:
    - sites:/home/frappe/frappe-bench/sites
  deploy:
    replicas: 1
    update_config:
      parallelism: 1
    rollback_config:
      parallelism: 1

services:
  db-master:
    image: mariadb:10.6
    ports:
      - "6033:3306"
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD:?No db password set}
      MYSQL_DATABASE: ${DB_NAME:-frappe}
      MYSQL_USER: ${DB_USER:-frappe}
      MYSQL_PASSWORD: ${DB_PASSWORD}
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
      - --skip-character-set-client-handshake
      - --skip-innodb-read-only-compressed
    volumes:
      - db-data-master:/var/lib/mysql
    networks:
      - frappe_erp_overlay_network
      - frappe_network
    deploy:
      replicas: 1

  redis-cache:
    image: redis:6.2-alpine
    volumes:
      - redis-cache-data:/data
    networks:
      - frappe_erp_overlay_network
    deploy:
      replicas: 1

  redis-queue:
    image: redis:6.2-alpine
    volumes:
      - redis-queue-data:/data
    networks:
      - frappe_erp_overlay_network
    deploy:
      replicas: 1

  configurator:
    <<: *backend_defaults
    entrypoint:
      - bash
      - -c
    command:
      - >
        ls -1 apps > sites/apps.txt;
        bench set-config -g db_host $$DB_HOST;
        bench set-config -gp db_port $$DB_PORT;
        bench set-config -g redis_cache "redis://$$REDIS_CACHE";
        bench set-config -g redis_queue "redis://$$REDIS_QUEUE";
        bench set-config -g redis_socketio "redis://$$REDIS_QUEUE";
        bench set-config -gp socketio_port $$SOCKETIO_PORT;
    environment:
      DB_HOST: db-master
      DB_PORT: 3306
      REDIS_CACHE: redis-cache:6379
      REDIS_QUEUE: redis-queue:6379
      SOCKETIO_PORT: 9000
    networks:
      - frappe_erp_overlay_network
    deploy:
      replicas: 1
      restart_policy:
        condition: none

  backend:
    <<: *backend_defaults
    networks:
      - frappe_erp_overlay_network
    deploy:
      replicas: 1

  frontend:
    <<: *customizable_image
    command:
      - nginx-entrypoint.sh
    environment:
      BACKEND: backend:8000
      FRAPPE_SITE_NAME_HEADER: $$host
      SOCKETIO: websocket:9000
      UPSTREAM_REAL_IP_ADDRESS: ${UPSTREAM_REAL_IP_ADDRESS:-127.0.0.1}
      UPSTREAM_REAL_IP_HEADER: ${UPSTREAM_REAL_IP_HEADER:-X-Forwarded-For}
      UPSTREAM_REAL_IP_RECURSIVE: ${UPSTREAM_REAL_IP_RECURSIVE:-off}
      PROXY_READ_TIMEOUT: ${PROXY_READ_TIMEOUT:-120}
      CLIENT_MAX_BODY_SIZE: ${CLIENT_MAX_BODY_SIZE:-50m}
    volumes:
      - sites:/home/frappe/frappe-bench/sites
    networks:
      - frappe_erp_overlay_network
      - traefik-public
    deploy:
      replicas: 1
      restart_policy:
        condition: on-failure
        delay: 5s
      labels:
        traefik.docker.network: traefik-public
        traefik.enable: "true"
        traefik.constraint-label: traefik-public
        traefik.http.routers.pixfar-http.rule: Host(${SITES:?No sites set})
        traefik.http.routers.pixfar-http.entrypoints: http
        traefik.http.routers.pixfar-http.middlewares: https-redirect
        traefik.http.routers.pixfar-https.rule: Host(${SITES})
        traefik.http.routers.pixfar-https.entrypoints: https
        traefik.http.routers.pixfar-https.tls: "true"
        traefik.http.routers.pixfar-https.tls.certresolver: le
        traefik.http.services.pixfar-.loadbalancer.server.port: "8080"
    depends_on:
      - backend
      - websocket

  websocket:
    <<: [*customizable_image]
    command:
      - node
      - /home/frappe/frappe-bench/apps/frappe/socketio.js
    volumes:
      - sites:/home/frappe/frappe-bench/sites
    networks:
      - frappe_erp_overlay_network
    deploy:
      replicas: 1

  queue-short:
    <<: *backend_defaults
    command: bench worker --queue short
    networks:
      - frappe_erp_overlay_network
    deploy:
      replicas: 1

  queue-long:
    <<: *backend_defaults
    command: bench worker --queue long
    networks:
      - frappe_erp_overlay_network
    deploy:
      replicas: 1

  queue-default:
    <<: *backend_defaults
    command: bench worker --queue default
    networks:
      - frappe_erp_overlay_network
    deploy:
      replicas: 1

  scheduler:
    <<: *backend_defaults
    command: bench schedule
    networks:
      - frappe_erp_overlay_network
    deploy:
      replicas: 1

volumes:
  sites:
  db-data-master:
  redis-cache-data:
  redis-queue-data:

networks:
  frappe_erp_overlay_network:
    external: true
  traefik-public:
    external: true
  frappe_network:
    external: false

```


* Click Deploy the stack.
* Initialization: The initial pull and setup of ERPNext can take 15-30 minutes. You can monitor the progress via the Portainer stack logs.

# Phase 6: Post-Installation & Verification

> * Access ERPNext: Once all containers show a "Running" status, navigate to https://erp.com. You should see the ERPNext "Setup Wizard".
> * Complete Setup: Follow the on-screen wizard to create your first site and set up the administrator account.
> * Verification: Confirm that all services are running correctly by checking the logs for any errors in Portainer.
