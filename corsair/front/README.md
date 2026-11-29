# Traefik

```
docker network create --driver bridge --subnet 172.18.0.0/16 --ip-range 172.18.1.0/24 traefik
```

```
#  docker exec crowdsec cscli bouncers add traefik -o raw 
sops -d encrypted.traefik.env > traefik.env
sops -d encrypted.tinyauth.env > tinyauth.env
sops -d traefik/secrets/encrypted.middlewares.yml > traefik/config/security/middlewares.yml
docker compose up -d
```

## Upgrade CrowSec Hub
```
docker exec crowdsec cscli hub update
docker exec crowdsec cscli hub upgrade
```
