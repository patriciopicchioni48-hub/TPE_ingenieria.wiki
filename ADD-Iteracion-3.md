## Paso 2: Seleccionar los drivers a diseñar

**Objetivo de la Iteración 3:** Garantizar la alta disponibilidad del sistema (**QA-02**) frente a caídas de infraestructura o fallas parciales, y dotar a la plataforma de robustez, tolerancia a fallos y resiliencia (**QA-04.1**, **QA-01.1**) ante interrupciones, latencia elevada o caídas en los sistemas externos de transporte, proveedores de correo y servicios de terceros.

* **QA-02 (Disponibilidad):** Máximo 5 minutos de inactividad no planificada por mes, asegurando la continuidad operativa del panel de control y la consulta de itinerarios (CU-01, CU-03).
* **QA-04.1 y QA-01.1 (Interoperabilidad, Rendimiento y Latencia con terceros):** Asegurar que las fallas o lentitudes en las APIs externas (aerolíneas, hoteles, agencias) no degraden el rendimiento general de Trotamundos ni provoquen la caída en cascada del sistema, cumpliendo con los plazos de actualización previstos (QA-01.1).

---

## Paso 3: Definir qué elemento del sistema voy a diseñar

En esta iteración 3, profundizamos en los mecanismos de resiliencia y la infraestructura operativa del monolito modular, enfocándonos específicamente en:

1. **El subsistema de Integración con Terceros y su estrategia de resiliencia** (aislamiento de fallos externos).
2. **La capa de infraestructura y despliegue de alta disponibilidad** (balanceo de carga, redundancia de instancias y persistencia tolerante a fallos).
3. **El procesamiento asíncrono y la gestión de colas** para las tareas de sincronización e ingesta de correos, desacoplando los flujos críticos de las respuestas de servicios externos inestables.

---

---

### Paso 4: Seleccionar conceptos y diseños para satisfacer los drivers seleccionados 

Para satisfacer los requerimientos de disponibilidad y resiliencia ante proveedores externos poco confiables, se evalúan las siguientes alternativas de diseño:

#### Alternativa A: Comunicación Síncrona Directa y Bloqueante

Las peticiones hacia las aerolíneas, hoteles o servicios de correo se realizan de forma directa y síncrona mediante llamadas HTTP desde los hilos de la aplicación web.

* *Análisis frente a QA-04.1 / QA-01.1:* Si un proveedor externo experimenta latencia extrema o cae, los hilos del servidor de Trotamundos se bloquean esperando la respuesta. Esto agota el pool de conexiones, genera una reacción en cadena (*thread starvation*) y provoca que la aplicación completa deje de responder, incumpliendo gravemente **QA-02** (Disponibilidad).

#### Alternativa C: Caché Local Agresiva y Respuestas de Respaldo (Estrategia *Cache-First*)

Se implementa una capa de caché distribuida de alta velocidad (como Redis) para almacenar todas las respuestas de las APIs de los proveedores externos. Ante una falla o latencia de un tercero, el sistema responde directamente con el último dato disponible en caché sin intentar comunicarse con el exterior.

* *Análisis frente a QA-01.1 (Rendimiento y Latencia):* Ofrece tiempos de respuesta excelentes en las consultas de lectura, ya que evita por completo el acceso a redes externas lentas.
* *Por qué se descarta:*
1. **Problemas críticos de consistencia:** En un dominio de gestión de viajes, mostrar información desactualizada (por ejemplo, omitir una cancelación de vuelo o un cambio de horario notificado por la aerolínea en CU-10) puede provocar que el usuario pierda su vuelo o sufra graves inconvenientes.
2. **Limitaciones en operaciones de escritura:** La caché solo resuelve consultas de lectura. No soluciona el problema de las tareas pesadas en segundo plano (como el procesamiento masivo de correos de la bandeja de entrada) ni protege al sistema ante fallos cuando el usuario intenta realizar acciones transaccionales directas.
3. **Vulnerabilidad ante expiración:** Si la caché expira y el proveedor externo continúa caído, la primera solicitud que intente refrescar el dato volverá a impactar directamente contra el sistema externo bloqueando los hilos de ejecución.



#### Alternativa B: Desacoplamiento Asíncrono, Patrón Circuit Breaker y Reintentos con Backoff Exponencial (Seleccionada)

Se introduce un *Message Broker* (ej. RabbitMQ o Redis Streams) para manejar las tareas de sincronización de forma asíncrona, combinándolo con el patrón **Circuit Breaker** (Cortacircuito) y políticas de reintento inteligente en el módulo de *Integración con Terceros*.

* *Análisis frente a QA-04.1 / QA-01.1:* Cuando un servicio externo falla repetidamente, el *Circuit Breaker* abre el circuito y evita enviar nuevas peticiones que agoten recursos, degradando la funcionalidad de forma controlada sin afectar el núcleo del sistema. Las operaciones de sincronización pesadas se encolan y se procesan en segundo plano de manera asíncrona.
* *Análisis frente a QA-02 (Disponibilidad):* Al aislar las fallas externas y utilizar múltiples instancias del monolito modular detrás de un balanceador de carga con una base de datos de alta disponibilidad (Master-Standby con failover automático), se asegura que el impacto de cualquier proveedor externo sea nulo sobre la disponibilidad global de la plataforma.

**Conclusión:** Se selecciona la **Alternativa B**, ya que garantiza el aislamiento robusto de fallos externos, protege la disponibilidad del sistema y mantiene una correcta sincronización de datos sin depender exclusivamente de estados cacheados obsoletos.

---

## Paso 5: Instanciar los elementos de la arquitectura, asignar responsabilidades y definir interacciones

### Tabla de Decisiones de Diseño

| ID | Decisión de Diseño | Ubicación | Decisión | Justificación |
| --- | --- | --- | --- | --- |
| **8** | **Incorporar un Broker de Mensajes para operaciones asíncronas** | Infraestructura de comunicación entre *Planificador de tareas*, *Procesamiento de correo*, *Integración con terceros* y *Gestión de reservas* | Utilizar un sistema de colas de mensajes (Message Broker) para procesar de forma asíncrona la ingesta de correos y las sincronizaciones con APIs externas. | Evita que las tareas pesadas o lentas bloqueen los hilos de atención al usuario y protege el sistema ante picos de tráfico en las integraciones externas. Responde a **QA-01.1** y **QA-02**. |
| **9** | **Implementar el Patrón Circuit Breaker** | Módulo *Integración con Terceros* | Integrar una política de cortacircuito en las llamadas HTTP hacia proveedores externos (aerolíneas, hoteles, agencias). | Si un proveedor externo presenta caídas o latencia crítica, el circuito se abre temporalmente, evitando el agotamiento de recursos del servidor y protegiendo la disponibilidad general del sistema (**QA-02**). |
| **10** | **Estrategia de Reintentos con Exponential Backoff y Jitter** | Módulo *Integración con Terceros* y *Planificador de tareas* | Configurar reintentos automáticos progresivos con intervalos aleatorios (*jitter*) ante fallos transitorios de red o de APIs externas. | Permite recuperar operaciones fallidas sin saturar los servicios de los proveedores externos cuando estos comienzan a recuperarse de una caída. |
| **11** | **Redundancia Activa y Base de Datos con Failover** | Infraestructura general de despliegue | Desplegar múltiples instancias del monolito modular detrás de un balanceador de carga y configurar una base de datos PostgreSQL con replicación primaria-secundaria (*Master-Standby*). | Garantiza el cumplimiento de **QA-02** (máximo 5 minutos de inactividad mensual), permitiendo que si una instancia del servidor o el nodo primario de base de datos falla, el tráfico sea redirigido automáticamente sin interrupción perceptible para el usuario. |

### Responsabilidades y Comunicaciones Resultantes (Actualización)

| Módulo / Componente | Responsabilidad Adicional en la Iteración 3 | Comunicaciones / Interacciones |
| --- | --- | --- |
| **Integración con Terceros** | Gestionar los estados del *Circuit Breaker*, aplicar reintentos con *Backoff* y manejar respuestas de *fallback* ante caídas de proveedores. | Proveedores externos, *Gestión de reservas*, *Message Broker*. |
| **Message Broker (Cola de Mensajes)** | Encolar, persistir temporalmente y despachar eventos asíncronos de sincronización y escaneo de correo. | *Planificador de tareas*, *Procesamiento de correo*, *Integración con Terceros*. |
| **Capa de Infraestructura (Balanceador + DB Replicada)** | Distribuir el tráfico entrante de clientes web/móvil y asegurar la persistencia tolerante a fallos. | Clientes (Web / Móvil), Instancias del Monolito Modular, Base de Datos Primaria/Secundaria. |

---

## Paso 6: Dibujar las vistas arquitectonicas y registrar las decisiones arquitectonicas

Vista de despliegue y flujo de resiliencia, mostrando cómo interactúan los componentes de alta disponibilidad y el aislamiento ante fallos externos:

```mermaid
graph TD
    A[Clientes Web / Móvil] -->|Distribución de tráfico QA-02| B[Balanceador de Carga]
    B --> C1[Instancia 1]
    B --> C2[Instancia 2]
    
    subgraph Monolito Modular - Múltiples Réplicas
        C1
        C2
    end

    C1 & C2 -->|Procesamiento Asíncrono| D[Message Broker - Colas]
    D --> E[Integración con 3ros]
    E -->|Circuit Breaker| F[APIs Externas: Aerolíneas / Hoteles]
    
    C1 & C2 -->|Persistencia| G[(PostgreSQL Master)]
    G -->|Replicación| H[(PostgreSQL Standby)]
```
--- 

Vista de Estados (State Machine / Dynamic View)
(Complementa el Patrón Circuit Breaker)

Para documentar formalmente la resiliencia en el módulo de Integración con Terceros, es crítico mostrar cómo transiciona la comunicación con un proveedor externo ante caídas y recuperaciones.

```mermaid
stateDiagram-v2
    [*] --> CLOSED : Operación Normal
    
    CLOSED --> OPEN : Fallos superan el umbral (Tasa de error > X%)
    note right of OPEN : Corta llamadas externas.\nDevuelve Fallback inmediato.\nEvita Thread Starvation.
    
    OPEN --> HALF_OPEN : Expira tiempo de espera (Sleep Window)
    
    HALF_OPEN --> CLOSED : Peticiones de prueba exitosas
    HALF_OPEN --> OPEN : Petición de prueba falla
```
---

Vista de Secuencia y Procesamiento de Eventos (Asíncrono y Tolerante a Fallos): 
Esta vista detalla la interacción dinámica entre los componentes del sistema cuando se produce una sincronización o actualización de reservas con proveedores externos. Su objetivo principal es demostrar cómo el desacoplamiento asíncrono y el Circuit Breaker evitan bloqueos en los hilos de atención al usuario, cumpliendo con los requerimientos de latencia (QA-01.1) y disponibilidad general de la plataforma (QA-02).

```mermaid 
sequenceDiagram
    autonumber
    actor Planificador as Planificador de Tareas / Usuario
    participant GM as Módulo de Gestión / API
    participant Broker as Message Broker (Cola)
    participant Worker as Worker de Integración
    participant CB as Circuit Breaker
    participant Ext as Proveedor Externo (API Aerolínea/Hotel)

    Planificador->>GM: Dispara solicitud de sincronización / actualización
    GM->>Broker: Encola evento de sincronización (Async)
    Broker-->>GM: Confirma encolamiento (HTTP 202 Accepted)
    GM-->>Planificador: Operación registrada en segundo plano
    
    Note over Broker, Worker: Procesamiento Asíncrono (Desacoplado de la UI)
    
    Broker->>Worker: Despacha evento de sincronización
    Worker->>CB: Solicita datos o estado de reserva
    
    alt Circuit Breaker en Estado CLOSED / HALF-OPEN
        CB->>Ext: Realiza petición HTTP estándar
        alt Éxito en la respuesta
            Ext-->>CB: Datos de reserva actualizados
            CB-->>Worker: Respuesta exitosa
            Worker->>GM: Actualiza base de datos local (Master)
        else Error de Red / Timeout del Proveedor
            Ext--xCB: Falla o latencia extrema (> umbral)
            CB-->>Worker: Excepción capturada / Registro de fallo
            Worker->>Broker: Reencola evento aplicando Exponential Backoff + Jitter
        end
    else Circuit Breaker en Estado OPEN
        CB-->>Worker: Retorna Fallback inmediato (Fast Fail)
        Worker->>GM: Conserva estado anterior / Evita agotamiento de recursos
    end
```

---

### Decisiones Arquitectónicas Registradas (ADR - Resumen)

* **ADR-03-01:** Uso de *Circuit Breaker* obligatorio en todas las llamadas de salida a proveedores externos para mitigar fallos en cascada.
* **ADR-03-02:** Desacoplamiento de la ingesta de correos y actualización de reservas mediante colas de mensajes asíncronas para preservar la latencia de respuesta al usuario web y móvil.
* **ADR-03-03:** Despliegue en modo *Active-Active* de la aplicación monolítica modular detrás de un balanceador de carga con persistencia relacional en alta disponibilidad.

---

## Paso 7: Analizar el diseño y el cumplimientos de los driver seleccionados en esta iteración

| Driver / ID | Decisiones de Diseño Tomadas durante la Iteración 3 | Estado |
| --- | --- | --- |
| **QA-02 — Disponibilidad** | Se diseñó una infraestructura con redundancia activa (*Active-Active*), balanceo de carga, failover de base de datos y aislamiento de fallos externos mediante *Circuit Breaker* y colas de mensajes, asegurando el límite operativo de inactividad menor a 5 minutos mensuales. | **Abordado** |
| **QA-04.1 — Interoperabilidad (Terceros)** | Se implementó el patrón *Circuit Breaker*, políticas de reintento con *Exponential Backoff* y manejo de caídas de proveedores para que la interoperabilidad externa no comprometa la estabilidad del sistema. | **Abordado** |
| **QA-01.1 — Rendimiento y latencia (Actualizaciones)** | Se trasladó el procesamiento de actualizaciones y consultas externas masivas a un modelo asíncrono mediante un *Message Broker*, liberando los hilos de atención al usuario y cumpliendo con la ventana máxima de actualización. | **Abordado** |

---

### Conclusión y Próximos Pasos de la Iteración 3

La incorporación de tácticas de resiliencia (como *Circuit Breaker* y colas asíncronas) junto con una infraestructura tolerante a fallos permite a Trotamundos mitigar los riesgos derivados de la inestabilidad de los sistemas externos de transporte y correo, blindando la disponibilidad general de la plataforma.

* **Próximos Pasos (Iteración 4):** Enfocar el diseño en **Seguridad y Privacidad (QA-05)** para el acceso cifrado a las bandejas de correo electrónico, gestión de tokens OAuth con proveedores de correo y encriptación de datos sensibles de los viajeros en reposo y tránsito.