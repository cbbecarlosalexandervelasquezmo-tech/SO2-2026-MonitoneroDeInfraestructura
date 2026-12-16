# Manual Técnico
## Plataforma de Monitoreo y Observabilidad de Infraestructura TI

**Herramienta principal:** PRTG Network Monitor  
**Referencia de estado:** captura compartida el 15/12/2026.

## 1. Objetivo y alcance
Este documento describe la arquitectura conocida, el entorno de virtualización, los seis apartados, dependencias técnicas y criterios de validación. Se distingue el estado que aparece en PRTG de la intención operativa comunicada por el equipo. Un sensor desactivado o pausado no se considera una comprobación activa.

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

CPU, RAM, versión e IP deben confirmarse en la VM vigente.

## 4. Direccionamiento histórico
Se mencionaron las IP 192.168.0.191, 192.168.40.6 y 192.168.88.162 para la VM PRTG en distintas etapas; 192.168.0.1 como gateway anterior; 8.8.8.8 como destino histórico de Ping v2; y 186.121.246.156 como dirección probada con error. Ninguna IP debe considerarse actual sin comprobarla. No se confirmó que 186.121.246.156 fuera el firewall institucional.


> Nota sobre la IP:
> La IP 192.168.0.191 corresponde al entorno de pruebas en casa (red Tigo).
> En otro entorno, como la universidad, la IP va a cambiar porque es una IP privada asignada por DHCP.
> Para verificar la IP actual en otro entorno, en la máquina virtual abrir CMD y ejecutar: ipconfig
> Y usar la Dirección IPv4 que aparezca ahí para acceder a PRTG.

## 5. Organización vigente de sensores
1. **SERVIDOR-WEB:** HTTP v2, Datos HTTP, Certificado SSL.
2. **BASE DE DATOS:** Microsoft SQL, MySQL, PostgreSQL, Oracle SQL.
3. **PROXMOX:** Salud del clúster.
4. **CORREO ELECTRÓNICO:** Ida y vuelta IMAP, SMTP, IMAP.
5. **CONECTIVIDAD Y RED:** Ping v2.
6. **RECURSOS Y RENDIMIENTO DE WINDOWS:** WMI CPU Load, WMI Memory v2.

Los apartados 5 y 6 sustituyen los nombres históricos «Firewall» y «Temperatura Virtual».

## 6. Estado e intención operativa
| Apartado | Sensor | Estado visible en captura | Intención/observación |
|---|---|---|---|
| SERVIDOR-WEB | HTTP v2 | Rojo | Equipo indica desactivación intencional para activarlo en demo |
| SERVIDOR-WEB | Datos HTTP | Pausado | «No hay canal»; revisar configuración y necesidad |
| SERVIDOR-WEB | Certificado SSL | Rojo | Equipo indica desactivación intencional para activarlo en demo |
| BASE DE DATOS | Microsoft SQL | Pausado | Alternativa pendiente de confirmar motor y credenciales |
| BASE DE DATOS | MySQL | Rojo | Alternativa no seleccionada; estado real rojo en captura, confirmar pausa/desactivación |
| BASE DE DATOS | PostgreSQL | Pausado | Alternativa pendiente de confirmar motor y credenciales |
| BASE DE DATOS | Oracle SQL | Pausado | Alternativa pendiente de confirmar motor y credenciales |
| PROXMOX | Salud del clúster | Pausado | Integración por validar |
| CORREO ELECTRÓNICO | Ida y vuelta IMAP | Pausado | En evaluación por el equipo |
| CORREO ELECTRÓNICO | SMTP | Verde | 841 ms, lectura puntual; equipo reporta funcionamiento |
| CORREO ELECTRÓNICO | IMAP | Verde | 208 ms, lectura puntual; equipo reporta funcionamiento |
| CONECTIVIDAD Y RED | Ping v2 | Verde | 52 ms, lectura puntual |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI CPU Load | Verde | 9 %, lectura puntual |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI Memory v2 | Verde | 61 %, lectura puntual |

### 6.1 SERVIDOR-WEB
HTTP v2 comprueba la respuesta HTTP del objetivo configurado; Certificado SSL supervisa el certificado del host; Datos HTTP es un sensor HTTP adicional que aparece pausado con «No hay canal». El objetivo histórico fue aula-virtual.unifranz.edu.bo; confirmar la URL y los parámetros actuales. Según el equipo, HTTP v2 y Certificado SSL se desactivaron intencionalmente para activarlos durante la demo. La activación y resultado satisfactorio aún deben documentarse cuando se realicen.

### 6.2 BASE DE DATOS
Microsoft SQL, MySQL, PostgreSQL y Oracle SQL son alternativas para motores distintos. No se pretende activar las cuatro opciones simultáneamente. Primero se debe confirmar el motor utilizado por la organización; después configurar solo el sensor correspondiente con endpoint, puerto, instancia/base, usuario y credenciales autorizadas. La captura muestra tres sensores pausados y MySQL rojo. No afirmar que todos están pausados ni que alguno conecta satisfactoriamente. El equipo indicó que los datos PostgreSQL del repositorio anterior eran incorrectos.

### 6.3 PROXMOX
Salud del clúster aparece pausado. Históricamente se mencionó Proxmox VE 9.2.2 en HP Z820, Debian 13, IP 192.168.50.175 y puerto 8006; también Alpine 192.168.50.158. Esos datos describen un laboratorio anterior y no demuestran conexión vigente con PRTG. Validar endpoint, API, conectividad y permisos/token antes de activarlo.

### 6.4 CORREO ELECTRÓNICO
Ida y vuelta IMAP aparece pausado; el equipo no ha decidido si lo conservará por su complejidad. SMTP e IMAP aparecen verdes con 841 ms y 208 ms; el equipo informa que están funcionando. Confirmar servidor, cuenta de prueba, puertos, cifrado y autenticación. Para validar ida y vuelta se debe realizar una transacción controlada y comprobar el recorrido completo.

### 6.5 CONECTIVIDAD Y RED
Ping v2 aparece verde con 52 ms. Históricamente se utilizó 8.8.8.8; confirmar destino actual. Ping demuestra respuesta ICMP del destino, no monitorización integral de firewall. Los sensores SNMP mencionados en etapas anteriores no forman parte de la captura vigente y no deben declararse activos sin comprobación.

### 6.6 RECURSOS Y RENDIMIENTO DE WINDOWS
WMI CPU Load y WMI Memory v2 aparecen verdes con 9 % y 61 %. Supervisan utilización de CPU y memoria; **no miden temperatura física**. Se mencionaron históricamente WMI Free Disk Space (Multi Disk) y WMI Network Card v2, pero no aparecen en la captura actual. Umbrales históricos reportados: CPU/RAM warning 80 %, error 90 %; disco libre warning menor a 20 %, error menor a 10 %. Verificar configuración vigente antes de usarlos en pruebas.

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
Se reportó integración con un bot de Telegram mediante Execute HTTP Action de PRTG y un grupo destinatario. Se indicó una plantilla con nombre de PRTG y sensor/apartado afectado. No incluir tokens ni URL privada en GitHub. La recepción real de fallo y recuperación debe probarse por separado y guardarse como evidencia.

## 9. Historial, informes y recuperación
Consultar el historial desde cada sensor y seleccionar el periodo necesario. No consta evidencia de informes exportados y revisados. Se mencionaron PRTG Configuration.dat, archivos .old y ZIP, pero no consta restauración confirmada. Antes de reinstalar o restaurar, realizar copia, verificar origen e integridad y evitar sobrescrituras.

## 10. Seguridad
Restringir acceso a PRTG; no publicar contraseñas, tokens, credenciales SQL o SNMP; usar permisos mínimos; conservar copias antes de cambios; no probar indisponibilidad institucional sin autorización. No consta auditoría formal de seguridad.

## 11. Procedimiento de validación
1. Identificar objetivo y función del sensor.
2. Confirmar si está activo, pausado o desactivado intencionalmente.
3. Registrar mensaje, canales y valores.
4. Revisar historial.
5. Ejecutar prueba controlada y autorizada cuando corresponda.
6. Comprobar notificación de fallo y recuperación por separado.
7. Guardar evidencia con fecha, procedimiento y resultado.
8. No convertir una prueba planificada en resultado realizado.

## 12. Pendientes técnicos
- Activar HTTP v2 y Certificado SSL durante la demo y documentar resultado.
- Revisar Datos HTTP y «No hay canal».
- Confirmar motor de base de datos; aclarar estado de MySQL y activar solo el motor real.
- Validar Salud del clúster de Proxmox.
- Decidir si se conserva y probar Ida y vuelta IMAP.
- Confirmar destino de Ping v2 y probar pérdida/restauración de conectividad de forma autorizada.
- Verificar WMI, umbrales e historial; probar alertas de CPU/memoria.
- Probar Telegram para fallo y recuperación.
- Comprobar informes, dashboards y mapa.
- Recopilar evidencias reproducibles.

## 13. Datos por completar
| Dato | Estado |
|---|---|
| IP actual y versión PRTG | Por verificar |
| CPU/RAM actuales de VM | Por verificar |
| Mensajes completos de sensores rojos | Por verificar |
| Motor y endpoint real de base de datos | Por verificar |
| Endpoint/API de Proxmox | Por verificar |
| Servidor y parámetros de correo | Por verificar |
| Destino actual de Ping | Por verificar |
| Estado actual y pruebas de Telegram | Por verificar |
| Informes exportados y revisados | No consta evidencia |

---
Fin del Manual Técnico. Actualizar con nuevas pruebas y evidencias.
