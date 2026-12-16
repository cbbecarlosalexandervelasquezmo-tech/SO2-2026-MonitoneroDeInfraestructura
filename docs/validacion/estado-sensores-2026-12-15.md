# Registro de estado de sensores — 15/12/2026

## Fuente
Captura de PRTG compartida por el equipo el 15 de diciembre de 2026. Este registro transcribe lo visible; no sustituye una exportación ni una prueba controlada.

## Estado observado
| Apartado | Sensor | Estado | Valor/mensaje |
|---|---|---|---|
| SERVIDOR-WEB | HTTP v2 | Rojo | Detalle no visible |
| SERVIDOR-WEB | Datos HTTP | Pausado | «No hay canal» |
| SERVIDOR-WEB | Certificado SSL | Rojo | Detalle no visible |
| BASE DE DATOS | Microsoft SQL | Pausado | — |
| BASE DE DATOS | MySQL | Rojo | Detalle no visible |
| BASE DE DATOS | PostgreSQL | Pausado | — |
| BASE DE DATOS | Oracle SQL | Pausado | — |
| PROXMOX | Salud del clúster | Pausado | — |
| CORREO ELECTRÓNICO | Ida y vuelta IMAP | Pausado | — |
| CORREO ELECTRÓNICO | SMTP | Verde | 841 ms |
| CORREO ELECTRÓNICO | IMAP | Verde | 208 ms |
| CONECTIVIDAD Y RED | Ping v2 | Verde | 52 ms |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI CPU Load | Verde | 9 % |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI Memory v2 | Verde | 61 % |

## Interpretación
Verde: estado correcto en el instante de la captura. Rojo: requiere diagnóstico. Azul con símbolo de pausa: sensor pausado. Datos HTTP muestra además «No hay canal». Los tiempos y porcentajes son lecturas puntuales, no promedios ni umbrales.

## Conclusiones limitadas
1. SMTP, IMAP, Ping v2 y los dos sensores WMI visibles aparecían verdes.
2. HTTP v2, Certificado SSL y MySQL requieren diagnóstico.
3. Datos HTTP, Microsoft SQL, PostgreSQL, Oracle SQL, Salud del clúster e Ida y vuelta IMAP aparecían pausados.
4. No se puede concluir que los seis apartados estén funcionando.
5. La imagen no confirma destinos, configuración interna ni datos históricos.

## Pruebas pendientes
- Abrir sensores rojos y registrar mensajes completos.
- Revisar «No hay canal» en Datos HTTP.
- Confirmar motor y conexión real de base de datos.
- Validar API de Proxmox.
- Probar Ida y vuelta IMAP.
- Confirmar destino de Ping v2.
- Revisar canales e historial WMI.
- Probar fallo y recuperación de Telegram y conservar evidencia.

## Evidencia
La captura original fue compartida en la conversación. Debe incorporarse al directorio de evidencias cuando el equipo decida versionarla en el repositorio.
