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
```

## Architectural Drivers Priorizados
Prioridad	ID	Categoría	Descripción / Escenario	Rationale e Impacto Arquitectónico
1	CON1	Restricción	Operación global multirregión.	Condiciona el despliegue en múltiples regiones Cloud y la estrategia de replicación de datos.
2	QA1	Atributo (Alta)	Escalabilidad: 15M de cuentas, 2M de usuarios activos/semana y picos marcados (días clave y disrupciones climáticas).	Exige desacoplamiento de componentes, escalado horizontal automático y colas de procesamiento.
3	QA2	Atributo (Alta)	Disponibilidad: Operación 24/7 con máximo 5 minutos por mes de inactividad no planificada.	Requiere arquitectura redundante, tolerancia a fallos (Failover) y monitoreo activo.
4	QA4	Atributo (Alta)	Interoperabilidad: Integración fluida mediante APIs estándar con aerolíneas, hoteles, rentadoras, correo y redes sociales.	Define el uso de adaptadores, API Gateways y contratos OpenAPI bien estructurados.
5	RF4	Funcional	Integración con APIs de terceros para obtención automática de detalles, cambios y cancelaciones.	Exige comunicación resiliente mediante llamadas asíncronas y reintentos.
6	QA3	Atributo (Alta)	Rendimiento / Latencia: Web < 800 ms, Mobile FCP < 1.4 s, Sincronización externa < 5 min.	Motiva el uso de capas de caché (Redis), CDNs para assets estáticos y procesamiento en segundo plano.
7	QA5	Atributo (Media)	Seguridad: Acceso seguro/autenticado a correos y visibilidad restringida para itinerarios compartidos.	Requiere cifrado en tránsito/reposo, tokens de OAuth2 y control de acceso basado en roles (RBAC).
8	CON2	Restricción	Privacidad y protección estricta de información personal y correos electrónicos.	Fuerza el aislamiento de datos sensibles y cumplimiento de normativas de protección de datos.
9	QA6	Atributo (Media)	Evolucionabilidad / Modificabilidad: Facilidad para incorporar nuevos medios de transporte a futuro.	Impulsa el uso de patrones de diseño extensibles (ej. Strategy / Adapter) y contratos Spec-driven.
10	QA7	Atributo (Baja)	Usabilidad e Internacionalización: Interfaz rica con aprovechamiento de capacidades nativas (GPS).	Impacta principalmente el desarrollo de la aplicación móvil y soporte de i18n.
11	RF1	Funcional	Panel de gestión unificado centrado en el viaje ("Único punto de verdad").	Componente frontend agregador de información de múltiples fuentes.
12	RF6	Funcional	Agrupamiento por viaje y archivado/eliminación automática al completarse.	Lógica de dominio sobre el ciclo de vida de los elementos del itinerario.
13	RF5	Funcional	Gestión manual de reservas (alta, modificación y baja de itinerarios).	Endpoints REST CRUD tradicionales expuestos en la API principal.
14	RF7	Funcional	Integración con la agencia de viajes preferida del usuario para resolución de problemas.	Módulo de derivación y enlace directo con canales de soporte de agencias.
15	RF2	Funcional	Sondeo y escaneo automático de correo electrónico en busca de reservas.	Tarea pesada en segundo plano gestionada mediante workers y colas de mensajes.
16	RF3	Funcional	Filtros y listas de remitentes seguros (whitelists) para el escaneo de correo.	Capa de validación previa al procesamiento de mensajes recibidos.
17	RF8	Funcional	Recopilación de analítica de datos pesada para monetización.	Requiere separación de la base de datos transaccional (OLTP) de la base analítica (OLAP).