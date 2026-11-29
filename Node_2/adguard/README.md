# AdGuard Home (Cerbero)

> **Rol en el Panteón:** Guardián de la red local. Responsable del filtrado DNS, bloqueo de publicidad/rastreadores y reescritura de dominios locales (`*.local`).

---

## Descripción

AdGuard Home actúa como el servidor DNS primario para los dispositivos de la red local. Permite centralizar la resolución de nombres, proteger la privacidad al bloquear dominios maliciosos y redirigir nombres de dominio personalizados (`*.local`) hacia las IPs internas de los servicios instalados en el HomeLab.

---

## Puertos Utilizados

| Puerto Host | Puerto Contenedor | Protocolo | Servicio / Uso |
| :---: | :---: | :---: | :--- |
| `53` | `53` | `UDP/TCP` | Servicio de resolución DNS estándar |
| `3000` | `3000` | `TCP` | Interfaz de configuración inicial |
| `80` / `8080` | `80` | `TCP` | Panel de administración Web (post-configuración) |
