# Playbook: Offboarding de Usuario (Procedimiento Operativo de IT)

> **Estado:** PRODUCCIÓN (Aprobado y Formalizado)  
> **Área Responsable:** Departamento de IT  
> **Última Actualización:** 2026-07-15  

---

## 1. Cuándo se ejecuta
Este playbook se activa inmediatamente al recibir una notificación de retiro por parte de **People Ops** a través de un ticket de soporte. La fecha de ejecución efectiva debe coincidir estrictamente con el último día de labores del colaborador.

---

## 2. Procedimiento de Offboarding (Paso a Paso)

### Paso 1: Verificación de Identidad y Diagnóstico de Accesos
* **Objetivo:** Validar la desvinculación y mapear el alcance de las cuentas del usuario.
* **Acciones:**
  1. Confirmar el nombre, correo corporativo oficial, área y fecha efectiva de retiro en la solicitud de People Ops.
  2. Buscar al colaborador en la base de datos oficial `data/usuarios.csv` para comprobar su estado de contratación ("activo").
  3. Filtrar el archivo `data/licencias.csv` por el correo del colaborador para listar todas las licencias y herramientas pagas asignadas.
  4. Consultar el historial de inicios de sesión en `data/logins.csv` para mapear cuándo fue su última actividad y evitar la retención de herramientas no utilizadas.

### Paso 2: Suspensión de Cuenta de Google Workspace (Identity Provider)
* **Objetivo:** Desactivar de forma centralizada la identidad y el acceso primario del colaborador.
* **Acciones:**
  1. Acceder a la Consola de Administración de Google Workspace.
  2. Cambiar el estado del usuario de **"Activo"** a **"Suspendido"**.
  3. **Regla de Oro:** Nunca eliminar la cuenta del usuario de manera inmediata; la suspensión preserva los correos y archivos para su posterior auditoría y transferencia, evitando que el excolaborador acceda mediante Single Sign-On (SSO).

### Paso 3: Revocación de Licencias de Terceros
* **Objetivo:** Detener la facturación de servicios de terceros y asegurar el entorno tecnológico.
* **Acciones:**
  1. Revocar y remover de forma inmediata los accesos a herramientas de pago asociadas (ej. Salesforce, Figma, GitHub Team).
  2. Modificar el estado de las licencias del colaborador en `data/licencias.csv` de **"activa"** a **"suspendida"** (o dar de baja el registro de la licencia si se reasigna).
  3. **Prioridad de Ejecución:**
     * **Salesforce:** Desactivar de inmediato para liberar la licencia de alto costo ($80.00 USD/mes).
     * **Figma Professional:** Desactivar la cuenta del colaborador de la organización de Figma ($15.00 USD/mes).
     * **GitHub Team:** Remover al colaborador del repositorio y de la organización en GitHub ($4.00 USD/mes).

### Paso 4: Transferencia de Datos, Propiedad y Google Drive
* **Objetivo:** Garantizar la continuidad de la operación interna del área a la que pertenecía el excolaborador.
* **Acciones:**
  1. Revisar si la solicitud de People Ops o el líder del área designan un receptor para los archivos de Google Drive.
  2. En la Consola de Administración de Google, ejecutar la **Transferencia de Propiedad de Google Drive** hacia el correo del líder del área o el colaborador designado.

### Paso 5: Actualización de Bases de Datos y Registro de Evidencia Formal
* **Objetivo:** Mantener la integridad de los datos de IT y documentar el cumplimiento normativo.
* **Acciones:**
  1. Modificar el archivo `data/usuarios.csv`: cambiar el estado del colaborador de **"activo"** a **"retirado"** y rellenar la columna `fecha_retiro` con la fecha efectiva del cese de actividades.
  2. Generar un comprobante de suspensión o captura de pantalla que valide la desactivación de cada una de las cuentas (Google Workspace, Salesforce, Figma, etc.).
  3. Guardar la evidencia formal en la carpeta `evidencia/` utilizando la siguiente nomenclatura estándar: `evidencia/offboarding-[correo_colaborador].md`.

---

## 3. Verificación Final (Lista de Control)
- [ ] La cuenta de Google Workspace está marcada como **Suspendida**.
- [ ] Todas las licencias de terceros pagas (Salesforce, Figma, GitHub, etc.) han sido revocadas en el portal de cada proveedor.
- [ ] La propiedad del Google Drive del excolaborador ha sido transferida de forma íntegra.
- [ ] El archivo `data/usuarios.csv` refleja el estado de **"retirado"** con su respectiva `fecha_retiro`.
- [ ] El archivo `data/licencias.csv` refleja el estado de **"suspendida"** para las licencias ligadas a su correo.
- [ ] Se ha guardado el archivo de evidencia en `evidencia/` siguiendo la nomenclatura oficial.

---

## 4. Guía para Agentes de IA: Automatización de Offboarding (Prompt Reutilizable)

*Copia y pega el siguiente prompt para que un Agente de IA ejecute un proceso de offboarding idéntico al estándar de Alegra utilizando un ticket de soporte como entrada:*

```markdown
Eres un Agente de IT automatizado de Alegra encargado de ejecutar un proceso de offboarding. Tu objetivo es procesar un ticket de solicitud de retiro y actualizar el workspace en cumplimiento estricto de las políticas internas y el Playbook de Offboarding.

Sigue rigurosamente estos pasos lógicos:

### 1. Lectura del Ticket y Análisis de Datos
- Lee el archivo del ticket de retiro proporcionado (ej. `tickets/TICKET-005.md` o `tickets/TICKET-003.md`).
- Identifica el correo del colaborador a desvincular, su área, su cargo y la fecha de retiro efectiva.
- Cruza la información leyendo `data/usuarios.csv` para verificar su registro oficial.
- Lee `data/licencias.csv` para identificar las herramientas pagas asignadas a su correo corporativo.

### 2. Ejecución de Cambios en la Base de Datos (Simulación de Suspensión)
Modifica de manera precisa los archivos de datos aplicando las siguientes reglas:
- **En `data/usuarios.csv`:** Cambia el `estado` del usuario a `retirado` e incluye la fecha del retiro efectiva en la columna `fecha_retiro`.
- **En `data/licencias.csv`:** Busca todos los registros de licencias correspondientes al correo del colaborador retirado y cambia su `estado` a `suspendida`.

### 3. Registro de Evidencia Formal
- Crea un archivo markdown de evidencia en la ruta `evidencia/offboarding-[correo_colaborador].md`.
- El archivo de evidencia debe documentar formalmente las acciones realizadas, el ahorro mensual proyectado (calculado a partir de los costos en `licencias.csv`) y la lista de control de verificación final con los pasos completados.

### 4. Respuesta de IT en el Ticket
- Edita el ticket de soporte del retiro agregando al final la sección `## Respuesta de IT`.
- Estructura la respuesta con:
  - **Decisión:** Aprobado (Programado/Ejecutado)
  - **Justificación:** Detalles del proceso ejecutado, cuentas dadas de baja, ahorro obtenido, destino de los archivos de Drive y confirmación del registro de la evidencia.
  - **Regla de IT aplicada:** Regla 2 (Offboarding), Regla 4 (Inactividad de Licencias) y Regla 5 (Evidencia).

Procesa esta solicitud de forma autónoma y precisa, garantizando que el workspace quede perfectamente estructurado y libre de riesgos de seguridad, recuerda utilizar de ejemplo los tickets ya contestados bajo esos estandares establecidos.
```