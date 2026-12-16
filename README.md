# Plataforma de Monitoreo y Observabilidad de Infraestructura TI

Proyecto semestral de **Sistemas Operativos (P2)** · Ingeniería de Sistemas · Universidad Privada Franz Tamayo (UNIFRANZ) · Cochabamba, Bolivia · Gestión 2026.

**Docente:** Diego Patrick Cárdenas Sejas  
**Herramienta principal:** PRTG Network Monitor  
**Entorno de ejecución registrado:** VMware Workstation + máquina virtual Windows 11.

> **Estado documentado:** esta versión del README se basa en la captura de PRTG compartida el 15/12/2026 y en los antecedentes de trabajo disponibles. Describe los sensores visibles y sus estados en ese momento; no certifica que todos los apartados estén funcionando ni que los estados sigan iguales.

---

## 1. Propósito

El proyecto busca centralizar la supervisión de componentes seleccionados de infraestructura TI mediante PRTG Network Monitor, consultar estados y valores de sensores y facilitar la detección de incidencias mediante el monitoreo y las notificaciones.

La implementación debe validarse con pruebas reproducibles y evidencias antes de presentarse como una solución terminada.

## 2. Arquitectura general

PRTG se ejecuta en una máquina virtual Windows 11 alojada históricamente en VMware Workstation. Los sensores se organizan en seis apartados funcionales. Según la configuración disponible, consultan servicios web, motores de base de datos, Proxmox, correo, conectividad y recursos de Windows.

```mermaid
flowchart TB
    V["VMware Workstation"] --> VM["VM PRTG-SERVER / Windows 11"]
    VM --> P["PRTG Network Monitor"]
    P --> W["1. SERVIDOR-WEB"]
    P --> D["2. BASE DE DATOS"]
    P --> X["3. PROXMOX"]
    P --> M["4. CORREO ELECTRÓNICO"]
    P --> N["5. CONECTIVIDAD Y RED"]
    P --> R["6. RECURSOS Y RENDIMIENTO DE WINDOWS"]
    P --> H["Estados e historial"]
    P --> T["Telegram: notificaciones reportadas"]
```

El diagrama expresa la organización lógica. No implica que cada sensor esté conectado, activo o validado.

Los diagramas muestran la arquitectura prevista, no el estado en vivo de los sensores. El estado real se verifica en PRTG. La IP 192.168.0.191 es del entorno de pruebas en casa, en otro entorno puede cambiar y se verifica con ipconfig. El Router Tigo es del entorno de pruebas, no de UNIFRANZ.

## 3. Organización vigente de los sensores

Los nombres de los seis apartados se conservan tal como aparecen en la captura de referencia.

| Apartado | Sensores visibles |
|---|---|
| **1. SERVIDOR-WEB** | HTTP v2, Datos HTTP, Certificado SSL |
| **2. BASE DE DATOS** | Microsoft SQL, MySQL, PostgreSQL, Oracle SQL |
| **3. PROXMOX** | Salud del clúster |
| **4. CORREO ELECTRÓNICO** | Ida y vuelta IMAP, SMTP, IMAP |
| **5. CONECTIVIDAD Y RED** | Ping v2 |
| **6. RECURSOS Y RENDIMIENTO DE WINDOWS** | WMI CPU Load, WMI Memory v2 |

**Importante:** los apartados 5 y 6 reemplazan los nombres históricos «Firewall» y «Temperatura Virtual». La documentación actual utiliza los nombres nuevos.

## 4. Estado observado el 15/12/2026

Registro transcrito de la captura compartida por el equipo:

| Apartado | Sensor | Estado visible | Valor o mensaje |
|---|---|---|---|
| SERVIDOR-WEB | HTTP v2 | Rojo | Detalle del error no visible |
| SERVIDOR-WEB | Datos HTTP | Pausado | «No hay canal» |
| SERVIDOR-WEB | Certificado SSL | Rojo | Detalle del error no visible |
| BASE DE DATOS | Microsoft SQL | Pausado | — |
| BASE DE DATOS | MySQL | Rojo | Detalle del error no visible |
| BASE DE DATOS | PostgreSQL | Pausado | — |
| BASE DE DATOS | Oracle SQL | Pausado | — |
| PROXMOX | Salud del clúster | Pausado | — |
| CORREO ELECTRÓNICO | Ida y vuelta IMAP | Pausado | — |
| CORREO ELECTRÓNICO | SMTP | Verde | 841 ms |
| CORREO ELECTRÓNICO | IMAP | Verde | 208 ms |
| CONECTIVIDAD Y RED | Ping v2 | Verde | 52 ms |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI CPU Load | Verde | 9 % |
| RECURSOS Y RENDIMIENTO DE WINDOWS | WMI Memory v2 | Verde | 61 % |

Los valores son lecturas puntuales, no promedios. El equipo aclaró que HTTP v2 y Certificado SSL se mantienen rojos por desactivación intencional para activarlos durante la demostración en clase. En BASE DE DATOS, Microsoft SQL, PostgreSQL y Oracle SQL están pausados a la espera de confirmar el motor y recibir credenciales autorizadas; MySQL aparece rojo en la captura, por lo que no debe describirse como pausado sin verificarlo. Ida y vuelta IMAP se mantiene pausado mientras el equipo decide si lo conservará. Verde indica estado correcto en ese instante; azul con pausa indica sensor pausado. La explicación intencional no sustituye la demostración: la activación y los resultados deben evidenciarse en clase.

## 5. Resumen del estado por apartado

- **SERVIDOR-WEB:** HTTP v2 y Certificado SSL aparecían en rojo; Datos HTTP estaba pausado y mostraba «No hay canal». El objetivo histórico fue el Aula Virtual `aula-virtual.unifranz.edu.bo`; la captura no muestra los parámetros actuales.
- **BASE DE DATOS:** MySQL aparecía en rojo; Microsoft SQL, PostgreSQL y Oracle SQL estaban pausados. No se ha confirmado cuál es el motor real ni una conexión exitosa. No asumir que los cuatro motores están instalados.
- **PROXMOX:** Salud del clúster estaba pausado. No se considera integración validada.
- **CORREO ELECTRÓNICO:** SMTP e IMAP aparecían verdes con 841 ms y 208 ms; Ida y vuelta IMAP estaba pausado. Son lecturas individuales y no demuestran por sí solas un envío y recepción de extremo a extremo.
- **CONECTIVIDAD Y RED:** Ping v2 aparecía verde con 52 ms. Históricamente se utilizó `8.8.8.8`; confirmar el destino actualmente configurado. Un Ping exitoso no demuestra supervisión de un firewall institucional.
- **RECURSOS Y RENDIMIENTO DE WINDOWS:** WMI CPU Load y WMI Memory v2 aparecían verdes con 9 % y 61 %. Son valores puntuales. Otros sensores WMI mencionados en etapas anteriores no aparecen en la captura y deben verificarse antes de incluirlos como parte de la configuración vigente.

## 6. Entorno técnico registrado

| Elemento | Dato histórico | Observación |
|---|---|---|
| VM | `PRTG-SERVER` | Nombre registrado |
| Hipervisor | VMware Workstation | Se mencionó versión 17 |
| Sistema operativo | Windows 11 | Instalado históricamente |
| Disco | 80 GB | Reportado |
| CPU | 2 vCPU | Un informe histórico |
| RAM | 6 GB | Un informe histórico |
| Adaptador | Intel 82574L | Reportado |
| PRTG | 26.3.124.1727 | Versión histórica; verificar |

Se registraron varias IP para la VM en etapas distintas: `192.168.0.191`, `192.168.40.6` y `192.168.88.162`. Ninguna debe considerarse vigente sin comprobarla.


> Nota sobre la IP:
> La IP 192.168.0.191 corresponde al entorno de pruebas en casa (red Tigo).
> En otro entorno, como la universidad, la IP va a cambiar porque es una IP privada asignada por DHCP.
> Para verificar la IP actual en otro entorno, en la máquina virtual abrir CMD y ejecutar: ipconfig
> Y usar la Dirección IPv4 que aparezca ahí para acceder a PRTG.

## 7. Notificaciones Telegram

La integración mediante **Execute HTTP Action** y un bot agregado a un grupo de Telegram fue reportada como configurada y funcional durante el desarrollo. Se describió una plantilla que identifica PRTG y el sensor/apartado afectado.

La recepción controlada de alertas de fallo y recuperación no está respaldada aquí por evidencias completas. Debe verificarse la acción, plantilla, destinatario y desencadenadores, y probar por separado fallo y recuperación. **No publicar tokens ni credenciales.**

## 8. Estructura del repositorio

La estructura acordada mantiene los archivos históricos y añade carpetas para diagramas, evidencias, aportes y scripts. Ya contienen **2 diagramas y 6 evidencias**. Se conservan los archivos originales y no se crean imágenes o pruebas ficticias.

**Evidencias disponibles (6):**
- [Acceso a PRTG — login anterior](evidencias/evidencia-acceso-prtg.png).
- [CPU y memoria en verde](evidencias/evidencia-cpu-memoria-verde.png).
- [Ping en verde](evidencias/evidencia-ping-verde.png).
- [Captura general de los seis apartados y sus sensores](evidencias/evidencia-seis-apartados.png).
- [Login con contraseña ocultada por seguridad](evidencias/evidencia-panel-principal.png).
- [Pantalla principal de PRTG después del inicio de sesión](evidencias/evidencia-panel-principal2.png) — evidencia de acceso autenticado.

```text
README.md
LICENSE
CHANGELOG.md
docs/
  manual-usuario/
  manual-tecnico/
  arquitectura/
  validacion/
  aportes-individuales/
diagramas/
scripts/
evidencias/
Documentacion/  (archivos anteriores conservados)
Grupo/          (archivos anteriores conservados)
Presentacion/   (archivo anterior conservado)
```

## 9. Documentación del repositorio

- [Manual de Usuario](docs/manual-usuario/Manual-de-Usuario.md)
- [Manual Técnico](docs/manual-tecnico/Manual-Tecnico.md)
- [Arquitectura](docs/arquitectura/arquitectura.md)
- [Registro de estado de sensores del 15 y 16/12/2026](docs/validacion/estado-sensores-2026-12-15.md)
- [Registro de cambios](CHANGELOG.md)

Los documentos distinguen los datos históricos de lo observado en la captura y de las validaciones pendientes.

## 10. Equipo

- Leandro Sebastián Gonzales Mur
- Evelyn Torrico Guevara
- Carlos Alexander Velasquez

Los aportes individuales deben documentarse con enlaces directos a commits, archivos o pull requests que correspondan a trabajo real de cada integrante.

## 11. Entregables de cierre solicitados por el ingeniero

1. Solución tecnológica final estable, funcional y segura.
2. Repositorio GitHub profesional con README, diagramas, documentación, scripts, configuraciones y evidencias; publicación de versión final `v1.0.0` sin credenciales privadas.
3. Manual de Usuario.
4. Manual Técnico.
5. Validación con pruebas realizadas, resultados, problemas resueltos y limitaciones respaldadas por evidencias.
6. Video comercial de 3 a 5 minutos.
7. Presentación y defensa técnica sobre problemática, propuesta de valor, arquitectura, tecnologías, alcance, seguridad, rendimiento, escalabilidad, costos y viabilidad.
8. Aportes individuales documentados con enlaces directos a GitHub.

El DEMO DAY requiere presentación profesional, demostración en vivo, defensa técnica y participación de todos los integrantes. La entrega se realiza individualmente en Moodle y todos los entregables deben estar disponibles en GitHub.

## 12. Pendientes de validación

- Activar HTTP v2 y Certificado SSL durante la demostración y guardar evidencia del resultado.
- Revisar Datos HTTP y el mensaje «No hay canal».
- Confirmar el motor real de base de datos; mantener solo el sensor correspondiente y aclarar el estado rojo de MySQL.
- Validar Salud del clúster de Proxmox.
- Decidir si se conserva Ida y vuelta IMAP y probarlo si corresponde.
- Confirmar destino y comportamiento de Ping v2; demostrar también fallo y recuperación autorizados para validar alertas.
- Revisar canales, historial y configuración WMI; CPU y memoria son métricas de rendimiento, no sensores de temperatura.
- Probar notificaciones Telegram de fallo y recuperación.
- Comprobar dashboards, mapa e informes antes de declararlos disponibles.
- Recopilar evidencias de instalación, configuración y pruebas.
- Completar los aportes individuales y demás entregables oficiales.

## 13. Seguridad y alcance

No almacenar contraseñas, tokens de Telegram, credenciales SQL/SNMP/API ni datos privados en el repositorio. Usar credenciales autorizadas y permisos mínimos. No realizar pruebas de caída contra servicios institucionales sin autorización.

La documentación no afirma que todos los seis apartados estén funcionando. La captura del 15/12/2026 es una referencia puntual y debe actualizarse cuando se realicen nuevas comprobaciones.

---
