# CrowdSec MikroTik Collection

Colección personalizada para proteger routers MikroTik version 7.20.6.

## Incluye
- Parser de logs RouterOS
- Detección de fuerza bruta (Winbox / SSH)
- Detección de escaneo de puertos

## Instalación
```bash
cscli collections install custom/mikrotik
systemctl reload crowdsec
