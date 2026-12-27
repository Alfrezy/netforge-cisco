<div align="center">
  <h1>netforge-cisco</h1>
  <p>
    <strong>Generador Cisco, conflictos en rojo, SSH en lote, backups y topologia Mermaid</strong><br>
    100% local en tu PC · Sin APIs externas · HTML/CSS/JS separados · Python (Netmiko/Paramiko) · Docker
  </p>

  <img src="https://img.shields.io/badge/ESTADO-en_desarrollo-dc2626?style=for-the-badge" alt="Estado">
  <img src="https://img.shields.io/badge/EJECUCION-100%25_LOCAL-111827?style=for-the-badge" alt="100% local">
  <img src="https://img.shields.io/badge/CISCO-IOS_&_LAB-0f172a?style=for-the-badge" alt="Cisco">
  <img src="https://img.shields.io/badge/Python-Netmiko-111827?style=for-the-badge" alt="Netmiko">
  <img src="https://img.shields.io/badge/Docker-Compose-111827?style=for-the-badge" alt="Docker">
  <img src="https://img.shields.io/badge/Mermaid-Offline-111827?style=for-the-badge" alt="Mermaid">
</div>

## De que se trata

Herramienta local para generar configuraciones Cisco desde plantillas, validar conflictos (`CDP`/`LLDP`, `STP`, `ACLs` `in`/`out`), bloquear la descarga `.txt` si hay errores, respaldar equipos y generar diagramas Mermaid sin depender de APIs externas.

- **Tarjetas y barra deslizable:** portada con tarjetas horizontales, zoom al pasar el mouse, boton de reinicio por tarjeta y barra superior que se oculta al bajar y reaparece al subir.
- **Estilo visual:** paleta rojo/blanco/carbon con tipografia pixel y fondo ASCII sutil.
- **ACLs sin confusiones:** guia visual `in` vs. `out`, sugerencia por tipo y aviso por `deny any` implicito.
- **Motor de conflictos en rojo:** marca casillas/secciones en rojo y bloquea el `.txt` si hay errores o choques.
- **SSH por lote, backups y topologia:** IPs y credenciales por sesion (fuera de Git), respaldo previo y reporte por IP en el panel.

## Lo que se logro y lo que sigue

| Estado | Modulo / Hito | Detalle |
| :--- | :--- | :--- |
| Logrado | Base de plantillas Cisco | Carpeta organizada con Router, Switch, Monitoreo y scripts Netmiko/Paramiko. |
| Logrado | Estructura y Git/Docker base | Repositorio local con `.gitignore`, `docker-compose.yml` y plantillas de Issues `.yml`. |
| En curso | UI rojo + ASCII + pixel | Tema carmesi/blanco/carbon, fondo ASCII sutil y navbar deslizable. |
| Pendiente | Validacion y reglas | Bloqueo de `.txt`, conflictos CDP/LLDP/STP y reseteo rapido por tarjeta. |
| Pendiente | SSH + Backup + Mermaid | Puente local en `localhost`, reporte por IP y visor offline. |

## Arquitectura (100% local)

```mermaid
flowchart LR
    subgraph PC["Tu PC (Docker / localhost)"]
        UI["Frontend separado<br/>HTML - CSS - JS - Mermaid local"]
        VAL["Validador y Conflictos<br/>Campos - ACLs - CDP/LLDP/STP"]
        SRV["Puente local Python<br/>localhost (sin nube)"]
        BAK["Respaldos locales<br/>./output/backups"]
        MAP["Mapas .mmd<br/>./output/topology"]
    end

    subgraph LAB["Laboratorio virtual (GNS3 / EVE-NG / CML)"]
        R1["Router Cisco"]
        SW1["Switch Cisco"]
    end

    UI --> VAL --> UI
    UI --> SRV
    SRV --> BAK
    SRV --> MAP
    SRV -- "SSH (IPs y clave por sesion)" --> R1
    SRV -- "SSH (IPs y clave por sesion)" --> SW1