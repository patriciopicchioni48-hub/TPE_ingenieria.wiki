## ADD Iteración 4: Diseño del Módulo Avanzado de Recomendaciones

### Paso 2: Seleccionar los drivers a diseñar
**Objetivo de la Iteración 4:** Integrar el módulo avanzado de Sistema de Recomendación para sugerir alternativas de alojamiento, transporte y rutas basadas en el historial del usuario. El diseño debe garantizar la implementación del mecanismo *Human-in-the-loop* sin degradar los tiempos de respuesta de la plataforma (**QA-01**) ni comprometer la escalabilidad de la base de datos operativa (**QA-03**).

*   **RF (Sistema de Recomendación):** Módulo analítico predictivo con *feedback* continuo del usuario.
*   **QA-01.2 (Rendimiento Web/Móvil):** Mantener el tiempo de respuesta menor a 800ms / 1.4s, evitando que el cálculo de recomendaciones bloquee la visualización del itinerario.
*   **QA-03 (Escalabilidad):** Soportar los cálculos analíticos para 2 millones de usuarios activos semanales.
*   **QA-06 (Evolucionabilidad):** Diseñar el módulo para que el algoritmo de recomendación pueda ser sustituido o mejorado en el futuro sin reescribir el núcleo del sistema.

### Paso 3: Definir qué elemento del sistema voy a diseñar
Se diseñará el nuevo subsistema lógico de **Recomendaciones Inteligentes** dentro del Monolito Modular. Esto impacta en:
1. La capa de presentación (UI) para recolectar el *feedback* del usuario (*Human-in-the-loop*).
2. El enrutamiento de eventos mediante el *Message Broker* (instanciado en la Iteración 3) para comunicar el historial de viajes al nuevo módulo.
3. La estrategia de persistencia específica para almacenar perfiles de usuario, vectores de preferencias y recomendaciones pre-calculadas.

### Paso 4: Seleccionar conceptos y diseños (Comparativa Arquitectónica)
Para satisfacer el objetivo y los drivers de escalabilidad y rendimiento, se plantean tres alternativas de diseño para el motor de recomendación:

| Alternativa | Descripción Técnica | Análisis frente a los Drivers (Pros / Contras) |
| :--- | :--- | :--- |
| **A. Cálculo Síncrono en Tiempo Real (Base Transaccional)** | El módulo consulta la base de datos relacional maestra (PostgreSQL) y ejecuta el algoritmo predictivo al momento en que el usuario ingresa a la aplicación. | **Pros:** Arquitectura muy simple, sin datos duplicados ni consistencia eventual.<br>**Contras:** Penaliza severamente el **QA-01** (Rendimiento). El cálculo algorítmico bloquea el hilo HTTP y excede el límite de 800ms. Compite por recursos con la base transaccional, degradando la operatividad global (**QA-03**). |
| **B. Módulo Asíncrono con Persistencia Optimizada Independiente** | El motor escucha eventos de usuario a través del *Message Broker*, pre-calcula recomendaciones en segundo plano y las guarda en una base de datos optimizada (ej. NoSQL de Grafos o Documentos). | **Pros:** Protege el **QA-01** (las recomendaciones ya están listas y la lectura es inmediata). Aísla la carga de procesamiento protegiendo a la base PostgreSQL maestra (**QA-03**).<br>**Contras:** Introduce consistencia eventual y aumenta la complejidad de infraestructura al sumar un nuevo motor de base de datos. |
| **C. Microservicio Externo Serverless** | Extraer el recomendador del monolito y desplegarlo como una función Serverless (ej. AWS Lambda) escrita en Python. | **Pros:** Escalabilidad de cómputo algorítmico totalmente aislada y uso de ecosistema nativo de IA (Python).<br>**Contras:** Rompe la decisión arquitectónica fundamental (ADR-01: Monolito Modular), introduciendo llamadas de red costosas e incrementando exponencialmente el acoplamiento distribuido. |

**Decisión (ADR-09): Se selecciona la Alternativa B.**
*Justificación:* El cálculo de recomendaciones es intensivo en CPU y memoria. Separar este procesamiento en el tiempo (ejecución asíncrona) utilizando el *Message Broker* existente permite pre-calcular los datos sin bloquear al usuario, satisfaciendo el estricto requerimiento de latencia (QA-01). El esquema *Human-in-the-loop* se gestionará como un flujo rápido de escritura: el usuario acepta o rechaza una sugerencia, se emite un evento ligero a la cola, y el motor actualiza los pesos algorítmicos en segundo plano. Se asume el *trade-off* de mayor complejidad operativa por la incorporación de un esquema de persistencia propio para este módulo.

### Paso 5: Instanciar los elementos de la arquitectura y asignar responsabilidades

| Elemento | Capa | Responsabilidad |
| :--- | :--- | :--- |
| `RecomendacionController` | Servicios | Expone `GET /recomendaciones` (lectura rápida) y `POST /recomendaciones/{id}/feedback` para capturar la interacción (*Human-in-the-loop*). |
| `RecomendacionesFacade` | Negocio | Interfaz del módulo. Recibe las interacciones de la UI y publica eventos de ajuste de pesos en el *Message Broker*. |
| `MotorRecomendacionWorker` | Negocio (Fondo) | Suscrito al *Message Broker*. Lee eventos de "Viaje finalizado" o "Feedback recibido", ejecuta el algoritmo (ej. filtrado colaborativo) y actualiza los perfiles de usuario de forma asíncrona. |
| `RecomendacionRepository` | Datos | Intermediario exclusivo para guardar y leer rápidamente las recomendaciones pre-calculadas y los grafos de preferencias del usuario. |

**Actualización de la Regla de Dependencias:**
El módulo de *Recomendaciones* no debe consultar síncronamente al módulo de *Gestión de Viajes* para no acoplarlos. Se nutrirá de los datos consumiendo pasivamente los eventos (ej. `ViajeCreadoEvent`) que *Gestión de Viajes* y *Analítica de Datos* publiquen en el *Message Broker*.

### Paso 6: Dibujar las vistas arquitectónicas

**Vista 6: Secuencia de Recomendación y Feedback (*Human-in-the-loop*)**
Esta vista demuestra cómo se desacopla la lectura rápida (cumpliendo QA-01) del procesamiento algorítmico pesado, utilizando el Broker de la Iteración 3.

```mermaid
sequenceDiagram
    autonumber
    actor U as Viajero
    participant AC as ApiClient (UI)
    participant RC as RecomendacionController
    participant RF as RecomendacionesFacade
    participant Broker as Message Broker (Cola)
    participant Motor as MotorRecomendacionWorker
    participant RR as RecomendacionRepository

    Note over U, RR: 1. Lectura inmediata de sugerencias pre-calculadas
    U->>AC: Ingresa al panel de Viaje
    AC->>RC: GET /recomendaciones
    RC->>RF: obtenerSugerencias(usuarioId)
    RF->>RR: leerPrecalculadas(usuarioId)
    RR-->>RF: Lista de recomendaciones
    RF-->>RC: Sugerencias
    RC-->>AC: HTTP 200 (Tiempo < 800ms)
    AC-->>U: Muestra alternativas de alojamiento/transporte
    
    Note over U, RR: 2. Flujo Human-in-the-loop (Ajuste asíncrono)
    U->>AC: Rechaza sugerencia (Click "No me interesa")
    AC->>RC: POST /recomendaciones/123/feedback {accion: "rechazar"}
    RC->>RF: registrarFeedback(usuarioId, recomendacionId, "rechazar")
    RF->>Broker: Encola evento [FeedbackUsuarioEvent]
    Broker-->>RF: ACK (Aceptado)
    RF-->>RC: HTTP 202 (Procesando)
    RC-->>AC: UI se actualiza inmediatamente
    
    Note over Broker, RR: 3. Recálculo en Background
    Broker->>Motor: Consume [FeedbackUsuarioEvent]
    Motor->>RR: Carga perfil de preferencias actual
    Note over Motor: Algoritmo penaliza la categoría rechazada
    Motor->>RR: Actualiza pesos del usuario y nuevas sugerencias
```

### Paso 7: Analizar el diseño y el cumplimiento de los drivers

| Driver / ID | Decisiones de Diseño Tomadas durante la Iteración 4 | Estado |
| :--- | :--- | :--- |
| **RF — Recomendaciones** | Se diseñó un módulo dedicado que soporta el ciclo completo: entrega de sugerencias y recolección de *feedback* (*Human-in-the-loop*) para afinar el modelo de forma continua. | **Abordado** |
| **QA-01 — Rendimiento** | Al pre-calcular las recomendaciones asincrónicamente y servirlas desde una persistencia optimizada, la API HTTP (`GET /recomendaciones`) resuelve en tiempos mínimos, protegiendo los límites de 800ms. | **Abordado** |
| **QA-03 — Escalabilidad** | La separación computacional a través del *Message Broker* asegura que el cálculo intensivo de algoritmos no sature el *pool* de conexiones de la base de datos maestra (PostgreSQL) durante los picos de tráfico. | **Abordado** |
| **QA-06 — Evolucionabilidad** | El encapsulamiento detrás de `RecomendacionesFacade` y `MotorRecomendacionWorker` permite cambiar el algoritmo interno (de heurística simple a *Machine Learning* avanzado) sin alterar el contrato con los clientes web o móviles. | **Abordado** |