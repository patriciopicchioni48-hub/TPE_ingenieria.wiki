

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

<img width="390" height="498" alt="image" src="https://github.com/user-attachments/assets/f5817fc4-2cb7-43ab-b777-5c1040d7f1d9" />