# Manual de Usuario
## Plataforma de Monitoreo y Observabilidad de Infraestructura TI

**Herramienta:** PRTG Network Monitor  
**Referencia:** captura compartida por el equipo el 15/12/2026.

## 1. Propósito
Esta guía explica cómo consultar PRTG, reconocer los seis apartados, interpretar estados y revisar sensores. Describe la organización visible en la captura de referencia; no certifica que todos los sensores estén operativos actualmente.

## 2. Acceso
1. Iniciar la máquina virtual que aloja PRTG, si está apagada.
2. Confirmar que Windows y PRTG estén iniciados.
3. Abrir un navegador desde un equipo autorizado.
4. Introducir la dirección vigente del servidor PRTG. Las IP utilizadas en etapas anteriores pueden haber cambiado.
5. Iniciar sesión con una cuenta autorizada.

No compartir usuarios, contraseñas, tokens ni enlaces que contengan información sensible.

## 3. Organización del sistema
1. **SERVIDOR-WEB:** HTTP v2, Datos HTTP, Certificado SSL.
2. **BASE DE DATOS:** Microsoft SQL, MySQL, PostgreSQL, Oracle SQL.
3. **PROXMOX:** Salud del clúster.
4. **CORREO ELECTRÓNICO:** Ida y vuelta IMAP, SMTP, IMAP.
5. **CONECTIVIDAD Y RED:** Ping v2.
6. **RECURSOS Y RENDIMIENTO DE WINDOWS:** WMI CPU Load, WMI Memory v2.

Estos son los nombres vigentes que deben conservarse en la documentación.

## 4. Interpretación de estados
- **Verde:** el sensor aparece correcto en el momento de la captura.
- **Rojo:** el sensor presenta una incidencia; abrirlo y leer el mensaje.
- **Azul con símbolo de pausa:** el sensor aparece pausado y no representa una comprobación activa.
- **«No hay canal»:** mensaje visible en Datos HTTP; requiere revisar su configuración y canales.

El estado puede cambiar después de la captura.

## 5. Consultar un sensor
1. Localizar el apartado correspondiente.
2. Seleccionar el sensor.
3. Leer el estado y el mensaje de PRTG.
4. Revisar los canales y valores disponibles.
5. Consultar el historial para observar el comportamiento durante un periodo.
6. Registrar fecha, hora, sensor y resultado cuando se realice una prueba.

Un sensor verde no demuestra por sí solo que todo el servicio esté validado; primero hay que conocer qué comprueba.

## 6. Revisión por apartado
### SERVIDOR-WEB
Revisar HTTP v2, Datos HTTP y Certificado SSL. La captura muestra HTTP v2 y Certificado SSL en rojo; Datos HTTP pausado con «No hay canal».

### BASE DE DATOS
Microsoft SQL, PostgreSQL y Oracle SQL aparecen pausados; MySQL aparece rojo. Confirmar cuál es el motor real antes de modificar conexiones. No asumir que los cuatro motores están instalados.

### PROXMOX
Salud del clúster aparece pausado. No utilizarlo como evidencia de supervisión activa mientras siga así.

### CORREO ELECTRÓNICO
SMTP e IMAP aparecen verdes con 841 ms y 208 ms. Ida y vuelta IMAP aparece pausado. Los valores son lecturas puntuales.

### CONECTIVIDAD Y RED
Ping v2 aparece verde con 52 ms. Esto demuestra respuesta del destino configurado en ese instante, no supervisión de un firewall institucional.

### RECURSOS Y RENDIMIENTO DE WINDOWS
WMI CPU Load aparece verde con 9 % y WMI Memory v2 con 61 %. Son valores puntuales, no promedios.

## 7. Historial e informes
Abrir el sensor y localizar la vista de datos históricos. Seleccionar un periodo, revisar valores y cambios de estado y registrar qué sensores incluye cualquier informe exportado.

No se adjunta un informe exportado porque no se ha proporcionado evidencia de uno generado y revisado.

## 8. Telegram
La integración mediante Execute HTTP Action fue reportada como configurada. Antes de depender de ella, verificar acción, plantilla y grupo destinatario. Una notificación solo se considera probada cuando se recibe efectivamente. La recuperación debe probarse por separado. No publicar el token del bot.

## 9. Atención de incidencias
1. Abrir el sensor rojo.
2. Leer el mensaje exacto.
3. Confirmar que el objetivo está disponible.
4. Revisar conectividad y parámetros.
5. Registrar la incidencia y la acción aplicada.
6. Confirmar el resultado después de la corrección.

No cambiar credenciales, puertos, direcciones ni parámetros SNMP/API sin autorización.

## 10. Buenas prácticas
- No pausar ni eliminar sensores sin autorización.
- No publicar credenciales ni tokens.
- Registrar incidencias y resultados.
- Guardar evidencias con fecha y contexto.
- Diferenciar sensores activos, pausados y con error.
- No presentar una lectura puntual como disponibilidad permanente.

## 11. Limitaciones conocidas
La captura muestra sensores verdes, rojos y pausados. Las direcciones y parámetros actuales deben confirmarse en la instalación. Actualizar este manual cuando cambien la interfaz, los sensores o los procedimientos reales.
