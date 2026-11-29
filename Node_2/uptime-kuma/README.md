# Uptime Kuma (Hestia)

> **Rol en el Panteón:** Guardiana de la llama eterna. Monitor de disponibilidad (*uptime*), estado de servicios HTTP/HTTPS/Ping y alertas de latencia o caídas en tiempo real.

---

## Descripción

Uptime Kuma es un panel de monitoreo visual y ligero responsable de supervisar la salud y disponibilidad de todos los servicios e infraestructura de la red. Realiza comprobaciones periódicas (pings ICMP, peticiones HTTP/HTTPS, puertos TCP y consultas DNS) y notifica de forma inmediata ante cualquier interrupción o degradación del servicio.

---

## Puertos Utilizados

| Puerto Host | Puerto Contenedor | Protocolo | Servicio / Uso |
| :---: | :---: | :---: | :--- |
| `3001` | `3001` | `TCP` | Interfaz Web de administración y paneles de estado (*Status Pages*) |
