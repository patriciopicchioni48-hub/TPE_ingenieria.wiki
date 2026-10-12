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

## Paso 6:
graph TD
    classDef client fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef gateway fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    classDef core fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    classDef external fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px;

    subgraph Clientes [" Clientes Externos "]
        WEB["Usuario Web (Navegador)"]:::client
        MOB["Usuario Mobile (App iOS / Android)"]:::client
    end

    subgraph Trotamundos [" Sistema Trotamundos (Estructura Macro) "]
        GW["1. API Gateway / Autenticador\n(Punto de entrada HTTPS/REST)"]:::gateway
        CTRL["2. Controlador de Carga\n(Rate Limiter / Concurrencia)"]:::core
        ROUTER["3. Enrutador de Servicios\n(Dispatcher / Router)"]:::core
        ADAPT_3RD["4. Adaptador APIs Terceros\n(REST / JSON)"]:::core
        ADAPT_MAIL["5. Adaptador de Correo\n(IMAP / OAuth2)"]:::core
    end

    subgraph Externos [" Sistemas Externos "]
        EXT_APIS["APIs de Proveedores\n(Aerolíneas, Hoteles, Transportes)"]:::external
        MAIL_PROV["Servidores de Mail\n(Gmail, Outlook, etc.)"]:::external
    end

    WEB -->|"1. HTTP / REST (JSON)"| GW
    MOB -->|"1. HTTP / REST (JSON)"| GW
    GW -->|"2. HTTP / gRPC interno"| CTRL
    CTRL -->|"3. HTTP / gRPC interno"| ROUTER
    ROUTER -->|"4a. Peticiones de reservas/vuelos"| ADAPT_3RD
    ROUTER -->|"4b. Órdenes de sincronización"| ADAPT_MAIL
    ADAPT_3RD <-->|"5a. REST / JSON"| EXT_APIS
    ADAPT_MAIL <-->|"5b. IMAP / OAuth2 (Asíncrono)"| MAIL_PROV