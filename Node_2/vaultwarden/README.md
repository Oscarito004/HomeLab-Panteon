# Vaultwarden (Hécate)

> **Rol en el Panteón:** Guardiana de las llaves y secretos. Servidor ligero de gestión de contraseñas y datos sensibles (compatible con el ecosistema Bitwarden).

---

## Descripción

Vaultwarden es una implementación ligera en Rust del servidor de Bitwarden. Permite alojar de forma local y privada la bóveda de contraseñas, llaves de acceso (*passkeys*), notas seguras y tarjetas, ofreciendo sincronización total con las aplicaciones móviles, extensiones de navegador y clientes de escritorio oficiales de Bitwarden.

---

## Puertos Utilizados

| Puerto Host | Puerto Contenedor | Protocolo | Servicio / Uso |
| :---: | :---: | :---: | :--- |
| `8080` | `80` | `TCP` | Interfaz Web y API del servicio |
| `3012` | `3012` | `TCP` | Servicio de WebSocket para sincronización en tiempo real |
