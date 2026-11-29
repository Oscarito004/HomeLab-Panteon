# Beszel (Argos)

> **Rol en el Panteón:** El vigilante del sistema. Monitoreo ligero y en tiempo real de recursos de hardware (CPU, RAM, Disco, Red) y métricas de contenedores Docker.

---

## Descripción Beszel

es un panel de monitoreo de servidores moderno y de muy bajo consumo de recursos. Consta de dos partes:

1. **Beszel Hub (Panel Central):** Muestra los gráficos, alertas e interfaz web para visualizar el estado de todos los nodos.
2. **Beszel Agent (Agente de Métricas):** Pequeño daemon que se ejecuta en cada servidor/nodo para recolectar las métricas locales y enviarlas al Hub.

---

## Puertos Utilizados

| Puerto Host | Puerto Contenedor | Protocolo | Servicio / Uso |
| :---: | :---: | :---: | :--- |
| `8090` | `8090` | `TCP` | Interfaz Web del Panel Central (Hub) |
| `45876` | `45876` | `TCP` | Puerto de comunicación del Agente local |
