# Registro de estado de sensores — 15/12/2026

## Fuente y alcance
Captura de PRTG compartida por el equipo el 15 de diciembre de 2026. Este registro transcribe lo visible y añade la explicación operativa comunicada por el equipo. No sustituye una exportación ni una prueba controlada.


> Nota sobre la IP:
> La IP 192.168.0.191 corresponde al entorno de pruebas en casa (red Tigo).
> En otro entorno, como la universidad, la IP va a cambiar porque es una IP privada asignada por DHCP.
> Para verificar la IP actual en otro entorno, en la máquina virtual abrir CMD y ejecutar: ipconfig
> Y usar la Dirección IPv4 que aparezca ahí para acceder a PRTG.

## Aclaración del equipo sobre los estados
El equipo comunica que determinados sensores se mantienen desactivados o pausados deliberadamente para la demostración en clase y para adaptar la solución a la infraestructura de la organización que la implemente:

- **SERVIDOR-WEB:** HTTP v2 y Certificado SSL aparecen rojos porque el compañero los mantiene desactivados por el momento. La intención es activarlos durante la demostración en vivo. Por tanto, no se deben presentar automáticamente como errores de configuración. La activación y comprobación en clase siguen pendientes hasta que se realicen y documenten.
- **BASE DE DATOS:** los sensores representan alternativas para distintos motores. Se mantendrán sin activar hasta que la organización confirme qué motor utiliza y facilite los datos de conexión autorizados. La captura muestra Microsoft SQL, PostgreSQL y Oracle SQL pausados, mientras que MySQL aparece rojo. Aunque el objetivo operativo comunicado es mantener las alternativas inactivas, el estado visual de MySQL en esta captura es rojo, no pausado. No cambiar esta observación ni afirmar que todos aparecen pausados.
- **CORREO ELECTRÓNICO:** Ida y vuelta IMAP se mantiene pausado porque el equipo aún no decidió si lo utilizará; se considera más complejo. SMTP e IMAP aparecen verdes y el equipo informa que están funcionando. Los valores visibles son lecturas puntuales; conviene conservar evidencia de una prueba funcional.
- **Otros sensores:** conservar el estado visible en la tabla. No atribuirles una causa intencional si el equipo no la ha indicado.

## Estado observado
| Apartado | Sensor | Estado visible | Valor/mensaje | Explicación |
|---|---|---|---|---|
| SERVIDOR-WEB | HTTP v2 | Rojo | Detalle no visible | Desactivado intencionalmente para activación en demo, según el equipo |
| SERVIDOR-WEB | Datos HTTP | Pausado | «No hay canal» | Pausado; revisar si se conservará y su configuración |
| SERVIDOR-WEB | Certificado SSL | Rojo | Detalle no visible | Desactivado intencionalmente para activación en demo, según el equipo |
| BASE DE DATOS | Microsoft SQL | Pausado | — | Alternativa pendiente de motor/credenciales |
| BASE DE DATOS | MySQL | Rojo | Detalle no visible | Alternativa no seleccionada; estado visual rojo en captura, investigar/confirmar pausa intencional |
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
- **Desactivado intencionalmente para demostración:** usar para HTTP v2 y Certificado SSL, de acuerdo con la explicación del equipo. La activación y demostración todavía deben registrarse cuando se realicen.
- **Pausado a la espera de seleccionar el motor y recibir credenciales de la organización:** usar para Microsoft SQL, PostgreSQL y Oracle SQL.
- **MySQL:** no ocultar que aparece rojo en la captura. Registrar la intención del equipo de no dejar activa una conexión hasta definir el motor y confirmar si se pausará o se mantendrá desactivado.
- **Pausado en evaluación:** Ida y vuelta IMAP.
- **Verde en la captura:** SMTP, IMAP, Ping v2, WMI CPU Load y WMI Memory v2. Son estados puntuales; no equivalen a una prueba de alertas.

## Conclusiones
1. La captura muestra cinco sensores verdes, tres rojos y seis pausados (14 sensores en total).
2. El equipo explica que HTTP v2 y Certificado SSL se desactivaron deliberadamente para activarlos durante la demostración.
3. Los motores SQL son alternativas de integración dependientes del motor que utilice la organización. En la captura, MySQL aparece rojo y las otras tres opciones pausadas.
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

## Evidencia
La captura original fue compartida en la conversación. Debe incorporarse al directorio `evidencias/` cuando el equipo decida versionarla en el repositorio.
