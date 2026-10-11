# Sistema Trotamundos - Documentación de Arquitectura

## 1. Visión General del Sistema
**Trotamundos** es un panel de gestión de viajes en línea accesibles desde plataformas Web y Móviles[cite: 2]. El sistema actúa como un único punto de verdad para consolidar, agrupar y visualizar reservas existentes de múltiples tipos (hoteles, vuelos, autos, trenes y autobuses)[cite: 2]. Mitiga la fragmentación de información capturando reservas tanto mediante escaneo automático de correos como mediante integración directa con APIs externas y gestión manual[cite: 2].

---

## 2. Diagrama de Contexto
El siguiente diagrama delimita la frontera del sistema **Trotamundos** y sus interacciones con actores humanos y sistemas externos[cite: 1, 2]:

```mermaid
graph TD
    %% Actores Humanos
    UserWeb[Usuario Web] -->|HTTP / REST| Trotamundos[Sistema Trotamundos]
    UserMobile[Usuario Mobile - Native/GPS] -->|HTTP / REST| Trotamundos

    %% Sistemas Externos de Ingesta e Integración
    Trotamundos -->|APIs Estándar REST/JSON| TravelAPIs[APIs Terceros: Aerolíneas, Hoteles, Rentadoras, Trenes, Buses]
    Trotamundos -->|Polling IMAP / OAuth| EmailProviders[Proveedores de Correo: Gmail, Outlook, etc.]
    Trotamundos -->|API de Soporte| TravelAgency[Agencia de Viajes Preferida]
    Trotamundos -->|APIs de Redes Sociales| SocialMedia[Redes Sociales - Compartir Itinerarios]

    %% Internos
    Trotamundos -->|Exportación / Ingesta ETL| DataTeam[Equipo de Analítica de Datos]
```

---

## 3. Architectural Drivers Priorizados

| Prioridad | ID | Categoría | Descripción / Escenario | Rationale e Impacto Arquitectónico |
| :---: | :---: | :---: | :--- | :--- |
| **1** | **CON1** | Restricción | Operación global multirregión. | Condiciona el despliegue en múltiples regiones Cloud y la estrategia de replicación de datos[cite: 3]. |
| **2** | **QA1** | Atributo (Alta) | Escalabilidad: 15M de cuentas, 2M de usuarios activos/semana y picos marcados (días clave y disrupciones climáticas)[cite: 2, 3]. | Exige desacoplamiento de componentes, escalado horizontal automático y colas de procesamiento[cite: 2, 3]. |
| **3** | **QA2** | Atributo (Alta) | Disponibilidad: Operación 24/7 con máximo 5 minutos por mes de inactividad no planificada[cite: 3]. | Requiere arquitectura redundante, tolerancia a fallos (Failover) y monitoreo activo[cite: 3]. |
| **4** | **QA4** | Atributo (Alta) | Interoperabilidad: Integración fluida mediante APIs estándar con aerolíneas, hoteles, rentadoras, correo y redes sociales[cite: 2, 3]. | Define el uso de adaptadores, API Gateways y contratos OpenAPI bien estructurados[cite: 1, 2, 3]. |
| **5** | **RF4** | Funcional | Integración con APIs de terceros para obtención automática de detalles, cambios y cancelaciones[cite: 2]. | Exige comunicación resiliente mediante llamadas asíncronas y reintentos[cite: 2]. |
| **6** | **QA3** | Atributo (Alta) | Rendimiento / Latencia: Web < 800 ms, Mobile FCP < 1.4 s, Sincronización externa < 5 min[cite: 2, 3]. | Motiva el uso de capas de caché (Redis), CDNs para assets estáticos y procesamiento en segundo plano[cite: 2, 3]. |
| **7** | **QA5** | Atributo (Media) | Seguridad: Acceso seguro/autenticado a correos y visibilidad restringida para itinerarios compartidos[cite: 3]. | Requiere cifrado en tránsito/reposo, tokens de OAuth2 y control de acceso basado en roles (RBAC)[cite: 3]. |
| **8** | **CON2** | Restricción | Privacidad y protección estricta de información personal y correos electrónicos[cite: 3]. | Fuerza el aislamiento de datos sensibles y cumplimiento de normativas de protección de datos[cite: 3]. |
| **9** | **QA6** | Atributo (Media) | Evolucionabilidad / Modificabilidad: Facilidad para incorporar nuevos medios de transporte a futuro[cite: 3]. | Impulsa el uso de patrones de diseño extensibles (ej. Strategy / Adapter) y contratos Spec-driven[cite: 1, 3]. |
| **10** | **QA7** | Atributo (Baja) | Usabilidad e Internacionalización: Interfaz rica con aprovechamiento de capacidades nativas (GPS)[cite: 3]. | Impacta principalmente el desarrollo de la aplicación móvil y soporte de i18n[cite: 3]. |
| **11** | **RF1** | Funcional | Panel de gestión unificado centrado en el viaje ("Único punto de verdad")[cite: 2]. | Componente frontend agregador de información de múltiples fuentes[cite: 2]. |
| **12** | **RF6** | Funcional | Agrupamiento por viaje y archivado/eliminación automática al completarse[cite: 2]. | Lógica de dominio sobre el ciclo de vida de los elementos del itinerario[cite: 2]. |
| **13** | **RF5** | Funcional | Gestión manual de reservas (alta, modificación y baja de itinerarios)[cite: 2]. | Endpoints REST CRUD tradicionales expuestos en la API principal[cite: 2]. |
| **14** | **RF7** | Funcional | Integración con la agencia de viajes preferida del usuario para resolución de problemas[cite: 2]. | Módulo de derivación y enlace directo con canales de soporte de agencias[cite: 2]. |
| **15** | **RF2** | Funcional | Sondeo y escaneo automático de correo electrónico en busca de reservas[cite: 2]. | Tarea pesada en segundo plano gestionada mediante workers y colas de mensajes[cite: 2]. |
| **16** | **RF3** | Funcional | Filtros y listas de remitentes seguros (*whitelists*) para el escaneo de correo[cite: 2]. | Capa de validación previa al procesamiento de mensajes recibidos[cite: 2]. |
| **17** | **RF8** | Funcional | Recopilación de analítica de datos pesada para monetización[cite: 2]. | Requiere separación de la base de datos transaccional (OLTP) de la base analítica (OLAP)[cite: 2]. |
