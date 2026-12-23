# Mail

```
docker network create plmail --driver bridge
sops -d encrypted.plmail.env > plmail.env
docker compose up -d
```
