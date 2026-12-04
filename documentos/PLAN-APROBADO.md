# Plan de auditoría aprobado (extracto)

**Encargo:** Auditoría de la seguridad del canal digital de la Clínica Santa Lucía S.A.C.
**Aprobado por:** Gerencia General, el 03/11/2026.
**Trabajo de campo:** del 10/11/2026 al 14/11/2026.
**Destinatario del informe:** Directorio de la Clínica Santa Lucía S.A.C.

## 1. Objetivos

**Objetivo general.** Determinar si el canal digital de la Clínica Santa Lucía S.A.C. protege la confidencialidad de los datos de salud de sus pacientes conforme a OWASP ASVS 4.0.3 nivel 2, la NTP-ISO/IEC 27001:2022 y la Ley 29733.

**OE1.** Determinar si el inventario de activos expuestos y de sus componentes está completo y si cada componente tiene una versión con soporte y sin vulnerabilidades críticas conocidas (NTP-ISO/IEC 27001:2022, controles A.5.9, A.8.8 y A.8.31).

**OE2.** Evaluar si la autenticación y la autorización del servicio de resultados y del panel de administración impiden el acceso de una persona a información que no le corresponde (ASVS 4.0.3 V2 y V4; NTP-ISO/IEC 27001:2022, controles A.5.17, A.8.3 y A.8.5).

**OE3.** Verificar si los datos personales y de salud se transmiten y almacenan con medidas proporcionales a su carácter sensible (Ley 29733, artículo 16; NTP-ISO/IEC 27001:2022, controles A.8.13 y A.8.24).

## 2. Alcance

**Incluye.** El portal institucional, con sus servicios de reserva de citas (3 850 citas al mes), resultados de laboratorio (12 400 pacientes con cuenta) y panel de administración; el entorno de pruebas; la API de citas, y los respaldos del portal.

**Periodo auditado.** Del 01/01/2026 al 30/09/2026.

**Exclusiones.** El sistema de laboratorio como aplicación interna, la red interna de la clínica y la infraestructura propia de WebSur S.A.C. Del sistema de laboratorio solo se revisa su integración con el portal.

## 3. Programa de trabajo

| Código | Procedimiento | Criterio | Definición de excepción | Objetivo |
|---|---|---|---|---|
| P-01 | Reejecutar el escenario del incidente del 08/09/2026 con dos cuentas de prueba y analizar el 100 % de los accesos al servicio de resultados del periodo | WSTG-ATHZ-04; ASVS 4.0.3 V4.2.1; A.8.3; Ley 29733, art. 16 | Todo acceso en el que la sesión no pertenece al titular de la orden consultada | OE2 |
| P-02 | Analizar el 100 % de las cuentas de pacientes: contraseña inicial y bloqueo por intentos fallidos | WSTG-ATHN-03 y ATHN-07; ASVS 4.0.3 V2.1.1 y V2.2.1; A.5.17 | Cuenta que conserva la contraseña inicial; cuenta con 10 o más intentos fallidos seguidos sin bloqueo | OE2 |
| P-03 | Verificar el cifrado del canal y analizar el 100 % de las solicitudes de cita de agosto de 2026 en el registro del servidor | WSTG-CRYP-01 y CRYP-03; ASVS 4.0.3 V8.3.1 y V9.1.1; A.8.24; Ley 29733, art. 16 | Solicitud que transmite un dato personal o de salud en la dirección web o sin cifrar | OE3 |
| P-04 | Inspeccionar el entorno de pruebas: origen de los datos, enmascaramiento y acceso | WSTG-CONF-02; ASVS 4.0.3 V14.1; A.8.31 y A.8.33 | Datos reales de pacientes fuera de producción, o entorno accesible sin autenticación | OE1 |
| P-05 | Inspeccionar el 100 % de los respaldos del portal y de las cuentas del panel de administración | WSTG-CONF-04 y CONF-05; ASVS 4.0.3 V2.8 y V12.5.1; A.8.13, A.8.2 y A.5.18 | Respaldo en la raíz web o sin cifrar; cuenta de administración sin doble factor, genérica o de una persona cesada | OE2 y OE3 |
| P-06 | Contrastar el 100 % de los componentes instalados con la referencia de vulnerabilidades conocidas y de fin de soporte | WSTG-CONF-01; ASVS 4.0.3 V14.2.1; A.8.8 | Componente sin soporte o con una vulnerabilidad conocida corregida en una versión posterior | OE1 |
| P-07 | Probar la autorización de la API de citas | WSTG-ATHZ-02; ASVS 4.0.3 V4.1.1; A.8.3 | Endpoint que entrega datos de pacientes sin token válido | OE2 |
