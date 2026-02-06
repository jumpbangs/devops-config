## LAMP-DOCKER/LNMP-DOCKER Project

A simple LNMP Stack (Linux, Apache/NGINX, MaraiaDB, PHP) that is running on docker.

The configurations for apache/nginx is in their respective folder. Furthermore, the dockerfile for running and installing 
their respective in their Dockerfile.

#### Project Structure
```bash
.
├── apache_docker
│   ├── apache-vhost.conf
│   └── Dockerfile
├── docker-compose.yml
├── nginx_docker
│   ├── Dockerfile
│   └── nginx-vhost.conf
├── php_docker
│   └── Dockerfile
├── README.md
└── www
    └── index.php
```

#### Running the project

```bash
docker compose up -d --build
```

The following project should be running on the following `localhost` or `http://127.0.0.1/`, which is running php system info.
