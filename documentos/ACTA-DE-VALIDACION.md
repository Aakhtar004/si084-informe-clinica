# Acta de la reunión de validación de hallazgos

**Fecha:** 25/11/2026, de 10:00 a 11:40.
**Lugar:** Sala de Gerencia de la Clínica Santa Lucía S.A.C., Tacna.
**Asistentes:** Gerente General y jefa de Sistemas de la clínica; Jefe de Proyectos de WebSur S.A.C.; comisión auditora.

La comisión presentó las observaciones preliminares de los procedimientos P-01 a P-06. Los asistentes expresaron lo siguiente.

**Sobre el acceso a resultados ajenos (P-01).** El Jefe de Proyectos de WebSur S.A.C. sostuvo que el incidente del 08/09/2026 fue un error puntual de la memoria caché del servidor y que el servicio no permite consultar órdenes ajenas. No presentó registros ni configuración que lo respalden. La Gerencia General acepta la observación y se compromete a que el servicio verifique la titularidad de cada orden en un plazo de 30 días. También encarga a la jefa de Sistemas notificar a los pacientes afectados.

**Sobre las contraseñas de los pacientes (P-02).** La Gerencia General acepta la observación. La jefa de Sistemas propone exigir el cambio de la contraseña inicial en el primer ingreso y el bloqueo temporal tras cinco intentos fallidos, en 60 días.

**Sobre el canal sin cifrar (P-03).** La Gerencia General acepta la observación. WebSur S.A.C. se compromete a instalar un certificado TLS y a cambiar el formulario de citas al método `POST` en 30 días.

**Sobre el entorno de pruebas (P-04).** WebSur S.A.C. apagó el entorno de pruebas el 21/11/2026 y eliminó la copia de la base de producción. Entregó el acta de borrado firmada por su Jefe de Proyectos y la jefa de Sistemas, que la comisión verificó.

**Sobre los respaldos y el panel de administración (P-05).** La Gerencia General acepta retirar los respaldos de la raíz web en 7 días y dar de baja la cuenta de la persona cesada de inmediato. Sobre el doble factor, la Gerencia General declara que no tiene presupuesto en 2026 y que lo implementará en el primer trimestre de 2027. Hasta entonces, la Gerencia General asume el riesgo de un panel de administración sin doble factor.

**Sobre los componentes desactualizados (P-06).** WebSur S.A.C. se compromete a actualizar WordPress, sus complementos, PHP y nginx a versiones con soporte en 15 días.

## Asuntos que limitan el trabajo de la comisión

1. **Registros del servicio de resultados.** WebSur S.A.C. entregó los registros del 01/04/2026 al 30/09/2026. Los de enero a marzo de 2026 no existen, porque el servidor los conserva solo 180 días.
2. **API de citas (P-07).** WebSur S.A.C. apagó la API de citas el 05/11/2026, antes del trabajo de campo, y no conservó su configuración ni sus registros. El procedimiento P-07 no pudo ejecutarse.

Firman los asistentes.
