# Examen práctico SI-084 Unidad III

Estudiante: Ahmed Hasan Akhtar Oviedo, código 2022074261.

Entrega: `SI084-EXPRAC-U3-AkhtarAhmed.docx` y su PDF. Los seis papeles de trabajo, tres hallazgos completos, resumen de siete hallazgos, asuntos del informe, conclusiones y cadena de custodia están en el documento del examen.

## Evidencia y reproducción

Las pruebas P-01 a P-06 se ejecutaron el 04/12/2026 desde esta raíz, en Git Bash para Windows, contra la réplica Docker autorizada. Ambos contenedores estuvieron saludables. Solo se consultaron las órdenes de prueba 20412 y 20413; no se enviaron formularios ni se descargaron respaldos por HTTP. El intento HTTPS 8443 fue el expresamente indicado en el recuadro P-03; el código 000 no representó una respuesta HTTP.

Los archivos `evidencias/P01_resultados.txt` a `P06_componentes.txt` contienen las salidas reales. Se sellaron el 04/12/2026 a las 17:52, America/Lima (UTC-05:00). Desde esta raíz se verifica su integridad con:

```bash
sha256sum -c evidencias/SHA256SUMS.txt
```

`SELLADO.txt` conserva la salida del comando de fecha. No se modificaron los seis TXT después del sellado. Algunas letras de las etiquetas emitidas por curl nativo de Windows se codificaron según la consola; se conservaron sus bytes originales.

`.gitattributes` desactiva la conversión automática de saltos de línea para conservar esos mismos bytes en GitHub. Se compararon los blobs preparados en el índice contra los archivos locales, sin diferencias.

Un primer intento tuvo problemas de codificación al pasar los bloques desde PowerShell y una línea narrativa fue interpretada como comando tras P-05. Antes del sellado se conservaron sus seis archivos fuera de esta raíz, en `EXU3_AHAO/diagnosticos/intento01`, y se repitieron los seis procedimientos pasando los bloques UTF-8 a Git Bash. La repetición incluyó correctamente la descripción de contraseña inicial. Un intento inicial de sellado afectado por comillas también quedó conservado fuera de esta raíz; el sellado definitivo verificó los seis archivos con resultado OK.

La extracción original tenía una carpeta adicional del mismo nombre. Se trasladó su contenido un nivel arriba, sin colisiones, para establecer esta carpeta como raíz; infraestructura y Compose conservaron su contenido original. La carpeta interna vacía no forma parte de Git.

## Referencias y límites

Se consultó el repositorio del curso `https://github.com/OscarJimenezFlores/Auditoria`, commit `6318eb4eb239701e50075059fcd301f961915c68`:

- `SEMANA-13/3-TALLER.md`, pasos B y C: plantillas de papel de trabajo y hallazgo.
- `MODELO-INFORME-DE-AUDITORIA.md`: estructura y límites del informe.
- OWASP WSTG v4.2: https://owasp.org/www-project-web-security-testing-guide/v42/ (en particular WSTG-ATHZ-04 y WSTG-CRYP-03).

Prevalecieron la autorización, el plan y el formato del examen. Los códigos ASVS y NTP citados en el Word proceden del plan aprobado. No se emitió una opinión legal ni se atribuyeron multas. No se ejecutó P-07, por la limitación documentada en el acta. Tampoco se probó la aplicación interna del laboratorio, excluida del alcance.

La réplica representó el estado al 10/11/2026; la ejecución del examen no ocurrió en las fechas históricas de campo. Se distinguieron la corrección posterior del entorno de pruebas, el riesgo de MFA aceptado y las demás acciones todavía comprometidas.

## Publicación

Se verificó por API autenticada la cuenta Aakhtar004, repositorio público vacío, rama predeterminada main y permisos de escritura y administración. La inspección previa no detectó tokens, claves privadas ni contraseñas operativas; los archivos de respaldo de infraestructura son marcadores del examen. Los logs contienen IP y campos parcialmente ocultos: el estudiante confirmó expresamente que los datos del caso estaban autorizados para publicación íntegra. Las sesiones PRUEBA-A/B son las cuentas autorizadas de la réplica.

El ZIP original, el prompt, la copia original del Word, las referencias descargadas y los diagnósticos externos no se incluyeron en este repositorio. Se incluyó íntegro el contenido exigido del paquete, sin excluir datos ni infraestructura.

La revisión profesional y la subida del PDF al aula virtual corresponden al estudiante.

El estudiante exportó manualmente el PDF desde Word durante esta sesión. Se revisaron sus 17 páginas renderizadas, los límites de página, los recuentos principales, los seis hashes de custodia y el vínculo de la carátula. La réplica se apagó con `docker compose down`, sin eliminar volúmenes ni otros servicios.
