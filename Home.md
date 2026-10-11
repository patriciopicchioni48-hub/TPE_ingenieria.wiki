# Sistema Trotamundos - Documentación de Arquitectura

## 1. Descripción del Sistema
Trotamundos es una plataforma de gestión de viajes en línea (Web y Mobile) que actúa como un único punto de verdad para consolidar reservas de hoteles, vuelos, autos, trenes y autobuses.

## 2. Diagrama de Contexto
```mermaid
graph TD
    UserWeb[Usuario Web] -->|HTTP/REST| Trotamundos[Sistema Trotamundos]
    UserMobile[Usuario Mobile] -->|HTTP/REST| Trotamundos
    Trotamundos -->|APIs Estándar| TravelAPIs[APIs Terceros: Aerolíneas, Hoteles, etc.]
    Trotamundos -->|IMAP/POP3/API| EmailProviders[Proveedores de Correo: Gmail, Outlook]
    Trotamundos -->|API Support| TravelAgency[Agencia de Viajes Preferida]
    Trotamundos -->|Export| DataTeam[Equipo de Analítica de Datos]
