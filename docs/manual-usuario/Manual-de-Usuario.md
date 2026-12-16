# Manual de Usuario
## Plataforma de Monitoreo y Observabilidad de Infraestructura TI

**Herramienta:** PRTG Network Monitor  
**Referencia de estado:** captura compartida por el equipo el 15/12/2026.

## 1. Propósito
Esta guía explica cómo acceder a PRTG, reconocer los seis apartados, consultar sensores e interpretar estados. Los sensores pueden estar activos, pausados o temporalmente desactivados para una demostración o por depender de datos de la organización.

## 2. Acceso
1. Iniciar la máquina virtual que aloja PRTG, si está apagada.
2. Confirmar que Windows y PRTG estén iniciados.
3. Abrir un navegador desde un equipo autorizado.
4. Introducir la dirección vigente del servidor PRTG. Las IP utilizadas en etapas anteriores pueden haber cambiado.
5. Iniciar sesión con una cuenta autorizada.

No compartir usuarios, contraseñas, tokens ni enlaces que contengan información sensible.


> Nota sobre la IP:
> La IP 192.168.0.191 corresponde al entorno de pruebas en casa (red Tigo).
> En otro entorno, como la universidad, la IP va a cambiar porque es una IP privada asignada por DHCP.
> Para verificar la IP actual en otro entorno, en la máquina virtual abrir CMD y ejecutar: ipconfig
> Y usar la Dirección IPv4 que aparezca ahí para acceder a PRTG.

## 3. Organización del sistema
1. **SERVIDOR-WEB:** HTTP v2, Datos HTTP, Certificado SSL.
2. **BASE DE DATOS:** Microsoft SQL, MySQL, PostgreSQL, Oracle SQL.
3. **PROXMOX:** Salud del clúster.
4. **CORREO ELECTRÓNICO:** Ida y vuelta IMAP, SMTP, IMAP.
5. **CONECTIVIDAD Y RED:** Ping v2.
6. **RECURSOS Y RENDIMIENTO DE WINDOWS:** WMI CPU Load, WMI Memory v2.

## 4. Interpretación de estados
- **Verde:** el sensor aparece en estado correcto en ese momento.
- **Rojo:** PRTG presenta el sensor en estado de error. Antes de concluir que existe una falla técnica, revisar si fue desactivado intencionalmente para una demostración y consultar la nota del equipo.
- **Azul con símbolo de pausa:** el sensor está pausado y no realiza una comprobación activa normal.
- **«No hay canal»:** mensaje visible en Datos HTTP; revisar la configuración y los canales disponibles.

Un estado puede cambiar después de la captura. El color por sí solo no explica la causa.

## 5. Estados intencionales y preparación de demostración
- **SERVIDOR-WEB:** el equipo indica que HTTP v2 y Certificado SSL se mantienen desactivados intencionalmente para activarlos durante la demostración en clase. Al activarlos, comprobar que cambien a estado correcto y guardar evidencia. No afirmar que la demostración ya se realizó si todavía está pendiente.
- **BASE DE DATOS:** los cuatro sensores representan motores alternativos. Se seleccionará el que corresponda cuando la organización confirme su motor y facilite credenciales de prueba. Microsoft SQL, PostgreSQL y Oracle SQL aparecen pausados en la captura. MySQL aparece rojo; no ocultar ese estado ni describirlo como pausado hasta comprobarlo.
- **CORREO ELECTRÓNICO:** SMTP e IMAP aparecen verdes. Ida y vuelta IMAP está pausado porque el equipo todavía evalúa si lo conservará.

## 6. Consultar un sensor
1. Localizar el apartado correspondiente.
2. Seleccionar el sensor.
3. Leer el estado y el mensaje de PRTG.
4. Revisar los canales y valores disponibles.
5. Consultar el historial para observar el comportamiento durante un periodo.
6. Registrar fecha, hora, sensor y resultado cuando se realice una prueba.

## 7. Revisión por apartado
### SERVIDOR-WEB
Revisar HTTP v2, Datos HTTP y Certificado SSL. Para la demostración, activar HTTP v2 y Certificado SSL según el procedimiento autorizado del equipo y comprobar sus estados. Datos HTTP aparece pausado con «No hay canal».

### BASE DE DATOS
Microsoft SQL, PostgreSQL y Oracle SQL aparecen pausados; MySQL aparece rojo. No activar todos los motores. Confirmar cuál utiliza la organización y configurar únicamente la alternativa correspondiente con credenciales autorizadas.

### PROXMOX
Salud del clúster aparece pausado. No utilizarlo como evidencia de supervisión activa mientras siga así.

### CORREO ELECTRÓNICO
SMTP e IMAP aparecen verdes con 841 ms y 208 ms. Ida y vuelta IMAP aparece pausado. Los valores son lecturas puntuales.

### CONECTIVIDAD Y RED
Ping v2 aparece verde con 52 ms. Esto demuestra respuesta del destino configurado en ese instante, no supervisión de un firewall institucional.

### RECURSOS Y RENDIMIENTO DE WINDOWS
WMI CPU Load aparece verde con 9 % y WMI Memory v2 con 61 %. Son lecturas de rendimiento; no miden temperatura física.

## 8. Historial e informes
Abrir el sensor y localizar la vista de datos históricos. Seleccionar un periodo, revisar valores y cambios de estado y registrar qué sensores incluye cualquier informe exportado. No se adjunta evidencia de un informe exportado y revisado.

## 9. Telegram
La integración mediante Execute HTTP Action fue reportada como configurada. Verificar acción, plantilla y grupo destinatario. Una notificación se considera comprobada solo cuando se recibe efectivamente. Probar por separado fallo y recuperación. No publicar el token del bot.

## 10. Atención de incidencias
1. Abrir el sensor y leer el mensaje exacto.
2. Consultar si el estado es intencional (pausa o preparación de demo).
3. Confirmar disponibilidad del objetivo.
4. Revisar conectividad y parámetros.
5. Registrar la incidencia y la acción aplicada.
6. Confirmar el resultado después de la corrección o activación.

No cambiar credenciales, puertos, direcciones ni parámetros SNMP/API sin autorización.

## 11. Buenas prácticas
- No pausar ni eliminar sensores sin autorización.
- No publicar credenciales ni tokens.
- Registrar incidencias y resultados.
- Guardar evidencias con fecha y contexto.
- Diferenciar sensores activos, pausados, desactivados intencionalmente y con error.
- No presentar una lectura puntual como disponibilidad permanente.

## 12. Limitaciones conocidas
La captura muestra sensores verdes, rojos y pausados. Los estados intencionales deben confirmarse en la demostración y documentarse con evidencia posterior. Las direcciones y parámetros actuales deben verificarse en la instalación.
