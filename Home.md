# Sistema Trotamundos - Documentación de Arquitectura

## 1. Visión General del Sistema
**Trotamundos** es un panel de gestión de viajes en línea accesibles desde plataformas Web y Móviles. El sistema actúa como un único punto de verdad para consolidar, agrupar y visualizar reservas existentes de múltiples tipos (hoteles, vuelos, autos, trenes y autobuses). Mitiga la fragmentación de información capturando reservas tanto mediante escaneo automático de correos como mediante integración directa con APIs externas y gestión manual.

---

## 2. Diagrama de Contexto

El siguiente diagrama delimita la frontera del sistema **Trotamundos** y sus interacciones con actores humanos y sistemas externos:

```mermaid
graph TD
    %% Actores Humanos
    UserWeb[Usuario Web] -->|HTTP / REST| Trotamundos[Sistema Trotamundos]
    UserMobile[Usuario Mobile] -->|HTTP / REST| Trotamundos

    %% Sistemas Externos de Ingesta e Integración
    Trotamundos -->|APIs Estándar REST/JSON| TravelAPIs[APIs Terceros: Aerolíneas, Hoteles, Rentadoras, Trenes, Buses]
    Trotamundos -->|Polling IMAP / OAuth| EmailProviders[Proveedores de Correo: Gmail, Outlook, etc.]
```


    Explicación de porque se uso eso para la comunicación
    Comunicación User/Sistema --> Usamos http para el canal del envio y rest para el estilo arquitectonico, (Ej: vuelos/123)
    Comunicación Sistema/Api terceros --> Usamos REST para tener el estilo arquitectonico y json para el formato de mensaje
    Comunicación Sistema/Probedores de correo --> Elegimos Polling IMAP / OAuth para la comunicación de porque nos da compatibilidad universal     con cualquier proveedor de correo, respeta la restricción de privacidad y seguridad (CON2 / QA5) mediante autenticación autorizada con tokens OAuth, y nos permite controlar la carga de trabajo en segundo plano.



#CHQUEAR CON LOS CHICOS DESPUES
## ACA VAMOS A PONER TODO LO QUE HACEMOS JUNTOS 
## EN ESTE CASO, NUESTRO ESTILO ARQUITECTINICOS ES MONOLITO POR CAPAS, CON OTRAS ALTERNATIVAS QUE ME LAS PASA POR DS 
## se pueden utilizar alternativas arquitectónicas más tradicionales o intermedias dependiendo de las necesidades del sistema:Arquitectura Monolítica Modular (o Monolito por Capas): Consiste en estructurar la aplicación en un único despliegue ejecutable, pero dividida internamente en módulos o capas bien definidas (por ejemplo, siguiendo el patrón de Capas / Layers). Es ideal para equipos más pequeños o etapas iniciales donde la sobrecarga operativa de los microservicios no está justificada.   Arquitectura de N-Capas (N-Tier / Deployment Patterns): Como se vio en los casos de estudio del libro (por ejemplo, el sistema de banca o FCAPS), se puede utilizar un despliegue estructurado en tres niveles físicos o lógicos (Presentación, Lógica/Servidor de Aplicaciones y Base de Datos). Esto centraliza la lógica de negocio sin la dispersión de los microservicios, facilitando la consistencia transaccional (ACID) y reduciendo la latencia de red interna.   Miniservicios o Arquitectura Orientada a Servicios (SOA) Ligera: Un punto medio donde el sistema se divide en pocos servicios grandes y cohesivos (por ejemplo, separar únicamente el módulo de análisis de datos o el chatbot), manteniendo el resto en un núcleo más unificado.

## 3. Architectural Drivers Priorizados

| Prioridad | ID | Categoría | Descripción / Escenario |  Impacto Arquitectónico |
| :---: | :---: | :---: | :--- | :--- |
| **1** | **QA1** | Atributo (Alta) | Escalabilidad: 15M de cuentas, 2M de usuarios activos/semana y picos marcados (días clave y disrupciones climáticas). | Exige desacoplamiento de componentes |
| **2** | **QA2** | Atributo (Alta) | Disponibilidad: Operación 24/7 con máximo 5 minutos por mes de inactividad no planificada. | Requiere arquitectura redundante, tolerancia a fallos y monitoreo activo. |
| **3** | **QA4** | Atributo (Alta) | Interoperabilidad: Integración fluida mediante APIs estándar con aerolíneas, hoteles, rentadoras, correo y redes sociales. | Define el uso de adaptadores, API Gateways y contratos OpenAPI bien estructurados. |
| **4** | **RF4** | Funcional | Integración con APIs de terceros para obtención automática de detalles, cambios y cancelaciones. | Exige comunicación resiliente mediante llamadas asíncronas y reintentos. |
| **5** | **QA3** | Atributo (Alta) | Rendimiento / Latencia: Web < 800 ms, Mobile FCP < 1.4 s, Sincronización externa < 5 min. | Motiva el uso de capas de caché (Redis) |
| **6** | **QA5** | Atributo (Media) | Seguridad: Acceso seguro/autenticado a correos y visibilidad restringida para itinerarios compartidos. | Requiere cifrado en tránsito/reposo. |
| **7** | **CON2** | Restricción | Privacidad y protección estricta de información personal y correos electrónicos. | Fuerza el aislamiento de datos sensibles y cumplimiento de normativas de protección de datos. |
| **8** | **QA6** | Atributo (Media) | Evolucionabilidad / Modificabilidad: Facilidad para incorporar nuevos medios de transporte a futuro. | Impulsa el uso de patrones de diseño extensibles (ej. Strategy) y contratos Spec-driven. |
| **9** | **QA7** | Atributo (Baja) | Usabilidad e Internacionalización: Interfaz rica con aprovechamiento de capacidades nativas (GPS). | Impacta principalmente el desarrollo de la aplicación móvil. |
| **10** | **RF1** | Funcional | Panel de gestión unificado centrado en el viaje ("Único punto de verdad"). | Componente frontend agregador de información de múltiples fuentes. |
| **11** | **RF6** | Funcional | Agrupamiento por viaje y archivado/eliminación automática al completarse. | Lógica de dominio sobre el ciclo de vida de los elementos del itinerario. |
| **12** | **RF5** | Funcional | Gestión manual de reservas (alta, modificación y baja de itinerarios). | Endpoints REST CRUD tradicionales expuestos en la API principal. |
| **13** | **RF7** | Funcional | Integración con la agencia de viajes preferida del usuario para resolución de problemas. | Módulo de derivación y enlace directo con canales de soporte de agencias. |
| **14** | **RF2** | Funcional | Sondeo y escaneo automático de correo electrónico en busca de reservas. | Tarea pesada en segundo plano gestionada mediante colas de mensajes para que no se sature la vista del usuario. |
| **15** | **RF3** | Funcional | Filtros y listas de remitentes seguros (*whitelists*) para el escaneo de correo. | Capa de validación previa al procesamiento de mensajes recibidos. |
| **16** | **RF8** | Funcional | Recopilación de analítica de datos pesada para monetización. | Requiere separación de la base de datos transaccional (donde se guarda los datos de los usuarios) de la base analítica (donde el equipo de trabajo hace sus reportes). |
```mermaid
flowchart LR
    %% Actores
    Viajero((Viajero))
    Admin((Administrador))
    Externo((Servicios Externos\nPagos/Aerolíneas))

    subgraph Sistema ["Sistema Trotamundos"]
        direction TB
        UC1([UC-1: Buscar destinos e itinerarios])
        UC2([UC-2: Crear y personalizar itinerario])
        UC3([UC-3: Ver historial de viajes])
        
        UC4([UC-4: Gestionar catálogo de destinos])
        
        UC5([UC-5: Reservar alojamiento y vuelos])
        UC6([UC-6: Procesar pago])
        UC7([UC-7: Cancelar/Modificar reserva])
        
        UC8([UC-8: Iniciar sesión])
        UC9([UC-9: Gestionar usuarios])
    end

    %% Relaciones
    Viajero --> UC1
    Viajero --> UC2
    Viajero --> UC3
    Viajero --> UC5
    Viajero --> UC7
    Viajero --> UC8

    Admin --> UC4
    Admin --> UC8
    Admin --> UC9

    UC5 --> Externo
    UC6 --> Externo

    %% Colores (Agrupados igual que en el libro)
    classDef exploracion fill:#fdfd96,stroke:#333,stroke-width:1px,color:black;
    classDef transaccion fill:#add8e6,stroke:#333,stroke-width:1px,color:black;
    classDef admin fill:#90ee90,stroke:#333,stroke-width:1px,color:black;
    classDef seg fill:#ffb6c1,stroke:#333,stroke-width:1px,color:black;

    class UC1,UC2,UC3 exploracion;
    class UC5,UC6,UC7 transaccion;
    class UC4 admin;
    class UC8,UC9 seg;
```