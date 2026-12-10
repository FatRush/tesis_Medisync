# Guion del Video Demo — MediSync

- **Proyecto:** MediSync — Plataforma Web Progresiva y Móvil Multi-Clínica para Gestión de Citas Médicas
- **Duración total:** 5 minutos (sin audio, narrado en vivo durante la defensa)
- **Datos:** Datos ficticios de prueba (clínicas, médicos y pacientes simulados)

## Acto 1 · Así lo usa tu cliente

| Tiempo | Qué se ve en pantalla | Qué narra el sustentante |
| :--- | :--- | :--- |
| 0:00 - 0:30 | Pantalla de inicio de sesión de MediSync y selección de clínica activa con datos de prueba. | Presentación del acceso multi-tenant donde cada clínica gestiona su propia agenda de forma aislada. |
| 0:30 - 1:05 | Panel administrativo configurando médicos, especialidades y bloques horarios de atención. | El administrador define disponibilidad por consultorio para evitar cruces o duplicidades de horario. |
| 1:05 - 1:45 | Vista móvil/PWA del paciente eligiendo especialidad, médico, fecha y confirmando su cita. | El paciente reserva su cita en segundos desde cualquier dispositivo sin llamadas telefónicas. |
| 1:45 - 2:20 | Tablero de recepción actualizándose en tiempo real con la cita creada y disparo de recordatorio automático. | Recepción visualiza estados en vivo y el sistema envía recordatorios automáticos para reducir el ausentismo. |

## Acto 2 · Por dentro

| Tiempo | Tema técnico | Qué se ve en pantalla | Qué narra el sustentante |
| :--- | :--- | :--- | :--- |
| 2:20 - 2:55 | Código y entrega continua | Repositorio en GitHub mostrando ramas, historial de commits, el pipeline de GitHub Actions en verde y las pruebas automáticas corriendo (`npm test`). | Cada cambio pasa por integración y entrega continua automatizada ejecutando las pruebas unitarias antes de desplegar. |
| 2:55 - 3:25 | Seguridad (Roles y Secretos) | Intento de acceso de un rol paciente a rutas de administración siendo bloqueado, y archivo `.env` / secretos fuera del código fuente. | El control de acceso basado en roles (RBAC) bloquea acciones no autorizadas y las credenciales se gestionan fuera del repositorio. |
| 3:25 - 3:55 | Seguridad (Headers y Ataques) | Herramientas de desarrollador mostrando los headers de seguridad (`Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options: nosniff`) y un intento de inyección XSS/SQL o fuerza bruta bloqueado. | La aplicación protege al cliente mediante cabeceras HTTP estrictas y validación/bloqueo ante entradas maliciosas o intentos repetidos. |
| 3:55 - 4:30 | Integración y APIs | Documentación de los endpoints de la API de citas/notificaciones y ejecución de una llamada real (`POST / GET`) devolviendo respuesta JSON `200 OK`. | MediSync expone endpoints documentados e integrados para sincronizar citas y disparar notificaciones externas en tiempo real. |
| 4:30 - 5:00 | Operación, Monitoreo y Respaldos | Diagrama de arquitectura en la nube (Firebase Hosting, Firestore y Cloud Functions), consola de monitoreo de métricas, bitácoras de errores y programación de respaldos automáticos. | La operación corre en infraestructura cloud serverless con respaldos periódicos, monitoreo activo y logs de auditoría ante errores. |


