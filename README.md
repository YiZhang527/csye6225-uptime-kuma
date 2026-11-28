# Uptime Kuma Deployment — CSYE 6225 Optional Project

A self-hosted uptime monitoring tool deployed on the Pextra private cloud VM using Docker.

## Business Goal
Provide small teams and individual site owners with a self-hosted way to monitor the availability and response time of their websites and services, with alerting when something goes down.

## Target Users
Developers, operations engineers, and individual site owners who want visibility into service uptime without relying on a paid third-party service.

## Application
[Uptime Kuma](https://github.com/louislam/uptime-kuma) — an open-source monitoring tool (MIT License).

## Deployment

### Prerequisites
- A Linux VM (Debian 13) with Docker and Docker Compose installed
- Port 3001 accessible

### Steps
```bash
mkdir -p ~/uptime-kuma && cd ~/uptime-kuma
# place docker-compose.yml here
docker compose up -d
```

Then open `http://<VM-IP>:3001` and create an admin account.

### Monitors configured
- Google (https://www.google.com)
- GitHub (https://github.com)
- Northeastern University (https://www.northeastern.edu)

## License
MIT — see [LICENSE](LICENSE).
