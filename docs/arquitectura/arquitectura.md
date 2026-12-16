# Arquitectura de la Plataforma de Monitoreo y Observabilidad de Infraestructura TI

## Vista general

PRTG Network Monitor se ejecuta en una máquina virtual Windows 11 alojada en VMware Workstation. Los sensores se organizan en seis apartados funcionales.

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

> Los diagramas muestran la arquitectura prevista, no el estado en vivo de los sensores. El estado real se verifica en PRTG. La IP 192.168.0.191 es del entorno de pruebas en casa, en otro entorno puede cambiar y se verifica con ipconfig.

## Apartados
- **SERVIDOR-WEB:** HTTP v2, Datos HTTP y Certificado SSL.
- **BASE DE DATOS:** Microsoft SQL, MySQL, PostgreSQL y Oracle SQL.
- **PROXMOX:** Salud del clúster.
- **CORREO ELECTRÓNICO:** Ida y vuelta IMAP, SMTP e IMAP.
- **CONECTIVIDAD Y RED:** Ping v2.
- **RECURSOS Y RENDIMIENTO DE WINDOWS:** WMI CPU Load y WMI Memory v2.

## Flujo lógico
1. Los sensores consultan sus objetivos mediante los mecanismos correspondientes.
2. PRTG registra estados y valores disponibles.
3. El administrador consulta estado e historial.
4. Las reglas de notificación pueden comunicar eventos mediante Telegram si la integración está configurada y validada.

## Alcance y limitaciones
El diagrama expresa la organización lógica, no confirma que cada sensor esté conectado o activo. La captura de referencia del 15/12/2026 muestra sensores verdes, rojos y pausados. No debe interpretarse como una implementación completamente validada.

## Entorno histórico
Se reportó una VM PRTG-SERVER con Windows 11, VMware Workstation, disco de 80 GB, 2 vCPU y 6 GB RAM. Se mencionó PRTG 26.3.124.1727. CPU, RAM, versión e IP deben verificarse en la instalación vigente.
