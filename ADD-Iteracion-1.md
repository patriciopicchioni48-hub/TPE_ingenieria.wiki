

EN ESTE CASO, NUESTRO ESTILO ARQUITECTINICOS ES MONOLITO POR CAPAS, CON OTRAS ALTERNATIVAS QUE ME LAS PASA POR DS 
se pueden utilizar alternativas arquitectónicas más tradicionales o intermedias dependiendo de las necesidades del sistema:Arquitectura Monolítica Modular (o Monolito por Capas): Consiste en estructurar la aplicación en un único despliegue ejecutable, pero dividida internamente en módulos o capas bien definidas (por ejemplo, siguiendo el patrón de Capas / Layers). Es ideal para equipos más pequeños o etapas iniciales donde la sobrecarga operativa de los microservicios no está justificada.   Arquitectura de N-Capas (N-Tier / Deployment Patterns): Como se vio en los casos de estudio del libro (por ejemplo, el sistema de banca o FCAPS), se puede utilizar un despliegue estructurado en tres niveles físicos o lógicos (Presentación, Lógica/Servidor de Aplicaciones y Base de Datos). Esto centraliza la lógica de negocio sin la dispersión de los microservicios, facilitando la consistencia transaccional (ACID) y reduciendo la latencia de red interna.   Miniservicios o Arquitectura Orientada a Servicios (SOA) Ligera: Un punto medio donde el sistema se divide en pocos servicios grandes y cohesivos (por ejemplo, separar únicamente el módulo de análisis de datos o el chatbot), manteniendo el resto en un núcleo más unificado.

## Paso 2: Seleccionar los driver a diseñar 
En este paso se seleccionan los driver que se abordan en esta iteración, como es la primera iteración, se seleccionan los driver que tiene mas prioridad, en este caso, los driver que mas prioridad tiene y que vamos a abordar en esta iteración son: 
**QA1** (Escalabilidad)
**QA2** (Disponibilidad)
**QA4** (Interoperabilidad)

## Paso 3: Definir que elemento del sistema voy a diseñar
Como recién es la iteración 1, voy a diseñar **todo el sistema de trotamundos**

## Paso 4: Seleccionar conceptos y diseños (Patrones y tácticas)
En este paso, se selecciona que patron de diseño voy a utilizar para el sistema de trotamundos. 
Como los QA que se seleccionaron son de escalabilidad, disponibilidad y interoperabilidad, se tiene que buscar algun estilo arquitectonico 
que satisfaga esos atributos de calidad. El patron de diseño que vamos a utilizar para diseñar este sistema es **LA ARQUITECTURA DE CLIENTE SERVIDOR**, ya que es ideal a la hora de tener ese pico de usuarios, lo cual garantiza una buena escalabilidad. Con esta arquitectura le damos prioridad a la escalabilidad e modificabilidad, pero se deja en segundo plano la performance, ya que usar microservicios tiene su costo de performance, pero con el sistema que estamos desarrollando, se busca que este disponible y no se caiga cuando haya picos de usuarios.

Las tácticas que voy usar para satisfacer los QA van a ser las siguientes: 

* Para el QA de **Escalabilidad** se utilizará la táctica de:
 **AUMENTAR LA CAPACIDAD DE PROCESAMIENTO**, más especifico el procesamiento en paralelo, esto nos asegura de que si hay un pico de usuarios, el sistema va a aumentar la capacidad de procesamiento para que el mismo no se caiga.
* Para el QA de **Disponibilidad** se utiliará la táctica de: 
 **EL PING O MONITOREO DE ESTADO**, para ver el estado de los nodos antes que ocurra algún fallo.
* Para el QA de **Interoperabilidad** se utilizará la tactica de:
 **API ESTANDAR**, que esta me permite comunicar correctamente con otras apis, como la de los aeropuertos o las de los gmail.

## Paso 5: Instanciar los elementos de la arquitectura, asignar responsabilidades y definir como se relacionan esas instancias 
En este paso se estructuran los módulos principales que componen el sistema Trotamundos, asignando sus responsabilidades y definiendo los mecanismos de comunicación entre ellos.

### Componentes Instanciados y Responsabilidades

**API Gateway (Modulo de Entrada y Autenticación):**
   * **Responsabilidad:** Recibe las peticiones HTTP/HTTPS entrantes desde los clientes (Web y Mobile), desencripta/desempaqueta el contenido y valida la identidad del usuario.
   * **Relación:** Se comunica de forma sincrónica (vía HTTP/REST interno) con el Controlador de Carga.

**Controlador de Carga y Concurrencia (Rate Limiter / Load Controller):**
   * **Responsabilidad:** Gestiona las peticiones concurrentes, limita la tasa de peticiones (*Rate Limiting*) y maneja el procesamiento en paralelo para evitar la saturación del sistema ante picos de tráfico.
   * **Relación:** Envía la solicitud procesada al Enrutador de Servicios.

**Enrutador de Servicios (Dispatcher / Router):**
   * **Responsabilidad:** Evalúa la naturaleza de la petición recibida y determina hacia qué integrador específico debe dirigir el mensaje (APIs de transporte/alojamiento o proveedores de correo).
   * **Relación:** Redirige la petición al adaptador correspondiente.

**Adaptador de APIs de Terceros (Servicio de Integración Externa):**
   * **Responsabilidad:** Transforma el formato interno de datos a la estructura específica requerida por cada API externa (aerolíneas, hoteles, transportes) y realiza la comunicación saliente.
   * **Relación:** Se comunica mediante peticiones REST/JSON externas con los sistemas de terceros.

**Adaptador de Correo Electrónico (Servicio de Ingesta de Mail):**
   * **Responsabilidad:** Gestiona la conexión y sondeo con los servidores de correo (Gmail, Outlook) utilizando protocolos estándar (IMAP). En este caso uso IMAP porque ese protocolo me permite buscar, consultar y leer correos directamente en el servidor de mail
   * **Relación:** Recibe las órdenes de escaneo/sincronización y procesa los correos de forma asíncrona, ya que se usa la comunicacion de cola de mensajes

## Paso 6: Armar el diagrama y adjuntar el ADRs en formato MADR
En este paso se modela como queda la caja de "Sistema Trotamundos" por dentro, donde se agrega todo lo que se explayo en el paso 5

```mermaid
graph TD
    CLIENT["Cliente Web / Mobile"]

    subgraph TROTAMUNDOS ["SISTEMA TROTAMUNDOS"]
        GW["API Gateway / Autenticador"]
        CTRL["Controlador de Carga y Concurrencia"]
        ROUTER["Enrutador de Servicios (Dispatcher)"]
        ADAPT_3RD["Adaptador APIs Terceros"]
        ADAPT_MAIL["Adaptador de Correo"]
    end

    EXT_APIS["APIs de Terceros<br/>(Aerolíneas, Hoteles, etc.)"]
    EXT_MAIL["Servidores de Mail<br/>(Gmail, Outlook, etc.)"]

    CLIENT -->|"HTTPS / REST (JSON)"| GW
    GW -->|"HTTP/REST interno (Sincrónico)"| CTRL
    CTRL -->|"HTTP/REST interno (Sincrónico)"| ROUTER
    ROUTER -->|"HTTP/REST interno"| ADAPT_3RD
    ROUTER -->|"Cola de Mensajes"| ADAPT_MAIL
    ADAPT_3RD -->|"HTTPS / REST (JSON)"| EXT_APIS
    ADAPT_MAIL -->|"IMAP / OAuth2"| EXT_MAIL
```

# ADR-001: Estilo Arquitectonico del sistema: **MICROSERVICIO**

## Contexto y Planteamiento del Problema
En esta iteracion se intenta resolver que estilo arquitectonico va a requerir nuestro sistema 

## Drivers de Decisión
* **QA1:** Escalabilidad: 15M de cuentas, 2M de usuarios activos/semana y picos marcados (días clave y disrupciones climáticas).
* **QA2:** Disponibilidad: Operación 24/7 con máximo 5 minutos por mes de inactividad no planificada.
* **QA4:** Interoperabilidad: Integración fluida mediante APIs estándar con aerolíneas, hoteles, rentadoras, correo y redes sociales.

## Opciones Consideradas
1. **Monolito:** Es una arquitectura que tiene un solo bloque unificado donde se contruye toda la aplicacion y una base de datos centralizada. Ademas de eso obliga a escalar toda la estructura junta, lo cual se hace imposible ante picos de la demanda
2. **Microservicios:** Es una arquitectura que te permite separar los servicios por modelos de negocio, accede mediante una api gateway desde los usuarios al sistema como enlace unico, lo cual lo hace mas seguro, porque todas las peticiones de los usuarios entran por la misma interfaz

## Decisión Tomada
Opción elegida: **Microservicios**, porque es un estilo arquitectonico en el cual te garantiza que muchos usuarios estan queriendo acceder al mismo tiempo, eso te permite mayor escalabilidad por modulos y tambien permite una mejor modificabilidad, por si en el futuro se necesitan agregar mas cosas .

### Consecuencias
* **Impacto Positivo:**
  * El beneficio de haber elegido microservicios, es para poder satisfacer los QA de mas alta prioridad para este sistema
  * Otros de los beneficios que tenemos con este estilo, es que se atiende cada servicio por separado, si se cae el servicio de la api de gmail, el de la api de terceros queda funcionando igual
* **Impacto Negativo / Trade-offs:**
  * El impacto negativo que tenemos al agregar este tipo de estilo, es que se ve perjudicado la performance
  * Otros de los impactos negativos que tiene el estilo arquitectonico de microservicios es que tiene una complejidad operativa y de infraestructura muy grande


## Paso 7: Analizar el diseño y el cumplimientos de los driver seleccionados en esta iteración
En este paso se analiza si verdaderamente, con todas las tacticas y estilos que aplicamos en esta iteracion, quedan cubiertos los driver que elegimos para esta iteracion

* **QA1:** Escalabilidad --> Satisfecho, se soluciono al incorporar un estilo arquitectonido de microservicio y la tactica de procesamiento en paralelo.
* **QA2:** Disponibilidad --> Satisfecho, se soluciono al incorporar la tactica de monitoreo de salud, el cual manda una señal a ver si todo esta bien y si se detecta que hay algo que no esta andando bien se informa
* **QA4:** Interoperabilidad --> Satisfecho, se soluciono al incorporar la tactica de api estandar, donde este es el que se comunica con las api de terceros y las api de gmail


