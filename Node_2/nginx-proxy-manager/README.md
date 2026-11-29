# Nginx Proxy Manager (Jano)

> **Rol en el Panteón:** El guardián de las puertas y pasajes. Reverse Proxy responsable de enrutar el tráfico HTTP/HTTPS, gestionar certificados SSL/TLS y redirigir nombres de dominio hacia los servicios del HomeLab.

---

## Descripción

Nginx Proxy Manager (NPM) actúa como el punto de entrada web centralizado para los servicios alojados en el servidor. Permite asignar dominios o subdominios a los puertos internos de los contenedores Docker, gestionar certificados SSL gratuitos (Let's Encrypt) con renovación automática y aplicar reglas de seguridad o restricción de acceso por IP.

---

## Puertos Utilizados

| Puerto Host | Puerto Contenedor | Protocolo | Servicio / Uso |
| :---: | :---: | :---: | :--- |
| `80` | `80` | `TCP` | Tráfico HTTP entrante (y desafío ACME para certificados) |
| `81` | `81` | `TCP` | Panel de administración Web de Nginx Proxy Manager |
| `443` | `443` | `TCP` | Tráfico HTTPS seguro (SSL/TLS) |
