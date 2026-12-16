# Aporte individual — Leandro Sebastián Gonzales Mur

**Responsabilidad:** Responsable de PRTG  
**Proyecto:** Plataforma de Monitoreo y Observabilidad de Infraestructura TI  
**Repositorio:** [SO2-2026-MonitoneroDeInfraestructura](https://github.com/cbbecarlosalexandervelasquezmo-tech/SO2-2026-MonitoneroDeInfraestructura)

## 1. Responsabilidades y aportes realizados

Como responsable de PRTG, mis aportes al proyecto comprenden:

- **Instalación y configuración de PRTG:** preparación del servidor de monitoreo y configuración inicial de PRTG Network Monitor.
- **Administración de dispositivos y sensores:** organización de los apartados de monitoreo, administración de dispositivos y configuración/seguimiento de sensores.
- **Configuración de notificaciones de Telegram:** configuración de la integración de PRTG con Telegram para comunicar eventos de monitoreo.
- **Historial e informes de monitoreo:** consulta y seguimiento del historial de los sensores y revisión de la información registrada para el monitoreo.
- **Demostración de la plataforma:** preparación y presentación del entorno PRTG, sus apartados, sensores y resultados observables.

## 2. Información del servidor PRTG

| Elemento | Información |
|---|---|
| Nombre del servidor | `PRTG-SERVER` |
| Dirección IP del entorno de pruebas | `192.168.0.191` |
| Entorno | Máquina virtual de pruebas en casa, red Tigo |
| Versión de PRTG | `26.3.124.1727` |

**Nota sobre la IP:** La dirección `192.168.0.191` corresponde al entorno de pruebas en casa (red Tigo). En otro entorno, como la universidad, la dirección puede cambiar porque es una IP privada asignada por DHCP. Para consultar la IP actual, abrir CMD dentro de la máquina virtual y ejecutar `ipconfig`; utilizar la **Dirección IPv4** que aparezca para acceder a PRTG.

## 3. Aclaración sobre los estados de los sensores

De acuerdo con la aclaración del responsable de PRTG:

- Los sensores que aparecen **en rojo** en los apartados **SERVIDOR-WEB** y **BASE DE DATOS** se mantienen desactivados intencionalmente para utilizarlos durante la demostración de la plataforma.
- Los sensores de **BASE DE DATOS** que aparecen **pausados** se mantienen así por falta de credenciales necesarias para realizar las comprobaciones.
- Estos estados corresponden a la preparación y a las dependencias de la demostración; no deben interpretarse automáticamente como fallos de la plataforma.

Los estados deben presentarse tal como aparecen en PRTG y su explicación debe acompañarse de esta aclaración. Cuando se realicen las activaciones y pruebas, se deberán registrar sus resultados y evidencias.

## 4. Evidencias de PRTG

Las siguientes evidencias están almacenadas en el repositorio:

- [Evidencia de acceso a PRTG](../../evidencias/evidencia-acceso-prtg.png)
- [Evidencia de CPU y memoria en estado verde](../../evidencias/evidencia-cpu-memoria-verde.png)
- [Evidencia de Ping en estado verde](../../evidencias/evidencia-ping-verde.png)

## 5. Diagramas del proyecto

Diagramas ya incorporados al repositorio:

- [Diagrama de arquitectura](../../diagramas/arquitectura.png.jpeg)
- [Diagrama de topología de red](../../diagramas/topologia-red.png.jpeg)

## 6. Documentación relacionada

- [Manual Técnico](../manual-tecnico/Manual-Tecnico.md)
- [Manual de Usuario](../manual-usuario/Manual-de-Usuario.md)
- [Registro de estado de sensores del 15/12/2026](../validacion/estado-sensores-2026-12-15.md)

---

**Integrante:** Leandro Sebastián Gonzales Mur  
**Rol:** Responsable de PRTG
