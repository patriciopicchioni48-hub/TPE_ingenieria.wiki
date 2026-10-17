# Sistema Trotamundos - Documentación de Arquitectura

#  Objetivo del sistema

Trotamundos es una plataforma de gestión de viajes que permite a los usuarios centralizar y consultar sus reservas de hoteles, vuelos, automóviles, trenes y autobuses, organizadas por viaje, desde una interfaz web o un dispositivo móvil.

El sistema busca simplificar la administración de los viajes mediante la incorporación automática de reservas a partir del correo electrónico, la integración con proveedores externos, la gestión manual de reservas y la actualización del itinerario ante cambios o cancelaciones.

Además, la plataforma debe permitir compartir itinerarios de manera controlada, facilitar la resolución de problemas mediante agencias de viaje y proporcionar información analítica sobre tendencias y actividades relacionadas con los viajes.

La arquitectura deberá contemplar los requisitos funcionales y los atributos de calidad establecidos en la especificación, así como la escala prevista de la plataforma y la posibilidad de incorporar nuevas funcionalidades en el futuro.

## Alcance y contexto del sistema

El sistema bajo diseño es Trotamundos, una plataforma de gestión centralizada de viajes accesible desde aplicaciones web y dispositivos móviles.

Dentro del alcance se encuentran las funcionalidades de procesamiento de correos electrónicos, administración de filtros y listas de remitentes seguros, integración con proveedores de viajes, gestión manual de reservas, administración del ciclo de vida de los viajes, asistencia mediante agencias y generación de información analítica.

El sistema interactúa con viajeros, proveedores de correo electrónico, sistemas externos de reservas y agencias de viajes.
Los proveedores y servicios externos se consideran parte del entorno del sistema. Sus interfaces, mecanismos de comunicación y condiciones de disponibilidad deberán contemplarse en el diseño arquitectónico.

El diagrama de contexto establece estos límites y permite identificar las principales interacciones que condicionarán las decisiones arquitectónicas posteriores.

<img width="2606" height="994" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/e292ffa3-3f2f-4d9e-942b-49cf2071d881" />

## Diagrama de casos de uso 

<img width="211" height="456" alt="imagen" src="https://github.com/user-attachments/assets/8777483b-d898-47b6-86bf-a6acbccfbdf5" />

## Descripcion de casos de uso 
| ID | Caso de uso | Descripción |
| :--- | :--- | :--- |
| **CU-01** | Consultar itinerarios | El cliente accede al panel de gestión de viajes en línea, ya sea a través de la web o su dispositivo móvil, para visualizar todas sus reservas existentes. El sistema presenta esta información agrupada por viaje en una interfaz simple,. |
| **CU-02** | Agregar reserva manualmente | El cliente incorpora manualmente los detalles de una nueva reserva (hotel, vuelo, tren, etc.) directamente en el panel. El sistema procesa la entrada y actualiza inmediatamente la vista del itinerario correspondiente. |
| **CU-03** | Consultar reservas | El cliente selecciona un viaje específico para ver sus detalles. La pantalla muestra los detalles de cada reserva. |
| **CU-04** | Actualizar reserva manualmente | El cliente modifica los datos de una reserva existente en el sistema. El cambio se refleja al instante en el panel de control central, manteniendo la consistencia de la información del viaje. |
| **CU-05** | Eliminar reserva manualmente | El cliente selecciona una reserva existente y la elimina manualmente del sistema. El panel de control se actualiza removiendo el elemento de la vista del viaje.. |
| **CU-06** | Administrar remitentes permitidos | El cliente configura y administra una lista de remitentes seguros (whitelists). El sistema utiliza esta lista para garantizar la privacidad y limitar el escaneo de correos únicamente a fuentes autorizadas. |
| **CU-07** | Configurar filtros de correo | El cliente define reglas y filtros específicos. El sistema aplica esta configuración para identificar con precisión qué correos electrónicos de la bandeja de entrada corresponden a reservas de viajes válidas. |
| **CU-08** | Obtener correos para detectar reservas | El sistema sondea y escanea de forma automática, continua o en segundo plano, el correo electrónico del usuario. Al detectar mensajes de viaje válidos, extrae los datos y agrega las reservas al itinerario sin intervención humana. |
| **CU-09** | Consultar información de reservas externas | El sistema se integra de manera fluida con plataformas de terceros a través de APIs estándar. Consulta intercambios de aerolíneas o rentadoras de autos para obtener y sincronizar los detalles oficiales de las reservas. |
| **CU-10** | Obtener actualizaciones y cancelaciones | El sistema monitorea los sistemas de viajes externos para detectar modificaciones de estado. Al recibir notificaciones de reprogramaciones o cancelaciones, actualiza la información del viaje y alerta al usuario. |
| **CU-14** | Solicitar asistencia a la agencia | Ante problemas o disrupciones climáticas, el cliente utiliza el sistema para contactar a su agencia de viajes preferida. El sistema actúa como facilitador integrado para lograr una resolución rápida. |
| **CU-15** | Procesar analíticas de viajes | El equipo de datos lanza consultas analíticas pesadas contra la base de datos del sistema. Se recopila y procesa información histórica sobre tendencias, destinos populares y cancelaciones para su posterior monetización. |

# Escenarios de atributo de calidad

Para cada escenario, también identificamos el caso de uso al que está asociado."

| ID | Quality Attribute | Attribute Scenario (6 pasos) | Associated Use Case |
| :--- | :--- | :--- | :--- |
| **QA-01.1** | Performance / Latency | **Fuente:** sistema externo de transporte.<br>**Estímulo:** se genera una actualización de una reserva.<br>**Entorno:** funcionamiento normal.<br>**Artefacto:** componentes de Trotamundos que obtienen, procesan y muestran actualizaciones.<br>**Respuesta:** el sistema obtiene y procesa la actualización para mostrarla en la aplicación.<br>**Medida:** actualización visible en un máximo de 5 minutos desde su generación. | CU-09, CU-10 |
| **QA-01.2** | Performance / Latency | **Fuente:** usuario web.<br>**Estímulo:** realiza una solicitud para consultar información.<br>**Entorno:** funcionamiento normal.<br>**Artefacto:** aplicación web de Trotamundos.<br>**Respuesta:** el sistema procesa la solicitud y devuelve la respuesta.<br>**Medida:** tiempo de respuesta máximo de 800 ms. | CU-01, CU-03 |
| **QA-01.3** | Performance / Latency | **Fuente:** usuario de la aplicación móvil.<br>**Estímulo:** abre la aplicación.<br>**Entorno:** funcionamiento normal.<br>**Artefacto:** aplicación móvil de Trotamundos.<br>**Respuesta:** la aplicación comienza a mostrar contenido visible.<br>**Medida:** First Contentful Paint inferior a 1,4 segundos. | CU-01 |
| **QA-02** | Availability | **Fuente:** componente de infraestructura del sistema.<br>**Estímulo:** ocurre una falla que afecta la disponibilidad.<br>**Entorno:** sistema en funcionamiento cuando ocurre una falla inesperada.<br>**Artefacto:** servicio de Trotamundos utilizado por los usuarios.<br>**Respuesta:** el sistema mantiene o recupera el servicio para que los usuarios puedan utilizarlo.<br>**Medida:** máximo 5 minutos de inactividad no planificada por mes. | CU-01, CU-03 |
| **QA-03** | Scalability | **Fuente:** usuarios de Trotamundos.<br>**Estímulo:** aumenta el número de usuarios y el tráfico de solicitudes.<br>**Entorno:** alta demanda, especialmente durante interrupciones masivas de viajes.<br>**Artefacto:** plataforma y componentes que atienden las solicitudes.<br>**Respuesta:** el sistema continúa atendiendo solicitudes a medida que aumenta la demanda.<br>**Medida:** soportar 15 millones de cuentas, 2 millones de usuarios activos semanales y picos dramáticos de tráfico. | CU-01, CU-03, CU-09, CU-15 |
| **QA-04.1** | Interoperability | **Fuente:** usuario que necesita consultar una reserva externa.<br>**Estímulo:** solicita información de una reserva registrada en un sistema de transporte.<br>**Entorno:** funcionamiento normal.<br>**Artefacto:** componentes de integración con sistemas externos.<br>**Respuesta:** Trotamundos se comunica con el sistema externo, obtiene la información y la utiliza para actualizar o mostrar los datos correspondientes.<br>**Medida:** intercambio de información mediante APIs estándar con aerolíneas, hoteles y empresas de alquiler. | CU-09, CU-10 |
| **QA-04.2** | Interoperability | **Fuente:** proveedor de correo electrónico o red social.<br>**Estímulo:** se necesita intercambiar información para detectar reservas o compartir itinerarios.<br>**Entorno:** funcionamiento normal.<br>**Artefacto:** componentes de integración con proveedores externos.<br>**Respuesta:** el sistema se comunica con el servicio correspondiente para obtener o compartir la información necesaria.<br>**Medida:** interoperar con proveedores de correo y redes sociales según las integraciones requeridas. | CU-08|
| **QA-05** | Security & Privacy | **Fuente:** usuario o proceso que solicita acceso al correo electrónico.<br>**Estímulo:** Trotamundos necesita acceder al correo para detectar reservas.<br>**Entorno:** funcionamiento normal.<br>**Artefacto:** componente de procesamiento de correo y mecanismo de autorización.<br>**Respuesta:** el sistema verifica la autorización y protege la información personal antes de acceder al correo.<br>**Medida:** el acceso al correo debe ser seguro y autorizado. | CU-08 |
| **QA-06** | Evolvability & Maintainability | **Fuente:** equipo de desarrollo.<br>**Estímulo:** se necesita incorporar un nuevo medio de transporte, como trenes o colectivos.<br>**Entorno:** evolución y mantenimiento del sistema.<br>**Artefacto:** arquitectura y componentes de integración con transportes.<br>**Respuesta:** la arquitectura permite incorporar la nueva integración sin modificar innecesariamente los componentes existentes.<br>**Medida:** incorporación conforme a contratos y especificaciones definidos, con decisiones documentadas mediante ADRs y trazabilidad. | CU-09, CU-10 |
| **QA-07.1** | Usability & Internationalization | **Fuente:** usuario que accede desde otro país o región.<br>**Estímulo:** utiliza Trotamundos en un mercado internacional.<br>**Entorno:** funcionamiento normal en una región distinta.<br>**Artefacto:** interfaz y componentes de adaptación regional.<br>**Respuesta:** la aplicación ofrece una interfaz adecuada para su utilización en ese contexto.<br>**Medida:** la aplicación debe estar preparada para operar en mercados internacionales. | CU-01, CU-03 |
| **QA-07.2** | Usability & Internationalization | **Fuente:** usuario de la aplicación móvil.<br>**Estímulo:** necesita utilizar una funcionalidad que requiere información de ubicación.<br>**Entorno:** funcionamiento normal con un dispositivo móvil compatible.<br>**Artefacto:** aplicación móvil y componentes que utilizan capacidades nativas del dispositivo.<br>**Respuesta:** la aplicación utiliza el GPS cuando la funcionalidad lo requiere y cuenta con autorización para hacerlo.<br>**Medida:** la aplicación móvil debe poder aprovechar las capacidades nativas de ubicación del dispositivo. | CU-01 |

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

<img width="390" height="498" alt="image" src="https://github.com/user-attachments/assets/f5817fc4-2cb7-43ab-b777-5c1040d7f1d9" />
