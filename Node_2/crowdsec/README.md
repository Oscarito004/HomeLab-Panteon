# CrowdSec (Talos)

> **Rol en el Panteón:** El autómata defensivo. Sistema de detección y prevención de intrusiones (IDS/IPS) basado en el análisis de logs y reputación IP compartida en la nube.

---

## Descripción

CrowdSec analiza en tiempo real los logs de acceso de los servicios expuestos o internos (como Nginx Proxy Manager, SSH, AdGuard) para detectar comportamientos maliciosos (escaneos de puertos, ataques de fuerza bruta, inyecciones).

Funciona en dos capas:

1. **CrowdSec Engine (LAPI):** Analiza los logs y decide qué IPs deben ser bloqueadas.

2. **Bouncers (Remediadores):** Aplicadores del bloqueo integrados en el Firewall o en Nginx Proxy Manager para denegar el acceso a atacantes.

---

## Puertos Utilizados

| Puerto Host | Puerto Contenedor | Protocolo | Servicio / Uso |
| :---: | :---: | :---: | :--- |
| `8080` | `8080` | `TCP` | LAPI (Local API) para comunicación con los Bouncers |
| `6060` | `6060` | `TCP` | Puerto de métricas internas (Prometheus / Salud) |
