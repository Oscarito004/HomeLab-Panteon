# n8n (Hermes)

> **Rol en el Panteón:** El mensajero de los dioses. Motor de automatización de flujos de trabajo, orquestación de eventos y mensajería a través de Webhooks.

---

## Descripción

 n8n es la plataforma de automatización central de datos del HomeLab. Recibe eventos en tiempo real desde Home Assistant y otros servicios, procesa la información mediante nodos visuales o scripts en JavaScript/Python, consulta modelos de IA locales (Ollama/Qwen) y envía diagnósticos o alertas hacia canales externos.

---

## Puertos Utilizados

| Puerto Host | Puerto Contenedor | Protocolo | Servicio / Uso |
| :---: | :---: | :---: | :--- |
| `5678` | `5678` | `TCP` | Interfaz Web de usuario y punto de recepción de Webhooks |
