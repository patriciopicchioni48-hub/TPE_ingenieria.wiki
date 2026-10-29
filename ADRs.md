## ADR-01: Selección del Estilo Arquitectónico Monolito Modular para la Iteración 1

## 1. Contexto y Problema
Se requiere definir la estructura general del sistema Trotamundos en su primera iteración de diseño (*Greenfield*). El sistema debe soportar una base de 15 millones de cuentas con 2 millones de usuarios activos semanales (QA-03).

## 2. Decisión Tomada
Se decide organizar la arquitectura general de la aplicación como un **Monolito Modular**. Toda la funcionalidad del backend se compilará y desplegará en un único ejecutable distribuido en capas, pero internamente el código estará estrictamente dividido en módulos lógicos aislados por dominio (*Procesamiento de correo*, *Gestión de reservas*, *Integración con terceros*, *Gestión de viajes*, *Analítica* y *Planificador*).

Para mitigar el impacto de carga (QA-03), se contempla el despliegue de múltiples instancias de esta misma aplicación detrás de un balanceador de carga.

## 3. Alternativas Consideradas
* **Monolito Modular (Elegida):** Mantiene alta cohesión y bajo acoplamiento a nivel de código sin latencia de red entre módulos.
* **Microservicios:** Permite escalar cada servicio por separado, pero introduce alta complejidad de red, despliegue y monitoreo. Se descarta para la estructura inicial.
* **Cliente Servidor:**: Conecta directamente la interfaz de usuario con la base de datos o con un servidor monolítico sin una separación modular explícita en el backend. Motivo de descarte: Genera un alto acoplamiento entre la capa de presentación y la lógica de datos, compromete la seguridad y la escalabilidad requeridas para los 2 millones de usuarios y dificulta la evolución del sistema a largo plazo.

## 4. Consecuencias e Impacto

### Aspectos Positivos (Pros)
* Simplifica el desarrollo, pruebas y despliegue inicial del sistema en entornos locales (Docker Compose).
* Evita la latencia de red en las comunicaciones entre módulos principales.
* Permite una clara asignación de responsabilidades entre los miembros del equipo (CRN-03).
* Prepara el terreno para migrar módulos específicos a microservicios en el futuro si la carga lo exige.

### Aspectos Negativos y Compromisos / Tradeoffs (Contras)
* Replicar el monolito para escalar requiere duplicar todos los módulos en memoria, aunque solo uno de ellos requiera mayor procesamiento.
* Existe riesgo de que tareas programadas (como la lectura de correos) se ejecuten en duplicado si no se implementa un mecanismo de coordinación entre instancias.


## ADR-02: Separación de Modelo de Dominio: Gestión de Viajes vs. Gestión de Reservas

## 1. Contexto y Problema
En el dominio de Trotamundos existe una distinción fundamental: una **reserva** es la contratación de un servicio individual (un pasaje de avión, una estadía de hotel, un alquiler de auto), mientras que un **viaje / itinerario** es una entidad agrupadora que organiza temporalmente varias reservas dentro de una misma experiencia de viaje. Combinar la administración de reservas individuales con la gestión del ciclo de vida del viaje en un único módulo generaría una entidad monolítica inflada y compleja de mantener.

## 2. Decisión Tomada
Se decide separar las responsabilidades del dominio en dos módulos diferenciados:
1. **Gestión de Reservas:** Administra las operaciones CRUD sobre cada reserva individual (manuales o extraídas de correos) y aplica actualizaciones o cancelaciones provenientes de proveedores.
2. **Gestión de Viajes:** Agrupa reservas en itinerarios unificados, controla el ciclo de vida del viaje (activación, finalización y archivado automático según RF-05) y gestiona las reglas de acceso y privacidad para itinerarios compartidos.

## 3. Alternativas Consideradas
* **Módulos Separados Viajes vs. Reservas (Elegida):** Aplica alta cohesión al distinguir el concepto de servicio contratado del concepto de agenda/itinerario agrupado.
* **Módulo Único de Reservas e Itinerarios (Descartada):** Fusionar todo en un solo componente. *Motivo de descarte:* Viola el principio de responsabilidad única, dificulta la evolución de reglas para compartir itinerarios y complica la lógica de retiro automático de viajes finalizados.

## 4. Consecuencias e Impacto

### Aspectos Positivos (Pros)
* Mantiene responsabilidades muy bien delimitadas (alta cohesión), facilitando la comprensión y modificación del código (QA-06).
* Permite evolucionar las características de itinerarios compartidos o archivado de viajes sin alterar la lógica de cálculo o registro de reservas.
* Facilita la asignación clara de tareas de desarrollo entre los integrantes del equipo (CRN-03).

### Aspectos Negativos y Compromisos / Tradeoffs (Contras)
* Requiere mantener mecanismos de comunicación interna entre *Gestión de Reservas* y *Gestión de Viajes* para reagrupar o actualizar el itinerario cuando una reserva individual cambia o se cancela.




## ADR-03: Separación del Entorno Analítico mediante Copia Periódica de Datos

## 1. Contexto y Problema
El sistema debe permitir que el equipo de datos ejecute consultas analíticas pesadas e intensivas sobre tendencias de viaje, destinos frecuentes, preferencias y cancelaciones (RF-07). Si estas consultas complejas se ejecutan directamente sobre la base de datos transaccional (OLTP) donde 2 millones de usuarios activos semanales consultan sus itinerarios, se producirán bloqueos de tablas y competencia por recursos de I/O y memoria. Esto pondría en riesgo directo el cumplimiento del tiempo de respuesta web (< 800 ms) y móvil (< 1,4 s) exigido por el driver QA-01.

## 2. Decisión Tomada
Se decide aislar completamente el procesamiento analítico creando un módulo independiente denominado **Analítica de Datos**, el cual operará sobre una **copia / réplica de datos de lectura** separada de la base de datos operativa principal. La actualización de esta copia se realizará mediante un proceso periódico de sincronización asíncrona gestionado por el sistema.

## 3. Alternativas Consideradas
* **Copia Periódica / Réplica de Lectura Separada (Elegida):** Permite ejecutar procesamiento intensivo sobre un almacén de datos aislado, protegiendo la base de datos transaccional.
* **Base de Datos Única Compartida (Descartada):** Ejecutar consultas OLTP y analíticas OLAP en el mismo esquema. *Motivo de descarte:* Alto riesgo de saturación de CPU/memoria y Degradación inaceptable del tiempo de respuesta para los usuarios finales (viola QA-01).
* **Infraestructura Completa de Data Warehouse / ETL en Tiempo Real (Descartada):** *Motivo de descarte:* Introduce una complejidad operativa excesiva para la primera iteración del diseño.

## 4. Consecuencias e Impacto

### Aspectos Positivos (Pros)
* Elimina la interferencia de recursos entre las consultas pesadas del equipo de datos y las operaciones diarias de los viajeros.
* Garantiza el mantenimiento de bajas latencias en las consultas de itinerarios (QA-01).
* Otorga libertad para optimizar el esquema de la base analítica de forma distinta al esquema transaccional.

### Aspectos Negativos y Compromisos / Tradeoffs (Contras)
* **Consistencia Eventual:** La información analítica no reflejará los cambios transaccionales de manera instantánea, sino con un pequeño desfase temporal dependiendo de la frecuencia de actualización de la copia.
* Requiere almacenamiento adicional para alojar la réplica o réplicas de datos.
> Una decisión por ADR. Numeración continua desde ADR-03. Estado inicial: *propuesto*; pasa a *aceptado* cuando el equipo lo revisa.

## ADR-04: Estructura cliente-servidor: backend en capas y clientes web (SPA) y móvil

### Contexto y planteamiento del problema

La Iteración 1 fijó el monolito modular y sus seis módulos, pero no definió la estructura interna del backend ni cómo lo consumen los clientes. Trotamundos tiene dos clientes (web y móvil) y el móvil debe aprovechar capacidades nativas como GPS (QA-07.2) y mostrar contenido en menos de 1,4 s (QA-01.3).

### Factores de decisión

* QA-01.3 y QA-03: no cargar al servidor con la generación de vistas.
* QA-04 y QA-06: una API reutilizable por varios clientes.
* QA-07.2: capacidades nativas en móvil.
* Alcance del trabajo: el prototipo debe ser abordable por el equipo.

### Opciones consideradas

* A. Aplicación web renderizada en servidor (web y móvil responsive)
* B. Backend con API en capas, SPA web y aplicación móvil
* C. Backend con API en capas y una única PWA

### Resultado de la decisión

Opción elegida: **B**, porque la API única sirve a ambos clientes, el servidor no renderiza vistas y el móvil puede mostrar contenido desde un almacén local. El backend se estructura en tres capas (Servicios, Lógica de negocio, Datos) con elementos transversales. **El prototipo implementa solo el cliente web.**

### Consecuencias

* Bueno, porque los clientes quedan desacoplados del backend por una API.
* Bueno, porque el servidor escala sirviendo datos y no vistas.
* Malo, porque hay que mantener dos clientes con la misma API.
* Malo, porque la SPA depende de JavaScript en el navegador y requiere cuidar el rendimiento de la primera carga.

### Confirmación

El prototipo expone la API (`specs/api/openapi.yaml`) y el cliente web la consume. Una prueba de arquitectura verifica que el cliente no accede a otra cosa que la API.

### Pros y contras de las opciones

**A. Aplicación web renderizada en servidor**
* Bueno, porque hay un único cliente y es simple de construir.
* Malo, porque cada vista exige ida y vuelta al servidor y más cómputo por solicitud.
* Malo, porque limita el uso de capacidades nativas del móvil.
* Efecto en la decisión: compromete QA-01.3, QA-03 y QA-07.2, que son drivers prioritarios, a cambio de un menor costo. Se descarta.

**B. Backend con API en capas + SPA + móvil**
* Bueno, porque es la que mejor promueve QA-01.3, QA-03, QA-06 y QA-07.2.
* Malo, porque tiene mayor costo de construcción.
* Efecto en la decisión: es la que mejor sirve a los drivers prioritarios y su costo se acota implementando solo el cliente web en el prototipo. Se elige.

**C. Backend con API en capas + PWA**
* Bueno, porque es un único cliente.
* Malo, porque el soporte de notificaciones y capacidades nativas es desigual entre plataformas.
* Efecto en la decisión: cumple QA-01.3 pero debilita QA-07.2, que la especificación pide de forma explícita (GPS). Se descarta, aunque queda como alternativa de bajo costo si el alcance lo exige.

### Más información

Estilo cliente-servidor y patrón *Layers*. Si las experiencias web y móvil divergen, la evolución natural es un *Backend for Frontend* por cliente. Relacionado con ADR-01. Drivers: CU-01, QA-01.3, QA-03, QA-06, QA-07.2.

---

## ADR-05: Módulos por capacidad de negocio y dos módulos nuevos (Usuarios y Acceso, Notificaciones)

### Contexto y planteamiento del problema

Para repartir el trabajo (CRN-02) hay que identificar los módulos que soportan todos los casos de uso. La Iteración 1 definió seis módulos, pero algunos casos de uso no tienen un módulo dueño: la gestión de cuentas, la vinculación del correo y los permisos de itinerarios compartidos, y las alertas al usuario (CU-10).

### Factores de decisión

* Cada función debe pertenecer a un único módulo.
* Evitar que el modelo de dominio emerja de forma ad hoc.
* Poder asignar módulos a integrantes sin solapamientos (CRN-02).

### Opciones consideradas

* Mantener los seis módulos y repartir esas funciones entre ellos
* Mapear los casos de uso a módulos por capacidad de negocio y agregar los que falten

### Resultado de la decisión

Opción elegida: **"Mapear los casos de uso a módulos por capacidad de negocio y agregar los módulos faltantes"**. Se incorporan **Usuarios y Acceso** y **Notificaciones**. Se parte de un modelo de dominio inicial (Vista 1 de la Iteración 2).

### Consecuencias

* Bueno, porque todo caso de uso tiene módulo y responsable.
* Bueno, porque Usuarios y Acceso prepara el diseño de seguridad (QA-05).
* Malo, porque cambia el conjunto de módulos de la Iteración 1 y hay que actualizar sus vistas y la asignación.
* Malo, porque los dos módulos nuevos agregan trabajo al alcance del prototipo.

### Confirmación

Cada caso de uso del documento de requerimientos aparece en la tabla de mapeo con exactamente un módulo dueño.

### Pros y contras de las opciones

**Mantener seis módulos**
* Bueno, porque no cambia lo ya acordado.
* Malo, porque cargaría identidad y alertas sobre módulos que no están pensados para ello (Gestión de viajes, Integración).

**Mapear y agregar módulos**
* Bueno, porque asegura la cobertura funcional y la cohesión.
* Malo, porque implica retoques en la Iteración 1.

### Más información

Táctica *Increase cohesion* (redistribuir responsabilidades entre módulos). Relacionado con ADR-02. Drivers: CRN-02, QA-05.

---

## ADR-06: Interfaz explícita por módulo (fachada) y regla de dependencias

### Contexto y planteamiento del problema

En un monolito modular nada impide que un módulo llame a las clases internas de otro. Sin una regla, los módulos terminan acoplados por sus detalles y se pierden las ventajas de la modularidad (QA-06). También hace falta que cada módulo se pueda probar de forma aislada (CRN-03).

### Factores de decisión

* QA-06: modificar un módulo sin romper a los demás.
* CRN-03: pruebas unitarias por módulo.
* CRN-02: trabajo en paralelo con contratos claros.

### Opciones consideradas

* Sin restricción: cualquier módulo usa las clases de cualquier otro
* Interfaz explícita (fachada) por módulo y regla de dependencias acíclica

### Resultado de la decisión

Opción elegida: **"Interfaz explícita por módulo y regla de dependencias"**. La única forma de usar un módulo es a través de su fachada (`ViajesFacade`, `ReservasFacade`, etc.). Cada módulo es dueño de sus datos y ningún otro accede directamente a sus tablas. Las dependencias permitidas figuran en la tabla del Paso 5 y no forman ciclos (Gestión de reservas no depende de Gestión de viajes).

### Consecuencias

* Bueno, porque cada módulo oculta su implementación y puede cambiar sin afectar a los demás.
* Bueno, porque las fachadas son el contrato de trabajo entre integrantes.
* Malo, porque agrega código de delegación y requiere disciplina para no saltear las fachadas.
* Malo, porque a veces un orquestador debe llamar a dos fachadas para evitar un ciclo.

### Confirmación

Una prueba automática de arquitectura falla si un módulo usa clases internas de otro o si aparece una dependencia no permitida.

### Pros y contras de las opciones

**Sin restricción**
* Bueno, porque es lo más rápido de escribir.
* Malo, porque erosiona la modularidad y dificulta las pruebas aisladas.

**Fachada + regla de dependencias**
* Bueno, porque protege la evolución y facilita probar.
* Malo, porque agrega código y verificación.

### Más información

Tácticas *Encapsulate* y *Restrict dependencies*. Drivers: QA-06, CRN-02, CRN-03.

---

## ADR-07: Acceso a sistemas externos mediante adaptadores (Ports & Adapters)

### Contexto y planteamiento del problema

Trotamundos intercambia información con proveedores de correo, aerolíneas, hoteles, rentadoras, agencias y servicios de notificación push. Cada uno tiene sus propios formatos, protocolos y errores (QA-04). Se prevé sumar trenes y autobuses (QA-06).

### Factores de decisión

* QA-04: tolerar la diversidad de formatos y protocolos.
* QA-06: sumar un proveedor nuevo sin modificar la lógica de negocio.
* CRN-03: poder probar la lógica sin los proveedores reales.

### Opciones consideradas

* Cada módulo llama directamente a las APIs externas
* Adaptadores en la capa de datos, con una interfaz común y un adaptador por tipo de proveedor

### Resultado de la decisión

Opción elegida: **"Adaptadores con interfaz común"** (`MailProviderAdapter`, `ProveedorAdapter`, `NotificadorAdapter`). Cada adaptador traduce el formato del proveedor a un modelo común de Trotamundos (tácticas *Use an intermediary*, *Abstract common services* y *Tailor interface*).

### Consecuencias

* Bueno, porque los cambios de un proveedor quedan acotados a su adaptador.
* Bueno, porque un proveedor nuevo se incorpora con un adaptador nuevo.
* Bueno, porque la lógica se prueba con adaptadores simulados.
* Malo, porque hay que definir y mantener el modelo común.
* Malo, porque cada adaptador es un componente más que construir y probar.

### Confirmación

El prototipo incluye un adaptador simulado con notificaciones y otro solo con sondeo. Agregar un tercero no modifica código fuera de su adaptador.

### Pros y contras de las opciones

**Llamadas directas**
* Bueno, porque hay menos capas.
* Malo, porque los formatos externos se filtran a toda la lógica.

**Adaptadores**
* Bueno, porque aísla y facilita la evolución y las pruebas.
* Malo, porque agrega un modelo común y más componentes.

### Más información

Patrón *Ports & Adapters* (hexagonal) con adaptadores que actúan como *wrapper* del sistema externo. Relacionado con la Iteración 5 (contratos por proveedor). Drivers: QA-04, QA-06.

---

## ADR-08: Framework de aplicación con inversión de control y ORM


### Contexto y planteamiento del problema

Para conectar los módulos por interfaces, sustituirlos en pruebas (CRN-03) y persistir entidades hay que elegir un framework. La elección condiciona la velocidad de construcción del prototipo.

### Factores de decisión

* Conocimiento previo del equipo.
* Soporte de inversión de control y de pruebas unitarias.
* Madurez del ORM y de la verificación de arquitectura.

### Opciones consideradas

* Spring Boot + Hibernate/JPA
* NestJS + TypeORM
* Django (ORM propio)
* Sin framework (código manual)

### Resultado de la decisión

Opción elegida: **por definir**. Criterio: el stack que el equipo ya domina, siempre que ofrezca IoC y ORM. Hasta confirmarlo, los diagramas usan nombres independientes de la tecnología.

### Consecuencias

* Bueno, porque un framework maduro evita construir infraestructura propia.
* Bueno, porque IoC facilita las pruebas unitarias.
* Malo, porque el framework impone convenciones que hay que respetar.
* Malo, porque, si no se confirma pronto, bloquea el comienzo del prototipo.

### Confirmación

El prototipo arranca con el framework elegido y una prueba unitaria de un módulo con dependencias simuladas.

### Pros y contras de las opciones

**Spring Boot + Hibernate/JPA**
* Bueno, porque tiene un ecosistema maduro de inyección de dependencias, ORM y verificación de arquitectura.
* Malo, porque exige conocer Java.

**NestJS + TypeORM**
* Bueno, porque integra IoC y comparte lenguaje con una SPA.
* Malo, porque su ORM es menos maduro.

**Django**
* Bueno, porque es muy productivo para un prototipo.
* Malo, porque IoC y módulos con interfaces explícitas son menos naturales.

**Sin framework**
* Bueno, porque no hay dependencias.
* Malo, porque obliga a construir IoC y persistencia a mano.

### Más información

Tácticas de testabilidad *Dependency injection* (inversión de control) y *Abstract data sources*. Drivers: CRN-03.

---

## ADR-09: Desacoplamiento asíncrono y encolamiento de operaciones mediante Message Broker

### Contexto y planteamiento del problema

Trotamundos debe procesar periódicamente bandejas de correo para extraer reservas (CU-08) y sincronizarse de forma continua con sistemas externos de transporte y hoteles (CU-09, CU-10). Realizar estas operaciones de forma síncrona y bloqueante dentro del flujo de atención al usuario degrada drásticamente la latencia de respuesta de la aplicación web y móvil (QA-01.1) y provoca que la plataforma sea vulnerable ante caídas o lentitudes de terceros, comprometiendo la disponibilidad global (QA-02).

### Factores de decisión

* QA-01.1 y QA-02: aislar las operaciones pesadas o inestables para que no bloqueen los hilos del servidor ni afecten la disponibilidad del usuario.
* Escalabilidad (QA-03): permitir procesar grandes volúmenes de eventos de sincronización en segundo plano de forma distribuida.
* Interoperabilidad (QA-04.1): absorber picos de tráfico y variaciones de velocidad en las APIs externas sin saturar los recursos internos.

### Opciones consideradas

* A. Procesamiento síncrono directo mediante llamadas HTTP bloqueantes en hilos de la aplicación.
* B. Desacoplamiento asíncrono mediante un sistema de colas de mensajes (*Message Broker*).
* C. Procesamiento mediante tablas de base de datos a modo de cola de tareas (*polling* manual).

### Resultado de la decisión

Opción elegida: **B**, introduciendo un **Message Broker** para encolar y despachar de forma asíncrona todas las tareas de ingesta de correos y sincronización con proveedores externos, liberando por completo los hilos de atención transaccional.

### Consecuencias

* Bueno, porque protege la disponibilidad del sistema (QA-02) al evitar que las demoras de servicios externos afecten la experiencia del usuario.
* Bueno, porque permite escalar los consumidores (*Workers*) de forma independiente según el volumen de mensajes en cola.
* Malo, porque introduce una nueva pieza de infraestructura (*broker*) que requiere operación, monitoreo y gestión de fallos.
* Malo, porque se pasa a un esquema de consistencia eventual en las actualizaciones externas.

### Confirmación

El prototipo incluye la integración con el *broker* para encolar eventos de sincronización y verifica que las llamadas de los clientes responden de forma inmediata sin esperar la respuesta de las APIs externas.

### Pros y contras de las opciones

**A. Procesamiento síncrono directo**

* Bueno, porque la arquitectura es más simple y no requiere componentes adicionales.
* Malo, porque una falla o latencia en un tercero colapsa los hilos del servidor (*thread starvation*).
* Efecto en la decisión: Incumple gravemente QA-01.1 y QA-02. Se descarta.

**B. Desacoplamiento asíncrono con Message Broker**

* Bueno, porque aísla componentes, absorbe picos y garantiza resiliencia.
* Malo, porque agrega complejidad operativa.
* Efecto en la decisión: Es la opción que mejor satisface los drivers de disponibilidad y latencia. Se elige.

**C. Cola basada en tablas de base de datos**

* Bueno, porque reutiliza la infraestructura relacional existente (PostgreSQL).
* Malo, porque genera contención de bloqueos (*table locking*) y alto costo de I/O en la base de datos transaccional ante alto volumen de tareas.
* Efecto en la decisión: Se descarta por el riesgo de afectar el rendimiento general (QA-01).

### Más información

Tácticas de tolerancia a fallos *Descouple* y *Defer message processing*. Drivers: QA-01.1, QA-02, QA-03, QA-04.1.

---

## ADR-10: Protección ante fallos de proveedores externos mediante el patrón Circuit Breaker y Reintentos con Backoff


### Contexto y planteamiento del problema

El sistema depende fuertemente de APIs externas de aerolíneas, hoteles, agencias y proveedores de correo (CU-08, CU-09, CU-10). Ante caídas intermitentes, latencia extrema o interrupciones prolongadas de estos terceros, las solicitudes continuas hacia los servicios caídos provocan agotamiento de conexiones de red y propagan el fallo en cascada hacia el interior de Trotamundos, violando el umbral de disponibilidad (QA-02).

### Factores de decisión

* QA-02 (Disponibilidad): el sistema debe mantenerse operativo para los usuarios incluso si múltiples proveedores externos colapsan.
* QA-04.1 (Interoperabilidad resiliente): manejar de forma elegante los errores y la indisponibilidad de las plataformas de terceros.
* Recuperación autónoma: permitir que el sistema reintente operaciones fallidas sin requerir intervención manual ni saturar al proveedor cuando este se recupera.

### Opciones consideradas

* A. Llamadas directas con manejo básico de excepciones (*try-catch* y timeout fijo).
* B. Implementación del patrón *Circuit Breaker* combinado con políticas de reintento inteligente (*Exponential Backoff con Jitter*).
* C. Desactivación manual de integraciones ante fallos detectados por monitoreo.

### Resultado de la decisión

Opción elegida: **B**, incorporando el patrón **Circuit Breaker** (con estados *Closed*, *Open* y *Half-Open*) en el módulo de *Integración con Terceros*, junto con políticas de reintento progresivo y aleatorio (*Exponential Backoff con Jitter*).

### Consecuencias

* Bueno, porque evita el consumo innecesario de recursos y previene fallos en cascada cuando un proveedor externo cae.
* Bueno, porque provee respuestas de respaldo (*fallback*) automáticas o estados previos cacheados sin interrumpir al usuario.
* Malo, porque requiere ajustar adecuadamente los umbrales de sensibilidad a fallos y los tiempos de espera (*sleep windows*).
* Malo, porque agrega complejidad de configuración y pruebas en el módulo de integración.

### Confirmación

El prototipo simula la caída de un proveedor externo y verifica que el *Circuit Breaker* abre el circuito, evita las peticiones subsiguientes y retorna la respuesta de respaldo de forma inmediata.

### Pros y contras de las opciones

**A. Llamadas directas con timeout fijo**

* Bueno, porque es fácil de implementar.
* Malo, porque ante caídas prolongadas sigue enviando tráfico al tercero, agotando recursos y provocando bloqueos en cadena.
* Efecto en la decisión: No garantiza la disponibilidad exigida en QA-02. Se descarta.

**B. Circuit Breaker + Exponential Backoff con Jitter**

* Bueno, porque aísla fallos de manera autónoma, protege los recursos internos y facilita la recuperación ordenada.
* Malo, porque requiere lógica adicional de control de estados.
* Efecto en la decisión: Satisface plenamente QA-02 y QA-04.1. Se elige.

**C. Desactivación manual**

* Bueno, porque no requiere lógica compleja en el código.
* Malo, porque depende de la reacción humana, introduciendo demoras inaceptables ante incidentes nocturnos o masivos.
* Efecto en la decisión: Incompatible con el estándar de disponibilidad (máximo 5 min de inactividad mensual). Se descarta.

### Más información

Tácticas de resiliencia *Ping/Echo*, *Retry*, *Discard message* y *Shield*. Relacionado con ADR-09 y ADR-07. Drivers: QA-02, QA-04.1.


## ADR-11: Diseño e Implementación Asíncrona del Módulo de Recomendaciones

### Contexto y planteamiento del problema

La especificación requiere incorporar un Módulo Avanzado que analice el historial y las preferencias de los usuarios para sugerir proactivamente alternativas de alojamiento, transporte o rutas, aplicando un esquema de optimización continua mediante *feedback* del usuario (*Human-in-the-loop*). Los cálculos algorítmicos predictivos son altamente intensivos en CPU y memoria. Si este módulo procesa la información de forma síncrona contra la base de datos principal, se violará el estricto umbral de latencia de 800ms (QA-01) y se saturará el núcleo transaccional durante los picos de tráfico de 2 millones de usuarios activos semanales (QA-03).

### Factores de decisión

- QA-01 (Rendimiento): mantener las latencias de lectura de itinerarios y sugerencias por debajo de 800ms en la web y 1,4s en móvil.
- QA-03 (Escalabilidad): evitar que el procesamiento analítico bloquee el *pool* de conexiones de la base transaccional principal (PostgreSQL).
- QA-06 (Evolucionabilidad): permitir que el algoritmo de recomendación pueda sustituirse o mejorarse en el futuro sin reescribir el resto del sistema.
- Requisito Funcional (Opción A): soportar el ajuste continuo (*Human-in-the-loop*).

### Opciones consideradas

- A. Cálculo síncrono en tiempo real y lectura directa contra la base transaccional maestra.
- B. Módulo asíncrono con procesamiento delegado vía *Message Broker* y almacenamiento optimizado independiente.
- C. Microservicio externo de Inteligencia Artificial (Serverless) alojado fuera del monolito modular.

### Resultado de la decisión

Opción elegida: **B**, diseñar un módulo interno de Recomendaciones (dentro del Monolito Modular) que procese la información de manera asíncrona. El cálculo de preferencias y pesos algorítmicos se ejecuta en segundo plano consumiendo eventos mediante el *Message Broker* (instanciado en el ADR-09). Los resultados pre-calculados se persisten en un almacenamiento optimizado exclusivo del módulo. Cuando el usuario interactúa (*Human-in-the-loop*), la interfaz envía un evento asíncrono rápido a la cola para actualizar los pesos sin bloquear al usuario.

### Consecuencias

- Bueno, porque protege QA-01 garantizando que la lectura de las sugerencias (pre-calculadas) tome solo unos pocos milisegundos.
- Bueno, porque aísla la carga de procesamiento computacional protegiendo la disponibilidad de la base transaccional operativa (QA-03).
- Bueno, porque encapsula la lógica algorítmica detrás de una fachada, permitiendo evolucionar el modelo matemático sin alterar otros módulos (QA-06).
- Malo, porque requiere operar una infraestructura de persistencia adicional y específica para los datos del motor de recomendaciones.
- Malo, porque introduce consistencia eventual; el ajuste del perfil ante el rechazo de una sugerencia no es matemáticamente instantáneo, dependiendo del tiempo de procesamiento del *broker*.

### Confirmación

El prototipo deberá exponer un *endpoint* de lectura rápida (`GET /recomendaciones`) que responda en menos de 800ms devolviendo sugerencias cacheadas o pre-calculadas, y un *endpoint* de escritura asíncrona (`POST /recomendaciones/feedback`) que devuelva HTTP 202 sin bloquear el hilo principal.

### Pros y contras de las opciones

**A. Cálculo síncrono en tiempo real**
- Bueno, porque evita la duplicación de datos y la complejidad de la asincronía.
- Malo, porque el procesamiento algorítmico bloquea los hilos HTTP, excediendo masivamente el límite de 800ms y saturando la base principal.
- Efecto en la decisión: Violación directa de QA-01 y QA-03. Se descarta.

**B. Módulo asíncrono con Message Broker y persistencia independiente**
- Bueno, porque distribuye la carga en el tiempo y aísla el esfuerzo computacional, protegiendo las latencias de lectura.
- Malo, porque aumenta la complejidad estructural al introducir un repositorio de datos segregado para este módulo.
- Efecto en la decisión: Es el *trade-off* más aceptable para cumplir con la latencia estricta exigida a escala masiva. Se elige.

**C. Microservicio Externo (Serverless)**
- Bueno, porque aísla el cómputo en hardware independiente y permite usar un ecosistema nativo de IA (como Python/TensorFlow).
- Malo, porque rompe la decisión arquitectónica fundamental fundacional (ADR-01: Monolito Modular) y añade alta complejidad de red.
- Efecto en la decisión: Aunque tentadora a nivel de infraestructura, contradice la topología elegida para el diseño inicial. Se descarta.

### Más información

Tácticas de Rendimiento y Escalabilidad *Descouple*, *Defer message processing* y *Introduce concurrency*. Relacionado con ADR-01 (Monolito Modular) y ADR-09 (Message Broker). Drivers: QA-01, QA-03, QA-06, RF.

## ADR-12: Implementación de Autenticación Stateless (JWT) y Autorización OAuth2

### Contexto y planteamiento del problema

El sistema Trotamundos maneja información altamente sensible y requiere escanear los buzones de correo de los usuarios (CU-08) para automatizar la creación de itinerarios. El diseño debe garantizar la seguridad y privacidad (QA-05) de forma estricta: es inaceptable almacenar contraseñas de correos de terceros. Paralelamente, el mecanismo de inicio de sesión de la plataforma debe soportar 2 millones de usuarios activos (QA-03), por lo que una validación de sesión basada en estado (que requiera consultar la base de datos por cada petición HTTP) generaría un cuello de botella masivo.

### Factores de decisión

- QA-05 (Seguridad y Privacidad): asegurar la plataforma y autorizar el acceso a APIs de correo (Gmail, Outlook) de forma delegada y segura.
- QA-03 (Escalabilidad): evitar estados de sesión centralizados que limiten el crecimiento horizontal del Monolito Modular.
- QA-01.2 (Latencia): la validación de identidad no debe sumar penalizaciones de tiempo significativas a las consultas de la API.

### Opciones consideradas

- A. Gestión propia de sesiones con estado en base de datos + solicitud manual de credenciales de correo (IMAP básico).
- B. Sesiones con estado distribuidas (ej. Redis Session Store) + OAuth2 para correos.
- C. Identity Provider (IdP) Externo + Autenticación Stateless (JWT) + Autorización Delegada OAuth2.

### Resultado de la decisión

Opción elegida: **C**, delegar la autenticación de usuarios a un Proveedor de Identidad externo (ej. Auth0, AWS Cognito) utilizando tokens JWT sin estado. Para el escaneo de correos, se utilizará estrictamente el protocolo OAuth2 solicitando permisos de lectura (`mail.read`), almacenando únicamente el *Refresh Token* cifrado criptográficamente en reposo en la capa de datos.

### Consecuencias

- Bueno, porque protege QA-05 al máximo estándar de la industria; Trotamundos jamás toca ni conoce la contraseña del correo electrónico del usuario.
- Bueno, porque la validación de un JWT es una operación matemática local en la CPU de cada instancia del servidor, logrando escalabilidad infinita (QA-03) y latencia casi nula (QA-01.2).
- Malo, porque introduce dependencia de un servicio de identidad de terceros y agrega la complejidad de gestionar el ciclo de vida, la revocación y expiración de tokens asimétricos.

### Confirmación

El prototipo deberá incluir un *middleware* de seguridad que rechace cualquier petición a `/viajes` sin un token JWT válido. La integración de correos requerirá pasar por el flujo de consentimiento explícito de Google o Microsoft.

### Más información

Tácticas de Seguridad *Authenticate users*, *Authorize access* y *Encrypt data*. Relacionado con ADR-01 (Monolito escalable). Drivers: QA-05, QA-03, CU-08.