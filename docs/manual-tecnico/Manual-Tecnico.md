# Manual Técnico
## Plataforma de Monitoreo y Observabilidad de Infraestructura TI

**Herramienta principal:** PRTG Network Monitor  
**Referencia del estado de sensores:** captura compartida el 15/12/2026.

## 1. Objetivo y alcance
Este documento describe la arquitectura conocida, el entorno de virtualización, los seis apartados y los criterios de administración. La documentación refleja datos históricos y una captura puntual; los sensores pausados o con error no se consideran validados satisfactoriamente.

## 2. Arquitectura lógica
```mermaid
flowchart TB
    VMware["VMware Workstation"] --> VM["VM PRTG-SERVER / Windows 11"]
    VM --> PRTG["PRTG Network Monitor"]
    PRTG --> WEB["1. SERVIDOR-WEB"]
    PRTG --> DB["2. BASE DE DATOS"]
    PRTG --> PROX["3. PROXMOX"]
    PRTG --> MAIL["4. CORREO ELECTRÓNICO"]
    PRTG --> NET["5. CONECTIVIDAD Y RED"]
    PRTG --> WIN["6. RECURSOS Y RENDIMIENTO DE WINDOWS"]
    PRTG --> HIST["Estados e historial"]
    PRTG --> TG["Notificaciones Telegram"]
```
El diagrama representa la organización lógica, no confirma que todos los objetivos estén conectados o activos.

## 3. Entorno histórico
| Parámetro | Dato registrado | Observación |
|---|---|---|
| VM | PRTG-SERVER | Nombre histórico |
| Hipervisor | VMware Workstation | Se mencionó versión 17 |
| Sistema | Windows 11 | Instalado históricamente |
| Disco | 80 GB | Reportado |
| CPU | 2 vCPU | Un informe histórico |
| RAM | 6 GB | Un informe histórico |
| Adaptador | Intel 82574L | Reportado |
| VMware Tools | Instalado | Reportado |
| PRTG | 26.3.124.1727 | Versión histórica, verificar |

CPU y RAM deben confirmarse en la VM vigente.

## 4. Direccionamiento histórico
Se mencionaron las IP 192.168.0.191, 192.168.40.6 y 192.168.88.162 para la VM PRTG en distintas etapas; 192.168.0.1 como gateway anterior; 8.8.8.8 como destino de Ping v2; y 186.121.246.156 como dirección probada con error. Ninguna IP debe considerarse actual sin comprobarla. No se confirmó que 186.121.246.156 fuera el firewall institucional.

## 5. Estado observado en la captura
| Apartado | Sensor | Estado visible | Valor o mensaje |
|---|---|---|---|
| SERVIDOR-WEB | HTTP v2 | Rojo | Error, detalle no visible |
| SERVIDOR-WEB | Datos HTTP | Pausado | «No hay canal» |
| SERVIDOR-WEB | Certificado SSL | Rojo | Error, detalle no visible |
| BASE DE DATOS | Microsoft SQL | Pausado | — |
| BASE DE DATOS | MySQL | Rojo | Error, detalle no visible |
| BASE DE DATOS | PostgreSQL | Pausado | — |
| BASE DE DATOS | Oracle SQL | Pausado | — |
| PROXMOX | Salud del clúster | Pausado | — |
| CORREO ELECTRÓNICO | Ida y vuelta IMAP | Pausado | — |
| CORREO ELECTRÓNICO | SMTP | Verde | 841 ms |
| CORREO ELECTRÓNICO | IMAP | Verde | 208 ms |
| CONECTIVIDAD Y RED | Ping v2 | Verde | 52 ms |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI CPU Load | Verde | 9 % |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI Memory v2 | Verde | 61 % |

Verde indica estado correcto en el instante de la captura; rojo requiere diagnóstico; azul con pausa indica sensor pausado. Los valores son lecturas puntuales.

## 6. Descripción técnica de los seis apartados

### 6.1 SERVIDOR-WEB
Sensores: HTTP v2, Datos HTTP y Certificado SSL.
- HTTP v2 comprueba la respuesta HTTP del objetivo configurado.
- Datos HTTP es un sensor HTTP adicional; aparece pausado y con «No hay canal».
- Certificado SSL supervisa información del certificado del objetivo.
El objetivo histórico fue aula-virtual.unifranz.edu.bo. La captura no muestra URL ni parámetros. HTTP v2 y Certificado SSL aparecen rojos; la causa exacta requiere abrir cada sensor y leer su mensaje.

### 6.2 BASE DE DATOS
Sensores: Microsoft SQL, MySQL, PostgreSQL y Oracle SQL. Cada uno corresponde a un motor diferente. La conexión requiere identificar motor, dirección, puerto, instancia/base, usuario, contraseña y permisos. En la captura MySQL aparece rojo y los otros tres sensores pausados. No se confirmó el motor real ni una conexión exitosa. El equipo indicó que la información PostgreSQL del repositorio antiguo era incorrecta. No almacenar secretos en GitHub.

### 6.3 PROXMOX
Sensor visible: Salud del clúster, pausado. Históricamente se mencionó Proxmox VE 9.2.2 en HP Z820, Debian 13, IP 192.168.50.175 y puerto 8006; también Alpine 192.168.50.158. Esos datos describen un laboratorio anterior y no demuestran conexión vigente con PRTG. Validar dirección actual, conectividad, API y token/permisos.

### 6.4 CORREO ELECTRÓNICO
Sensores: Ida y vuelta IMAP, SMTP e IMAP. SMTP e IMAP aparecen verdes con 841 ms y 208 ms; Ida y vuelta IMAP aparece pausado. Confirmar servidor, cuenta de prueba, puertos, cifrado y autenticación. Los sensores individuales no demuestran por sí solos una prueba completa de envío y recepción.

### 6.5 CONECTIVIDAD Y RED
Sensor visible: Ping v2, verde con 52 ms. Históricamente se utilizó 8.8.8.8 como destino. El resultado solo acredita respuesta de ese destino en el instante de la prueba. En una etapa anterior se agregaron sensores SNMP Traffic, System Uptime, CPU Load y Memory, pero quedaron pendientes o con error por falta de dispositivo y parámetros SNMP confirmados; no aparecen en la captura final.

### 6.6 RECURSOS Y RENDIMIENTO DE WINDOWS
Sensores visibles: WMI CPU Load y WMI Memory v2, verdes con 9 % y 61 %. Históricamente también se mencionaron WMI Free Disk Space (Multi Disk), WMI Network Card v2 y Ping v2, pero no aparecen en la captura final y deben verificarse antes de declararlos vigentes. Se reportaron umbrales históricos CPU/RAM: advertencia 80 %, error 90 %; disco libre: advertencia menor a 20 %, error menor a 10 %. Confirmar en PRTG.

## 7. Protocolos y dependencias
| Tecnología | Uso | Dependencia |
|---|---|---|
| HTTP/HTTPS | Disponibilidad web | URL, conectividad y respuesta |
| SSL/TLS | Certificado web | Hostname y certificado accesible |
| WMI | Recursos Windows | Permisos y configuración remota |
| ICMP | Ping | Respuesta ICMP del destino |
| SMTP | Correo saliente | Servidor, puerto y autenticación |
| IMAP | Acceso a buzón | Servidor, puerto, cifrado y cuenta |
| API Proxmox | Salud del clúster | API accesible y permisos/token |
| Sensores SQL | Supervisión de base de datos | Motor real, endpoint, puerto y credenciales |

## 8. Telegram
Se reportó integración con un bot de Telegram mediante Execute HTTP Action de PRTG y un grupo destinatario. Se indicó una plantilla con el nombre de PRTG y el sensor/apartado afectado. No se dispone aquí del token, URL completa, plantilla íntegra ni evidencia adjunta de prueba controlada de fallo y recuperación.

Validación pendiente: comprobar acción HTTP, grupo, plantilla y desencadenadores; provocar un fallo autorizado; confirmar recepción; restaurar; confirmar por separado recuperación. No publicar el token.

## 9. Respaldo y recuperación
Se mencionaron archivos PRTG Configuration.dat, archivos .old y respaldos ZIP, pero no consta restauración confirmada. Antes de reinstalar o restaurar, copiar los archivos, identificar fecha y origen, revisar integridad y evitar sobrescribir sin respaldo.

## 10. Seguridad
Restringir acceso a PRTG; no publicar contraseñas, tokens, credenciales SQL o SNMP; usar permisos mínimos; conservar copias antes de cambios; no probar indisponibilidad institucional sin autorización. No consta auditoría formal de seguridad.

## 11. Procedimiento de validación
1. Identificar objetivo y función del sensor.
2. Confirmar que esté activo y no pausado.
3. Registrar mensaje y canales.
4. Comprobar lecturas e historial.
5. Comparar con el resultado esperado.
6. Ejecutar prueba controlada y autorizada cuando corresponda.
7. Guardar evidencia con fecha, procedimiento y resultado.

## 12. Pendientes técnicos
- Diagnosticar HTTP v2, Certificado SSL y MySQL.
- Revisar Datos HTTP y el mensaje «No hay canal».
- Confirmar motor y conexión real de base de datos.
- Validar Salud del clúster.
- Probar Ida y vuelta IMAP.
- Confirmar destino de Ping v2.
- Verificar WMI y umbrales actuales.
- Validar fallo y recuperación de Telegram.
- Comprobar informes, dashboards y mapa.
- Recopilar evidencias reproducibles.

## 13. Datos por completar
| Dato | Estado |
|---|---|
| IP actual y versión PRTG | Por verificar |
| CPU/RAM actuales de VM | Por verificar |
| Causas exactas de sensores rojos | Por verificar |
| Motor y endpoint real de base de datos | Por verificar |
| Endpoint/API de Proxmox | Por verificar |
| Servidor y parámetros de correo | Por verificar |
| Destino actual de Ping | Por verificar |
| Estado actual de Telegram | Por verificar |
| Informes exportados y revisados | No consta evidencia |

---
Fin del Manual Técnico. Actualizar cuando se inspeccione la instalación y existan evidencias nuevas.
