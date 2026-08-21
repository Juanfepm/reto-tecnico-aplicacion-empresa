# Reporte de Auditoría de Accesos y Licencias de IT — Alegra

**Fecha de la Auditoría:** 2026-07-15  
**Auditor:** Analista de IT  
**Estado:** Finalizado  

---

## 1. Objetivo del Reporte
Evaluar de forma rigurosa la base de datos de usuarios, licencias asignadas e inicios de sesión en Alegra, con el fin de identificar brechas de seguridad, incumplimiento de políticas internas, cuentas huérfanas o duplicadas, y oportunidades de optimización de costos mediante la detección de licencias inactivas.

Este análisis se rige estrictamente por las **6 Reglas de IT de Alegra** y toma como fecha de corte el **15 de julio de 2026**.

---

## 2. Resumen Ejecutivo
Tras contrastar los archivos `usuarios.csv`, `licencias.csv` y `logins.csv`, se han detectado múltiples vulnerabilidades críticas de seguridad y una fuga financiera recurrente significativa. 

Los hallazgos principales incluyen:
- **Incumplimiento de Offboarding (Regla 2):** Un colaborador retirado mantiene accesos activos en Google Workspace y Salesforce, habiendo registrado un login posterior a su desvinculación efectiva.
- **Licencias Inactivas por más de 60 días (Regla 4):** Dos colaboradores mantienen licencias de herramientas pagas de alto costo sin haber registrado actividad reciente, acumulando en un caso más de dos años de inactividad.
- **Cuentas Duplicadas y Huérfanas:** Se identificó una cuenta duplicada para un colaborador activo y una licencia de desarrollo externo asignada a un correo electrónico que no figura en la base oficial de usuarios.
- **Impacto Financiero Mensual:** La falta de control en la asignación e inactividad de licencias representa un desperdicio total de **$202.00 USD mensuales** (o **$206.00 USD mensuales** si se suma el acceso externo no registrado).

---

## 3. Hallazgos Detallados

### 3.1. Incumplimiento Crítico de Offboarding (Regla 2)
La Regla 2 estipula que *toda cuenta de una persona retirada se suspende el mismo día de su retiro*. 

* **Colaborador:** Jorge Ramírez (`jorge.ramirez@alegra.com`)
  * **Cargo/Área:** Analista Financiero (Finanzas)
  * **Fecha de Retiro:** `2026-05-30`
  * **Estado de Licencias:**
    * **Google Workspace:** Estado **Activa** (Debería estar suspendida desde el 2026-05-30). Costo: $12.00 USD/mes.
    * **Salesforce:** Estado **Activa** (Debería estar suspendida o reasignada). Costo: $80.00 USD/mes.
  * **Registro de Logins Sospechosos:**
    * **Último Login en Google Workspace:** `2026-06-20`
    * **Gravedad:** **CRÍTICA**. El usuario inició sesión 21 días después de su fecha de retiro efectiva. Esto representa una vulnerabilidad de seguridad grave y un posible acceso no autorizado a información confidencial.
    * **Último Login en Salesforce:** `2026-05-28` (Previo al retiro, pero la licencia sigue activa y facturando).

### 3.2. Licencias Inactivas por más de 60 días (Regla 4)
La Regla 4 establece que *licencias sin uso por más de 60 días deben reportarse para reasignación o cancelación*.

* **Colaborador:** María Fernanda López (`maria.lopez@alegra.com`)
  * **Cargo/Área:** Especialista de Contenido (Marketing)
  * **Licencias Afectadas por Inactividad:**
    * **Salesforce (Sales Cloud):** Último login el `2026-02-28`. Inactividad de **137 días** (4.5 meses). Costo mensual: $80.00 USD.
    * **Figma (Professional):** Último login el `2026-03-10`. Inactividad de **127 días** (4.2 meses). Costo mensual: $15.00 USD.
  * **Impacto:** Un desperdicio acumulado mensual de $95.00 USD en herramientas no utilizadas para su rol actual.

* **Colaborador:** Juan Pérez (`juan.perez@alegra.com`)
  * **Cargo/Área:** Diseñador de Producto (Diseño)
  * **Licencia Afectada por Inactividad:**
    * **Figma (Professional):** Último login el `2024-03-20`. Inactividad de **847 días** (más de 2 años). Costo mensual: $15.00 USD.
  * **Gravedad:** **ALTA**. Se ha facturado y pagado una licencia de Figma activa para este usuario oficial durante más de 24 meses sin que se registre un solo inicio de sesión.

### 3.3. Cuentas Duplicadas, Huérfanas o No Oficiales
* **Duplicación de Cuentas de Figma (Juan Pérez):**
  * En `licencias.csv` y `logins.csv` se encuentra el correo `jperez@alegra.com` con titular registrado como "Juan Perez". 
  * Este correo no existe en `usuarios.csv`, pero registra un login muy reciente el `2026-07-01` en Figma. 
  * Al mismo tiempo, su cuenta oficial `juan.perez@alegra.com` tiene otra licencia activa de Figma inactiva desde `2024-03-20`.
  * **Conclusión:** Juan Pérez utiliza la cuenta no oficial `jperez@alegra.com` para trabajar, mientras que su cuenta corporativa oficial `juan.perez@alegra.com` tiene una licencia redundante que genera un gasto duplicado de $15.00 USD mensuales.

* **Cuenta Externa No Registrada (`dev.externo@alegra.com`):**
  * Posee una licencia activa de **GitHub Team** (Costo: $4.00 USD/mes), asignada desde el `2025-06-15`, y registró login el `2026-07-12`.
  * No existe registro de este correo electrónico ni del titular en `usuarios.csv`.
  * **Conclusión:** Aunque la cuenta está activa, representa un riesgo de gobernanza al no estar formalmente mapeada en la nómina ni en el listado oficial de colaboradores de Alegra.

---

## 4. Impacto Financiero (Fuga de Dinero Mensual)

La siguiente tabla resume los costos innecesarios que Alegra está asumiendo mensualmente debido a los fallos detectados:

| Colaborador | Correo Afectado | Licencia / Producto | Costo Mensual (USD) | Causa del Desperdicio |
| :--- | :--- | :--- | :--- | :--- |
| **Jorge Ramírez** | `jorge.ramirez@alegra.com` | Google Workspace | $12.00 | Retirado el 2026-05-30 |
| **Jorge Ramírez** | `jorge.ramirez@alegra.com` | Salesforce | $80.00 | Retirado el 2026-05-30 |
| **María F. López** | `maria.lopez@alegra.com` | Salesforce | $80.00 | Inactiva por 137 días |
| **María F. López** | `maria.lopez@alegra.com` | Figma | $15.00 | Inactiva por 127 días |
| **Juan Pérez** | `juan.perez@alegra.com` | Figma | $15.00 | Inactiva por 847 días (Duplicada) |
| **Desconocido** | `dev.externo@alegra.com` | GitHub Team | $4.00 | Cuenta no registrada en base oficial |
| **TOTAL GENERAL** | | | **$206.00 USD** | **Fuga Mensual Recurrente** |

---

## 5. Recomendaciones y Plan de Acción

Para corregir los incumplimientos normativos y detener la pérdida de presupuesto, el departamento de IT de Alegra debe ejecutar las siguientes acciones de inmediato:

1. **Suspensión Inmediata por Offboarding Tardío:**
   * Suspender la cuenta de Google Workspace de `jorge.ramirez@alegra.com`.
   * Revocar y cancelar la licencia de Salesforce de `jorge.ramirez@alegra.com`.
   * *Investigar el login realizado el 2026-06-20* para determinar si se trató de un acceso malintencionado o un error del excolaborador.

2. **Remediación de Inactividad de Licencias (Regla 4):**
   * Retirar/cancelar las licencias de Salesforce ($80.00 USD) y Figma ($15.00 USD) de `maria.lopez@alegra.com`, previa confirmación de su líder de área si es que requiere mantenerlas suspendidas o eliminadas definitivamente.
   * Retirar la licencia de Figma de la cuenta oficial `juan.perez@alegra.com` de manera inmediata para eliminar el cobro duplicado.

3. **Saneamiento de Cuentas Duplicadas y Externas:**
   * Unificar la cuenta de Figma de Juan Pérez. Se debe estandarizar el uso de su correo oficial `juan.perez@alegra.com` y dar de baja la cuenta no oficial `jperez@alegra.com`, migrando sus proyectos si es necesario.
   * Solicitar a People Ops la aclaración del estado contractual de `dev.externo@alegra.com`. Si es un contratista válido, debe ser incorporado a `usuarios.csv` con estado específico (ej. "externo" o "activo-temporal"); de lo contrario, se debe suspender su acceso de GitHub Team inmediatamente.

4. **Automatización y Mejora de Procesos:**
   * Completar y publicar el **Playbook de Offboarding** (`playbooks/offboarding.md`) para que incluya de forma obligatoria la suspensión de licencias de terceros (Salesforce, Figma, GitHub, etc.) el mismo día del retiro.
   * Implementar alertas automáticas de inactividad de licencias de más de 45 días para reaccionar antes del límite de 60 días establecido por la Regla 4.
