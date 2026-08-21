# Notas de Implementación y Auditoría — Reto IT Alegra

---

## 1. Agente e Instalación
Para el desarrollo de las tareas de este reto se utilizó **Gemini CLI** (módulo npm oficial `@google/gemini-cli`), ejecutándose sobre el entorno de ejecución **Node.js v24.19.0**.  
La autenticación y consumo del modelo de lenguaje se realizaron mediante una **clave de API gratuita de Google AI Studio**, permitiendo interactuar directamente con la API de Gemini de forma segura, rápida y con una excelente comprensión del contexto local del workspace.

---

## 2. Tareas Delegadas al Agente
Se configuró y delegó al agente de IA un conjunto de responsabilidades clave dentro del flujo operativo de IT de Alegra:
* **Establecimiento de Contexto (`GEMINI.md`):** Definición de las reglas obligatorias de IT (administración de accesos, offboarding, control de licencias pagas y auditoría de inactividades).
* **Auditoría de Accesos y Licencias:** Lectura, cruce y análisis correlacional de los datos en `data/usuarios.csv`, `data/licencias.csv` y `data/logins.csv` para construir un reporte detallado en `evidencia/auditoria-accesos.md`.
* **Resolución de Tickets:** Procesamiento automático y redacción de respuestas detalladas para los 5 tickets ubicados en `tickets/`, incorporando la sección formal de `## Respuesta de IT` con su respectiva decisión, justificación y regla de IT aplicada.
* **Finalización del Playbook de Offboarding:** Conversión del borrador `playbooks/offboarding.md` en un Procedimiento Operativo de Producción robusto paso a paso, incluyendo una checklist de verificación final y un prompt reutilizable para automatización con agentes de IA.

---

## 3. Correcciones Realizadas (Criterio Propio)
Durante la sesión, se aplicó un criterio de validación cruzada humana e informática para asegurar la máxima calidad y precisión del entregable:
* **Verificación Exhaustiva de Cuentas Huérfanas:** Se identificó y validó que el agente detectara de forma explícita la licencia activa de `dev.externo@alegra.com` en GitHub Team, la cual representa un riesgo de gobernanza al no figurar en `usuarios.csv`.
* **Detección de Licencias Duplicadas:** Se comprobó minuciosamente el caso de Juan Pérez, detectando la duplicidad de costos por el cobro simultáneo en su cuenta oficial (`juan.perez@alegra.com`) e inactiva desde 2024, y su cuenta de uso real no oficial (`jperez@alegra.com`).
* **Saneamiento de Registros de Logins:** Se verificó el cálculo de días de inactividad respecto a la fecha de corte `2026-07-15`, detectando que María Fernanda López acumulaba más de 120 días sin uso en herramientas clave y que Jorge Ramírez registró un login no autorizado 21 días después de su retiro formal.
* **Ajuste de Formatos:** Se estandarizó la estructura visual de las respuestas dentro de cada ticket, asegurando consistencia estética y semántica bajo markdown.

---

## 4. Mejoras Futuras
Con mayor tiempo de desarrollo, se proponen las siguientes integraciones y automatizaciones avanzadas:
1. **Script de Automatización en Python / Node.js:** Implementar un script que, al procesar un ticket de offboarding, actualice automáticamente los CSV de bases de datos (`usuarios.csv` y `licencias.csv`), calcule la inactividad de forma exacta con la biblioteca `pandas` y genere el archivo de evidencia `.md` de forma instantánea.
2. **Implementación de un servidor MCP (Model Context Protocol):** Conectar al agente de IA con APIs reales de Google Workspace, Salesforce, Figma y GitHub, permitiendo que la IA suspenda o reasigne licencias reales en la nube en tiempo real ante la aprobación de un ticket de soporte.
3. **Módulo de Alertas Financieras:** Desarrollar un sistema de alertas proactivas que notifique automáticamente al canal de IT cuando una licencia de alto costo supere los 45 días de inactividad para su inmediata reasignación antes de llegar a los 60 días reglamentarios.