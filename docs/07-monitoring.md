## Uptime Kuma

Uptime Kuma provides availability monitoring for infrastructure devices and web services.

### Deployment

- Host: `rpi01`
- Docker container: `uptime-kuma`
- Web interface: `http://10.0.20.10:3001`
- Managed with Docker Compose
- Compose project: `management`
- Persistent Docker volume configured

### Configured Monitors

| Monitor | Type | Target | Interval |
| :--- | :--- | :--- | :--- |
| fw01 | Ping | 10.0.20.1 | 60 seconds |
| rpi01 | Ping | 10.0.20.10 | 60 seconds |
| Portainer - rpi01 | HTTP(S) | https://10.0.20.10:9443 | 60 seconds |
| Uptime Kuma - rpi01 | HTTP(S) | http://10.0.20.10:3001 | 60 seconds |

Portainer monitoring is configured to accept its current self-signed TLS certificate.

All configured monitors were verified as operational.
