# Plan de Automatización: AI-Powered Job Hunt & Auto-CV Generator
**Objetivo:** Maximizar ingresos mediante el descubrimiento proactivo de vacantes de alto valor y la generación instantánea de CVs hiper-personalizados.

---

## 🏗️ 1. Arquitectura Técnica (Stack)

*   **Orquestador:** **n8n** (Hospedado en Raspberry Pi con Docker).
*   **Extracción de Datos (Scraping):** **Apify** (LinkedIn Jobs Scraper / Indeed Scraper).
*   **Cerebro de IA:** **Gemini 1.5 Pro / GPT-4o** (Vía API).
*   **Interfaz de Usuario:** **Bot de Telegram** (Comandos personalizados).
*   **Contexto Maestro:** `Perfil_Profesional.md` (Almacenado localmente y usado como RAG).

---

## 🔄 2. Flujo de Trabajo (Workflow)

### Fase A: Descubrimiento Proactivo (Apify)
1.  **Trigger:** n8n activa una tarea programada (ej. 8:00 AM) o por comando `/buscar`.
2.  **Scraping:** Apify busca vacantes en LinkedIn e Indeed con palabras clave específicas (ej. "AI Automation", "Technical Lead", "Data Analyst").
3.  **Filtro Inicial:** n8n recibe los datos y limpia duplicados o vacantes de baja calidad.

### Fase B: Evaluación Inteligente (IA)
1.  **Comparación:** El Agente de IA toma cada vacante encontrada y la compara con tu `Perfil_Profesional.md`.
2.  **Scoring:** La IA asigna un puntaje del 1 al 10 basado en:
    *   Match tecnológico (Java, Python, IA).
    *   Sector (Automotriz, Fintech, etc.).
    *   Modalidad (Remoto).
3.  **Notificación:** Si el puntaje es > 8, Telegram envía una alerta:
    > 🚀 **¡Nueva Vacante de Alto Valor!**
    > **Empresa:** [Nombre] | **Puesto:** [Puesto] | **Score:** 9.5/10
    > **Razón:** Encaja con tu experiencia en Spring Boot y orquestación de IA.
    > [Link a la Vacante]
    > `Generar CV? [SI] [NO]`

### Fase C: Generación de Documentos
1.  **Acción:** Al presionar **[SI]**, n8n activa el generador.
2.  **Redacción:** La IA redacta un CV en Markdown/HTML y una Carta de Presentación (Cover Letter) que resalte tus logros específicos (ej. SIAJ en Financiera para el Bienestar) alineados a *esa* vacante.
3.  **Conversión:** n8n convierte el documento a PDF.

### Fase D: Entrega y Aplicación
1.  **Envío:** Telegram te envía el PDF final.
2.  **Registro:** n8n guarda un log en Google Sheets/Supabase de a qué vacantes has aplicado y cuándo.

---

## 📂 3. Estructura de Archivos (Directorio: AI_Job_Automation)

1.  `Perfil_Profesional.md`: El "Cerebro" con toda tu experiencia y logros.
2.  `Plan_Automatizacion.md`: Este documento de planificación.
3.  `logs/`: (Futuro) Carpeta para guardar los CVs generados por fecha.
4.  `blueprint_n8n.json`: (Futuro) Exportación del flujo de n8n para respaldo.

---

## 🎯 4. Próximos Pasos (Milestones)

1.  [ ] **Habilitar MCP:** Resolver el error 401 de n8n (Token/Encryption Key) para que yo pueda crear el flujo por ti.
2.  [ ] **Configurar Apify:** Crear los "Actors" iniciales para LinkedIn/Indeed.
3.  [ ] **Crear Bot de Telegram:** Obtener el `BOT_TOKEN`.
4.  [ ] **Primer Sprint de n8n:** Construir el nodo de recepción y filtrado básico.

---
*Plan generado por Gemini CLI - 20/03/2026*
