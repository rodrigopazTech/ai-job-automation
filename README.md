# AI-Powered Job Hunt & Auto-CV Generator 🚀

Este proyecto automatiza la búsqueda de empleo de alto valor (High-Ticket) utilizando **n8n**, **Apify** y agentes de **IA (Gemini)**.

## 🏗️ Arquitectura
*   **n8n (Docker):** Orquestador principal con base de datos Postgres y Qdrant (Vector DB).
*   **Apify:** Scrapping avanzado de LinkedIn e Indeed (evitando bloqueos).
*   **Google Gemini:** Redacción de CVs personalizados basados en un perfil maestro en Markdown.
*   **Telegram:** Interfaz de control y recepción de vacantes/CVs.

## 📂 Archivos en este Repo
*   `Perfil_Profesional.md`: El "cerebro" profesional del candidato.
*   `Plan_Automatizacion.md`: El plan maestro técnico.
*   `blueprint_cv_generator.json`: Flujo de n8n para generar CVs.
*   `blueprint_job_searcher.json`: Flujo de n8n para buscar vacantes con Apify.
*   `docker-compose.yaml`: Configuración para levantar el entorno en cualquier máquina.

---

## ⚠️ Pendientes por hacer (Próximos Pasos)

Para que el sistema funcione al 100%, debes completar estas tareas:

1.  **Configuración de n8n:**
    *   Levantar el entorno con `docker-compose up -d`.
    *   Importar los archivos `.json` (blueprints) en la interfaz de n8n.
2.  **Credenciales (Secretos):**
    *   **Telegram Bot:** Crear un bot con @BotFather y obtener el `TELEGRAM_BOT_TOKEN`.
    *   **Apify:** Obtener el `APIFY_API_TOKEN` en la consola de Apify.
    *   **Google AI Studio:** Obtener la `GOOGLE_API_KEY` para el nodo de Gemini.
3.  **Configuración de Apify:**
    *   Configurar los "Actors" de LinkedIn e Indeed con los filtros de búsqueda deseados.
4.  **Integración MCP:**
    *   Finalizar la conexión del servidor MCP si deseas que el agente de IA maneje n8n directamente.

---
*Proyecto orquestado por Gemini CLI - Rodrigo Paz (2026)*
