# Objetivo de la iteración 1 

En este apartado de la wiki, desarrollaremos la primera iteración, en la cuál se basa en **desarrollar el motor del sistema**, donde se realizaran y detallaran los aspectos más importantes de la arquitectura del software a resolver, y a medida que se vaya avanzando con las iteraciones, se va a ir refinando los componentes, pero en esta primera iteración, solo vamos a resolver los driver de más alta prioridad.

# Pasos de Attribute-Driven Design (ADD)

## Paso 1: Definir el objetivo de la iteracion
Lo que se va a diseñar en esta iteración es el **Sistema completo de trotamundo.**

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
que satisfaga esos atributos de calidad. El patron de diseño que vamos a utilizar para diseñar este sistema es **LA ARQUITECTURA DE MICROSERVICIOS**, ya que es ideal a la hora de tener ese pico de usuarios, lo cual garantiza una buena escalabilidad. Con esta arquitectura le damos prioridad a la escalabilidad e modificabilidad, pero se deja en segundo plano la performance, ya que usar microservicios tiene su costo de performance, pero con el sistema que estamos desarrollando, se busca que este disponible y no se caiga cuando haya picos de usuarios.

Las tácticas que voy usar para satisfacer los QA van a ser las siguientes: 

* Para el QA de **Escalabilidad** se utilizará la táctica de:
 **AUMENTAR LA CAPACIDAD DE PROCESAMIENTO**, más especifico el procesamiento en paralelo, esto nos asegura de que si hay un pico de usuarios, el sistema va a aumentar la capacidad de procesamiento para que el mismo no se caiga.
* Para el QA de **Disponibilidad** se utiliará la táctica de: 
 **EL PING O MONITOREO DE ESTADO**, para ver el estado de los nodos antes que ocurra algún fallo.
* Para el QA de **Interoperabilidad** se utilizará la tactica de:
 **API ESTANDAR**, que esta me permite comunicar correctamente con otras apis, como la de los aeropuertos o las de los gmail.

## Paso 5: Intanciar los elementos de la arquitectura, asignar responsabilidades y definir como se relacionan esas instancias 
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

## Paso 6:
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

    CLIENT -->|"1. HTTPS / REST (JSON)"| GW
    GW -->|"2. HTTP/REST interno (Sincrónico)"| CTRL
    CTRL -->|"3. HTTP/REST interno (Sincrónico)"| ROUTER
    ROUTER -->|"4a. HTTP/REST interno"| ADAPT_3RD
    ROUTER -->|"4b. Cola de Mensajes"| ADAPT_MAIL
    ADAPT_3RD -->|"5a. HTTPS / REST (JSON)"| EXT_APIS
    ADAPT_MAIL -->|"5b. IMAP / OAuth2"| EXT_MAIL
```