## Paso 2: Seleccionar los driver a diseñar 
Objetivo de la Iteración 1: definir la estructura general de Trotamundos, identificando sus principales elementos y responsabilidades, de manera que permita escalar ante grandes volúmenes de usuarios y picos de tráfico, interoperar con proveedores externos de viajes y servicios de correo, y cumplir los objetivos de rendimiento y latencia establecidos.

**QA-03** (Escalabilidad)
**Qa-01** (Rendimiento y latencia)
**QA-04** (Interoperabilidad)

## Paso 3: Definir que elemento del sistema voy a diseñar
Como recién es la iteración 1, vamos a diseñar **todo el sistema de trotamundos**, ya que no hay arquitectura interna.

## Paso 4: Seleccionar conceptos y diseños (Patrones y tácticas)
En este paso, se selecciona que patrón de diseño vamos a utilizar para el sistema de trotamundos. 

### Alternativa 1: Arquitectura Cliente-Servidor

La arquitectura Cliente-Servidor es una alternativa posible para implementar Trotamundos, ya que permite separar la interfaz de usuario, utilizada desde la web o el dispositivo móvil, de la lógica de negocio y el acceso a los datos, gestionados desde el servidor.

**QA-03: Escalabilidad**

Una ventaja es que se pueden desplegar varias instancias del servidor detrás de un balanceador de cargas para distribuir las solicitudes y aumentar la capacidad de procesamiento. Sin embargo, si el servidor depende de una base de datos compartida, esta puede convertirse en un cuello de botella ante picos de tráfico. Además, agregar instancias requiere una correcta distribución de la carga y una adecuada gestión del estado compartido.

**QA-04: Interoperabilidad**

El servidor puede comunicarse con API estandarizadas de proveedores externos, como aerolíneas, hoteles y servicios de correo, facilitando la integración con estos sistemas. No obstante, la interoperabilidad depende del diseño de las interfaces, los protocolos, los formatos de intercambio de datos y el manejo de errores de los sistemas externos.

**QA-01: Rendimiento y latencia**

La centralización de la lógica de negocio en el servidor facilita la aplicación de tácticas como el uso de caché, el procesamiento concurrente y la optimización de consultas para mejorar el rendimiento. Sin embargo, el servidor y la base de datos pueden convertirse en cuellos de botella ante picos de tráfico. Además, las llamadas a servicios externos pueden incrementar la latencia y verse afectadas por los límites de solicitudes de los proveedores.

**Conclusión**

La arquitectura Cliente-Servidor es una alternativa viable para Trotamundos porque permite separar las responsabilidades entre los clientes y el servidor, y admite el uso de tácticas para abordar la escalabilidad, la interoperabilidad y el rendimiento. Sin embargo, su capacidad para satisfacer estos atributos depende de las decisiones de diseño y de cómo se resuelvan los posibles cuellos de botella. Por eso, es necesario compararla con las alternativas de monolito modular y microservicios antes de tomar una decisión arquitectónica definitiva.


### Alternativa 2: Arquitectura Monolito Modular


El monolito modular es una alternativa posible para implementar Trotamundos, ya que permite organizar la aplicación en módulos con responsabilidades bien definidas, como usuarios, itinerarios, reservas, interoperabilidad y analítica.

**QA-03: Escalabilidad**

Una ventaja es que se pueden desplegar varias instancias de la aplicación detrás de un balanceador de cargas para distribuir las solicitudes y aumentar la capacidad de atención. Sin embargo, como los módulos forman parte de una misma unidad desplegable, normalmente es necesario replicar toda la aplicación, aunque solo un módulo requiera más recursos. Esto puede generar un uso ineficiente de los recursos disponibles.

**QA-04: Interoperabilidad**

Se puede implementar un módulo específico para gestionar la comunicación con sistemas externos mediante API, encapsulando las particularidades de cada proveedor. Esto facilita el mantenimiento y reduce el impacto de los cambios en las integraciones. No obstante, la interoperabilidad depende del diseño de las interfaces, los protocolos, los formatos de intercambio de datos y el manejo de errores de los sistemas externos.

**QA-01: Rendimiento y latencia**

Se pueden aplicar tácticas como el uso de caché para reducir las consultas repetidas a la base de datos, y la concurrencia o el paralelismo para mejorar el procesamiento de solicitudes. Sin embargo, si varios módulos compiten por los mismos recursos o realizan numerosas consultas a una base de datos compartida, pueden producirse cuellos de botella que afecten el rendimiento. Estas limitaciones dependen de la implementación y no son inevitables en todos los monolitos modulares.

**Conclusión**

El monolito modular permite organizar el sistema y facilita el mantenimiento, pero puede resultar menos conveniente cuando distintos módulos tienen necesidades de escalabilidad muy diferentes. En Trotamundos, el módulo de analítica podría requerir muchos recursos debido a las consultas pesadas del equipo de datos. Por eso, es necesario comparar esta alternativa con microservicios, que permiten escalar cada servicio de manera independiente, aunque introducen una mayor complejidad operativa y de comunicación.

### Alternativa 3: Microservicios

La arquitectura de microservicios es una alternativa para implementar Trotamundos mediante servicios independientes, cada uno responsable de una funcionalidad específica, como usuarios, reservas, itinerarios, interoperabilidad y analítica.

**QA-03: Escalabilidad**

Una ventaja es que cada microservicio puede escalarse de manera independiente. Por ejemplo, si el servicio de usuarios recibe muchas solicitudes, se pueden agregar instancias de ese servicio detrás de un balanceador de cargas sin desplegar toda la aplicación. Como desventaja, esta arquitectura introduce mayor complejidad operativa, ya que es necesario gestionar el despliegue, el monitoreo y la coordinación de múltiples servicios. Además, escalar un servicio no elimina los cuellos de botella que puedan existir en otros componentes, como una base de datos compartida.

**QA-04: Interoperabilidad**

Se pueden implementar microservicios específicos para gestionar las integraciones con proveedores externos, como aerolíneas, hoteles y servicios de correo. Esto permite aislar las particularidades de cada integración y reducir el impacto de los cambios en otros servicios. Sin embargo, la comunicación entre servicios y sistemas externos depende de la red y puede introducir latencia. Además, si un servicio necesario para completar una operación falla o tarda en responder, la operación puede demorarse o fallar.

**QA-01: Rendimiento y latencia**

Una ventaja es que se pueden asignar recursos y agregar instancias de manera independiente a los servicios que soportan una mayor carga, lo que puede mejorar sus tiempos de respuesta. Por ejemplo, se puede escalar el servicio de usuarios sin replicar los servicios de analítica o reservas. Como desventaja, las comunicaciones entre microservicios agregan latencia y pueden afectar el rendimiento, especialmente cuando una operación necesita respuestas de varios servicios. También pueden producirse cuellos de botella en las bases de datos u otros componentes compartidos.

**Conclusión**

Los microservicios ofrecen ventajas para Trotamundos porque permiten escalar y asignar recursos de manera independiente, algo especialmente útil ante los picos de tráfico y las consultas analíticas pesadas. Sin embargo, presentan una mayor complejidad operativa y requieren gestionar cuidadosamente las comunicaciones y las dependencias entre servicios. Por eso, la decisión debe considerar si las ventajas de escalabilidad y aislamiento justifican esa complejidad.


Luego de analizar las alternativas Cliente-Servidor, Monolito Modular y Microservicios, se selecciona el estilo **Monolito Modular** para la arquitectura de Trotamundos.

Esta decisión se fundamenta en la posibilidad de organizar el sistema en módulos con responsabilidades bien definidas, manteniendo una única unidad desplegable. Esto facilita la organización y el mantenimiento del código, y permite que la comunicación entre módulos se realice mediante llamadas internas, evitando la necesidad de comunicaciones de red entre servicios independientes.

Respecto de **QA-03 (Escalabilidad)**, se podrán desplegar varias instancias de la aplicación detrás de un balanceador de cargas para distribuir las solicitudes y aumentar la capacidad de atención. Si bien esta alternativa requiere replicar la aplicación completa, se considera una opción válida siempre que permita cumplir los objetivos de carga de Trotamundos.

Para **QA-04 (Interoperabilidad)**, se propone un módulo dedicado a gestionar la comunicación con las API de proveedores externos, como aerolíneas, hoteles y servicios de correo. Esta separación permite encapsular las integraciones y reducir el impacto de los cambios en los sistemas externos.

En relación con **QA-01 (Rendimiento y latencia)**, el estilo permite utilizar tácticas como caché, concurrencia y optimización de consultas para mejorar los tiempos de respuesta. Además, la comunicación interna entre módulos evita parte de la latencia que podría introducir la comunicación por red entre microservicios.

Se descarta la elección de microservicios en esta etapa porque, aunque permite escalar cada servicio de manera independiente, introduce una mayor complejidad operativa y comunicaciones adicionales entre servicios. Se considera que estos costos podrían no justificarse si el monolito modular logra satisfacer los objetivos de calidad establecidos.

Como limitación, se reconoce que replicar toda la aplicación para aumentar la capacidad de un módulo específico puede generar un uso ineficiente de recursos. También será necesario controlar posibles cuellos de botella en la base de datos y en otros recursos compartidos.

Por lo tanto, la elección del monolito modular queda condicionada a que el diseño y las tácticas implementadas permitan satisfacer los requisitos de escalabilidad, interoperabilidad y rendimiento de Trotamundos.


## Paso 5: Instanciar los elementos de la arquitectura, asignar responsabilidades y definir como se relacionan esas instancias 

En esta etapa se identifican los módulos de la arquitectura, se asignan sus responsabilidades principales y se establecen sus interacciones a nivel general. *Debido a que se trata de la primera iteración, las interfaces no se definen todavía en detalle, porque es muy temprana la etapa para decidir eso*

#### Tabla de Decisiones de Diseño

| ID | Decisión de Diseño | Ubicación | Decisión | Justificación |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Separar Procesamiento de correo de Gestión de reservas** | Módulos *Procesamiento de correo* y *Gestión de reservas* | Asignar la detección y extracción de información de los correos a *Procesamiento de correo*, mientras que *Gestión de reservas* se encargará de registrar, consultar, modificar y eliminar las reservas. | Esta separación permite distinguir la obtención de información desde los correos de la administración de las reservas dentro del sistema. *Procesamiento de correo* también administrará los filtros y las listas de remitentes seguros asociados a cada usuario. De esta manera, cada módulo mantiene responsabilidades diferenciadas y se facilita la evolución de ambas funcionalidades. |
| **2** | **Crear un módulo específico para Integración con terceros** | Módulo *Integración con terceros* | Centralizar en un único módulo la comunicación con los proveedores externos de viajes, como aerolíneas, hoteles, empresas de alquiler de vehículos y transportes. | Trotamundos debe interoperar con distintos sistemas externos que pueden utilizar APIs y formatos diferentes. Centralizar estas comunicaciones facilita la incorporación de nuevos proveedores y reduce la necesidad de modificar los módulos operativos cada vez que se agrega una integración. Esta decisión responde principalmente al driver **QA-04 Interoperabilidad**. |
| **3** | **Separar Analítica de datos de los módulos operativos** | Módulos *Analítica de datos*, *Gestión de reservas* y *Gestión de viajes* | Crear un módulo independiente para los procesos analíticos y establecer que trabaje sobre una copia de los datos necesarios para sus cálculos. | *Analítica de datos* ejecutará consultas y procesamientos intensivos para identificar tendencias, destinos frecuentes, preferencias y cancelaciones. Si estos procesos dependieran constantemente de consultas pesadas sobre los datos operativos, podrían aumentar la latencia de las operaciones habituales. Trabajar sobre una copia de datos busca reducir esa interferencia y responde al driver **QA-01 Rendimiento y latencia**.<br><br>*Nota:* La copia se actualizará periódicamente. Esto introduce el compromiso de que la información analítica puede no reflejar inmediatamente los cambios más recientes. |
| **4** | **Crear un módulo Planificador de tareas** | Módulo *Planificador de tareas* | Incorporar un módulo responsable de programar e iniciar periódicamente los procesos automáticos de la aplicación. | El sistema necesita revisar correos, consultar actualizaciones de proveedores y recopilar datos para los análisis sin depender de que el usuario inicie esas operaciones manualmente. Centralizar la planificación permite coordinar cuándo se ejecutan las tareas y mantener la lógica específica dentro de los módulos responsables de realizarlas.<br><br>Dado que Trotamundos se plantea como un monolito modular, el planificador forma parte de la aplicación. Si se ejecutan varias instancias, será necesario evitar que todas inicien duplicadamente las mismas tareas. |
| **5** | **Mantener Gestión de viajes como módulo diferenciado** | Módulos *Gestión de viajes* y *Gestión de reservas* | Separar la administración de los viajes de la administración de las reservas que los componen. | Una reserva representa un servicio contratado, mientras que un viaje puede agrupar varias reservas. *Gestión de reservas* administra las operaciones sobre cada reserva; *Gestión de viajes* organiza los itinerarios, permite consultarlos y gestiona el retiro de los viajes finalizados de la vista principal. Esta separación permite mantener responsabilidades claras y facilita la evolución de las funcionalidades relacionadas con los itinerarios. |
| **6** | **Mantener la arquitectura organizada como un monolito modular** | Estructura general de la aplicación Trotamundos | Organizar las responsabilidades en módulos diferenciados dentro de una única aplicación desplegable, en lugar de adoptar microservicios independientes en esta iteración. | Esta organización permite mantener separadas las responsabilidades sin introducir necesariamente comunicaciones de red entre módulos. Para atender la demanda prevista, se podrá evaluar la ejecución de varias instancias de la aplicación detrás de un balanceador de carga y la optimización de los recursos compartidos. Esta decisión considera el driver **QA-03 Escalabilidad**. |
| **7** | **Incorporar la gestión de la agencia preferida en Integración con terceros** | Módulo *Integración con terceros* | Incluir en este módulo la gestión de la agencia de viajes preferida por cada usuario y la comunicación con ella para canalizar solicitudes de asistencia. | La resolución de problemas requiere comunicarse con sistemas externos. Mantener esta funcionalidad dentro del módulo de integración permite reutilizar la responsabilidad de comunicación externa sin crear otro módulo únicamente para gestionar la agencia preferida.|

### Responsabilidades y Comunicaciones Resultantes

| Módulo | Responsabilidad Principal | Comunicaciones / Interacciones |
| :--- | :--- | :--- |
| **Procesamiento de correo** | Detectar correos relacionados con viajes, extraer información, administrar filtros y remitentes seguros, y respetar los permisos de acceso al correo. | *Planificador de tareas*, *Gestión de reservas* y *proveedor de correo externo*. |
| **Gestión de reservas** | Registrar, consultar, modificar y eliminar reservas manuales o detectadas automáticamente; aplicar actualizaciones y cancelaciones. | *Procesamiento de correo*, *Integración con terceros*, *Gestión de viajes* y *Analítica de datos*. |
| **Integración con terceros** | Centralizar las comunicaciones mediante APIs externas, consultar información y cambios de reservas, administrar la agencia preferida y canalizar solicitudes de asistencia. | *Gestión de reservas*, *Planificador de tareas*, *proveedores externos* (aerolíneas/hoteles) y *agencias*. |
| **Gestión de viajes** | Agrupar reservas en itinerarios, consultar viajes, administrar su ciclo de vida (archivado/retiro) y controlar los permisos sobre itinerarios compartidos. | *Gestión de reservas*, *Analítica de datos* y *clientes (Web / Móvil)*. |
| **Analítica de datos** | Recopilar y procesar datos para generar estadísticas y tendencias, trabajando sobre una copia de datos actualizada periódicamente. | *Gestión de reservas*, *Gestión de viajes* y *Planificador de tareas*. |
| **Planificador de tareas** | Programar e iniciar periódicamente la revisión de correos, las consultas a proveedores externos y la recopilación analítica. | *Procesamiento de correo*, *Integración con terceros* y *Analítica de datos*. |


## Paso 6: Dibujar las vistas arquitectonicas y registrar las decisiones arquitectonicas
En este paso se tiene que hacer un diagrama de la arquitectura. Para esta iteración, decidimos implementar el diagrama de módulos para ver como quedaria respetando el sistema, que al ser un monilito por capas, estaria todo ubicado en un mismo bloque grande y dentro del mismo estarian los bloques chicos.

<img width="450" height="552" alt="imagen" src="https://github.com/user-attachments/assets/e7437ffd-e8f5-4321-8396-1b52a19c2bc9" />


<img width="751" height="288" alt="imagen" src="https://github.com/user-attachments/assets/4a73a3ed-e248-400a-b7f7-6bf897734c15" />

## Paso 7: Analizar el diseño y el cumplimientos de los driver seleccionados en esta iteración

| Driver / ID | Decisiones de Diseño Tomadas durante la Iteración | Estado |
| :--- | :--- | :--- |
| **QA-03 — Escalabilidad** | Se eligió un monolito modular y se contempló desplegar varias instancias detrás de un balanceador de carga. Sin embargo, todavía no se definió cómo garantizar los objetivos de carga previstos ni cómo evitar la ejecución duplicada de tareas programadas. | Parcialmente abordado |
| **QA-04 — Interoperabilidad** | Se definió un módulo específico de Integración con terceros para centralizar la comunicación con proveedores de viajes, servicios de correo y agencias. Falta detallar las interfaces y los mecanismos de adaptación para cada integración. | Parcialmente abordado |
| **QA-01 — Rendimiento y latencia** | Se decidió separar Analítica de datos de los módulos operativos y utilizar una copia de datos actualizada periódicamente para reducir la interferencia de las consultas pesadas. Todavía faltan decisiones específicas para garantizar los tiempos de respuesta requeridos. | Parcialmente abordado |
| **QA-05 — Seguridad y privacidad** | Se asignaron responsabilidades relacionadas con los permisos de acceso al correo y de compartición de itinerarios. No se definieron todavía mecanismos concretos de autenticación, autorización y protección de datos. | Parcialmente abordado |
| **QA-02 — Disponibilidad** | No se definieron mecanismos específicos de redundancia, recuperación ante fallos ni tolerancia a fallos que permitan cumplir el objetivo de disponibilidad establecido. | No abordado |
| **QA-06 — Evolucionabilidad y mantenibilidad** | Se separaron las responsabilidades en módulos y se centralizaron las integraciones externas. Esto facilita la organización y los cambios futuros, aunque todavía falta precisar las interfaces y las reglas de dependencia entre módulos. | Parcialmente abordado |
| **RF-01 — Procesamiento de correo** | Se definió un módulo responsable de detectar correos relacionados con viajes, extraer información, gestionar filtros y listas de remitentes permitidos, y colaborar con Gestión de reservas. | Parcialmente abordado |
| **RF-03 — Integración con terceros** | Se asignó a Integración con terceros la comunicación con proveedores, la consulta de actualizaciones y la gestión de cancelaciones. Todavía falta especificar cómo se implementa cada integración. | Parcialmente abordado |
| **RF-07 — Analítica de datos** | Se definió un módulo de Analítica de datos que trabaja sobre una copia de los datos operativos actualizada periódicamente, con el objetivo de reducir la interferencia de las consultas pesadas. | Parcialmente abordado |
| **RF-05 — Ciclo de vida del viaje** | Se definió Gestión de viajes como un módulo separado de Gestión de reservas, responsable de agrupar reservas en itinerarios y gestionar el archivado de viajes finalizados. | Parcialmente abordado |
| **QA-07 — Usabilidad e internacionalización** | Se contemplaron clientes web y móvil como puntos de acceso a la plataforma, pero no se definieron decisiones específicas sobre accesibilidad, idiomas o adaptación a distintos mercados. | No abordado |
| **RF-06 — Resolución de problemas** | Se asignó a Integración con terceros la gestión de la agencia preferida y la comunicación con ella para canalizar solicitudes de asistencia. Falta definir el flujo completo de resolución de problemas. | No abordado |
| **RF-04 — Gestión manual de reservas** | Se asignó a Gestión de reservas la responsabilidad de registrar, consultar, modificar y eliminar reservas, incluyendo las cargadas manualmente. Falta detallar las interfaces y los flujos de estas operaciones. | Parcialmente abordado |
| **RF-02 — Filtros y whitelists** | Se asignó al módulo de Procesamiento de correo la administración de filtros y listas de remitentes permitidos por usuario. Falta detallar las reglas de configuración y aplicación de estos filtros. | Parcialmente abordado |





