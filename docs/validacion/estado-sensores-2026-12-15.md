# Registro de estado de sensores — 15 y 16/12/2026

## Fuente y alcance
Captura de PRTG compartida por el equipo el 15 de diciembre de 2026 y seis evidencias disponibles, incluidas tres capturas nuevas incorporadas el 16 de diciembre de 2026. Este registro transcribe lo visible y añade la explicación operativa comunicada por el equipo. No sustituye una exportación ni una prueba controlada.

Las evidencias del 16/12/2026 se describen por separado de la captura del 15/12/2026 para no mezclar lecturas de momentos distintos.


> Nota sobre la IP:
> La IP 192.168.0.191 corresponde al entorno de pruebas en casa (red Tigo).
> En otro entorno, como la universidad, la IP va a cambiar porque es una IP privada asignada por DHCP.
> Para verificar la IP actual en otro entorno, en la máquina virtual abrir CMD y ejecutar: ipconfig
> Y usar la Dirección IPv4 que aparezca ahí para acceder a PRTG.

## Aclaración del equipo sobre los estados
El equipo comunica que determinados sensores se mantienen desactivados o pausados deliberadamente para la demostración en clase y para adaptar la solución a la infraestructura de la organización que la implemente:

- **SERVIDOR-WEB:** HTTP v2 y Certificado SSL aparecen rojos porque el compañero los mantiene desactivados por el momento. La intención es activarlos durante la demostración en vivo. Por tanto, no se deben presentar automáticamente como errores de configuración. La activación y comprobación en clase siguen pendientes hasta que se realicen y documenten.
- **BASE DE DATOS:** los sensores de los distintos motores se mantienen fuera de operación intencionalmente para la demostración, porque todavía falta confirmar qué motor se utilizará y disponer de las credenciales necesarias para realizar una conexión autorizada. En la captura, MySQL aparece rojo, mientras que Microsoft SQL, PostgreSQL y Oracle SQL aparecen pausados. Esta diferencia visual se conserva en el registro, pero la intención comunicada por el responsable es no activar los sensores de base de datos hasta seleccionar el motor y contar con credenciales. Estos estados corresponden a la preparación de la demo y a dependencias pendientes; no deben presentarse como fallos de la plataforma ni como evidencia de una conexión exitosa.
- **CORREO ELECTRÓNICO:** Ida y vuelta IMAP se mantiene pausado porque el equipo aún no decidió si lo utilizará; se considera más complejo. SMTP e IMAP aparecen verdes y el equipo informa que están funcionando. Los valores visibles son lecturas puntuales; conviene conservar evidencia de una prueba funcional.
- **Otros sensores:** conservar el estado visible en la tabla. No atribuirles una causa intencional si el equipo no la ha indicado.

## Estado observado
| Apartado | Sensor | Estado visible | Valor/mensaje | Explicación |
|---|---|---|---|---|
| SERVIDOR-WEB | HTTP v2 | Rojo | Detalle no visible | Desactivado intencionalmente para activación en demo, según el equipo |
| SERVIDOR-WEB | Datos HTTP | Pausado | «No hay canal» | Pausado; revisar si se conservará y su configuración |
| SERVIDOR-WEB | Certificado SSL | Rojo | Detalle no visible | Desactivado intencionalmente para activación en demo, según el equipo |
| BASE DE DATOS | Microsoft SQL | Pausado | — | Alternativa pendiente de motor/credenciales |
| BASE DE DATOS | MySQL | Rojo | Detalle no visible | Sensor de BD mantenido fuera de operación intencionalmente para demo; falta seleccionar motor y disponer de credenciales. El estado visual observado sigue siendo rojo |
| BASE DE DATOS | PostgreSQL | Pausado | — | Alternativa pendiente de motor/credenciales |
| BASE DE DATOS | Oracle SQL | Pausado | — | Alternativa pendiente de motor/credenciales |
| PROXMOX | Salud del clúster | Pausado | — | Pausado; integración por validar |
| CORREO ELECTRÓNICO | Ida y vuelta IMAP | Pausado | — | En evaluación; equipo no decidió si conservarlo |
| CORREO ELECTRÓNICO | SMTP | Verde | 841 ms | Equipo informa funcionamiento; lectura puntual |
| CORREO ELECTRÓNICO | IMAP | Verde | 208 ms | Equipo informa funcionamiento; lectura puntual |
| CONECTIVIDAD Y RED | Ping v2 | Verde | 52 ms | Respuesta del destino configurado en ese instante |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI CPU Load | Verde | 9 % | Lectura puntual de uso de CPU |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI Memory v2 | Verde | 61 % | Lectura puntual de memoria |

## Cómo presentar estos estados
- **SERVIDOR-WEB:** HTTP v2 y Certificado SSL aparecen rojos y se mantienen sin activar intencionalmente para utilizarlos durante la demostración. La activación y sus resultados deben registrarse cuando se realicen.
- **BASE DE DATOS:** los cuatro sensores de motores se mantienen fuera de operación intencionalmente para la demostración, porque todavía falta elegir el motor que corresponde y disponer de credenciales para una conexión autorizada. En la captura, MySQL aparece rojo y Microsoft SQL, PostgreSQL y Oracle SQL aparecen pausados. Debe conservarse esa diferencia visual al describir la captura. La falta de credenciales y la selección pendiente del motor explican por qué no se habilitan; estos estados no son fallos de la plataforma ni demuestran que la base de datos esté conectada.
- **Pausado en evaluación:** Ida y vuelta IMAP.
- **Verde en la captura:** SMTP, IMAP, Ping v2, WMI CPU Load y WMI Memory v2. Son estados puntuales; no equivalen a una prueba de alertas.

## Conclusiones
1. La captura muestra cinco sensores verdes, tres rojos y seis pausados (14 sensores en total).
2. El equipo explica que HTTP v2 y Certificado SSL se desactivaron deliberadamente para activarlos durante la demostración.
3. Los sensores de BASE DE DATOS se mantienen fuera de operación intencionalmente para la demostración, debido a que aún falta elegir el motor y disponer de credenciales. En la captura, MySQL aparece rojo y las otras tres alternativas pausadas; estos estados no son fallos de la plataforma ni validan una conexión.
4. SMTP e IMAP aparecen verdes; Ida y vuelta IMAP está pausado.
5. Ping v2 y los sensores WMI aparecen verdes, pero no se muestra una prueba de fallo ni de notificación.
6. La captura no permite certificar por sí sola el funcionamiento completo de los seis apartados.

## Pruebas y evidencias
| Prueba | Resultado disponible | Evidencia / siguiente paso |
|---|---|---|
| Activación de HTTP v2 y Certificado SSL en clase | Pendiente de demostración | Guardar captura antes/después y lectura del sensor |
| Selección/conexión del motor real de BD | Pendiente de decisión organizacional | Confirmar motor, endpoint y credenciales de prueba por canal seguro |
| SMTP e IMAP | Verdes en captura; equipo reporta funcionamiento | Guardar prueba funcional y captura con fecha |
| Ida y vuelta IMAP | No probada; pausada | Decidir si se conserva y ejecutar prueba si aplica |
| Ping v2 | Verde, 52 ms | Confirmar destino; realizar prueba de conectividad autorizada y registrar alerta/recuperación |
| WMI CPU y memoria | Verdes, 9 % y 61 % | Guardar historial; probar umbral de alerta en entorno controlado |
| Telegram fallo/recuperación | No consta evidencia adjunta de recepción controlada | Probar ambos eventos y conservar capturas |

## Nota sobre rendimiento y temperatura
WMI CPU Load y WMI Memory v2 supervisan uso de CPU y memoria. No son sensores de temperatura física. Pueden utilizarse para demostrar alertas de rendimiento o saturación, pero no deben describirse como medición de temperatura.

## Limitaciones
Los valores son lecturas puntuales, no promedios ni resultados de pruebas de estrés. La captura no muestra destinos, parámetros, umbrales ni mensajes completos. No se debe afirmar que una alerta se recibió sin evidencia de recepción.

## Evidencias disponibles y nuevas capturas del 16/12/2026

### Evidencias anteriores conservadas
- [Evidencia de acceso a PRTG](../../evidencias/evidencia-acceso-prtg.png).
- [Evidencia de CPU y memoria en verde](../../evidencias/evidencia-cpu-memoria-verde.png): los sensores CPU y Memoria corresponden a `127.0.0.1`, el propio equipo local supervisado.
- [Evidencia de Ping en verde](../../evidencias/evidencia-ping-verde.png): Ping v2 consulta `8.8.8.8` y registra **43 ms**.

### Tres capturas nuevas incorporadas el 16/12/2026
- [Captura general de los seis apartados y sus sensores](../../evidencias/evidencia-seis-apartados.png): permite observar los seis apartados de PRTG y los sensores incluidos en cada uno.
- [Captura del login con contraseña tapada](../../evidencias/evidencia-panel-principal.png): muestra el formulario de inicio de sesión con la contraseña oculta. La contraseña se tapa por seguridad; no se suben credenciales al repositorio.
- [Captura de la pantalla principal después de iniciar sesión](../../evidencias/evidencia-panel-principal2.png): muestra la pantalla principal de PRTG después de iniciar sesión y demuestra el acceso autenticado.

Las tres capturas nuevas complementan las evidencias anteriores y el registro del 15/12/2026. No sustituyen ni alteran los valores históricos de la tabla de estado observado.
