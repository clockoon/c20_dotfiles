C20::DTFL
=========

Collection of dotfile required for building and maintaining [C20](https://c20.kr) server. 

Disclaimer: following descriptions & instructions are written based on the RHEL-like (almalinux)

## Containers
This setup uses [Podman](https://podman.io/) for managing containers; it is less handy than Docker compose, but supported stable in most of RHEL-based distributions. The structure of containers are as follows:

- [Nginx](https://nginx.org/): gate of all other apps hiding behind itself. It redirect to different apps via subdomains.
- [Redmine](https://www.redmine.org/)
- [DokuWiki](https://dokuwiki.org/)
- [Mariadb](https://mariadb.org/): stores all of database requires for other apps
  - Phorge

## Installation
> sudo ln -s /home/opc/repos/c20_dotfiles/podman/c20-proxy.network /usr/share/containers/systemd/c20-proxy.network
> sudo ln -s /home/opc/repos/c20_dotfiles/podman/c20-db.network /usr/share/containers/systemd/c20-db.network
> sudo ln -s /home/opc/repos/c20_dotfiles/podman/c20-[service].container /usr/share/containers/systemd/c20-[service].container

### Container
> sudo systemctl daemon-reload  
> sudo systemctl restart [service]

#### nginx

#### mariadb

#### redmine
database install:

> sudo podman exec -it systemd-c20-mariadb bash
> mariadb -u root -p
> CREATE DATABASE redmine CHARACTER SET utf8mb4;
> CREATE USER 'redmine'@'localhost' IDENTIFIED BY 'my_password';
> GRANT ALL PRIVILEGES ON redmine.* TO 'redmine'@'localhost';

To use repositories, create symlink to `redmine/repos/[reponame]`, and set URL as `/usr/repos/[reponame]`.

### DokuWiki

### Non-container

#### SSL cert
The most easy way is using Cloudflare Cert, therefore other method will be used in future.

## Troubleshooting

### Applying child container's IP address change
> sudo podman exec systemd-c20-nginx nginx -s reload