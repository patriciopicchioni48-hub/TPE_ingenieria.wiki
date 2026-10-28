
> **Nota de método.** Esta iteración sigue la secuencia habitual de ADD para un sistema nuevo en un dominio conocido: (1) estructura general del sistema, (2) **estructuras que soportan la funcionalidad primaria**, (3..n) refinamiento para los atributos de calidad. La Iteración 1 cubrió el punto 1. Esta es el punto 2.

## Paso 2: Seleccionar los driver a diseñar

**Objetivo de la Iteración 2:** identificar las estructuras (módulos distribuidos en capas e interfaces preliminares) que soportan la funcionalidad primaria de Trotamundos, para poder repartir el trabajo entre los integrantes del equipo (**CRN-02**). Se pasa de la descripción genérica de la Iteración 1 a unidades concretas de implementación.

### Casos de uso primarios

El criterio es elegir como primarios los casos de uso que sostienen directamente el negocio o que tienen dificultades técnicas asociadas a un atributo de calidad.

| ID | Caso de uso | Por qué es primario | Escenarios de calidad asociados |
|:--|:--|:--|:--|
| **CU-01 / CU-03** | Consultar itinerarios y reservas | Es el "único punto de verdad" que promete el negocio. | QA-01.2, QA-01.3, QA-03 |
| **CU-08** | Obtener correos para detectar reservas | Es el principal diferenciador (carga automática). Maneja datos sensibles. | QA-04.2, QA-05 |
| **CU-10** (incluye CU-09) | Obtener actualizaciones y cancelaciones | Mantiene el itinerario vigente y tiene el requisito de 5 min. | QA-01.1, QA-04.1 |

El resto (CU-02, CU-04, CU-05 gestión manual; CU-06, CU-07 remitentes y filtros; CU-14 agencia; CU-15 analítica) se considera secundario: sus módulos los identifica otro integrante del equipo a partir de lo definido acá (ver Paso 7).

### Concerns

| ID | Concern | Estado |
|:--|:--|:--|
| **CRN-02** | Asignar y dividir el trabajo entre los miembros del equipo. | Driver de esta iteración |
| **CRN-03** (nuevo) | Que la mayoría de los módulos pueda probarse con pruebas unitarias. | Surge en el Paso 5 (se agrega al backlog) |

### Drivers a tener presentes (no se resuelven acá)

| Driver | Cómo condiciona las decisiones de esta iteración |
|:--|:--|
| QA-03 / QA-01 | Ningún módulo debe depender de estado local de la instancia. Las dependencias entre módulos deben permitir luego separar la ingesta de las consultas. |
| QA-04 | Los accesos a sistemas externos se aíslan en elementos específicos. |
| QA-05 | Se identifica desde ahora el módulo responsable de identidad y permisos. |
| QA-06 / CRN-03 | Interfaces explícitas y dependencias controladas entre módulos. |

## Paso 3: Definir que elemento del sistema voy a diseñar

Se refinan **los seis módulos definidos en la Iteración 1** (Procesamiento de correo, Gestión de reservas, Integración con terceros, Gestión de viajes, Analítica de datos y Planificador de tareas), más las **aplicaciones cliente**, mediante **descomposición en capas y elementos**. La Iteración 1 los dejó como bloques de responsabilidades sin estructura interna ni interfaces.

El orden de los pasos 2 y 3 se invierte parcialmente: primero se parte de los elementos y luego se consideran los casos de uso que cada uno debe soportar.

## Paso 4: Seleccionar conceptos y diseños (Patrones y tácticas)

Estilos, patrones y tácticas de esta iteración: estilo cliente-servidor, patrones *Layers* y *Ports & Adapters*, tácticas de modificabilidad (*Increase cohesion*, *Encapsulate*, *Restrict dependencies*), de integrabilidad (*Use an intermediary*, *Abstract common services*, *Tailor interface*) y de testabilidad (*Dependency injection*, *Abstract data sources*). Además se selecciona un componente externo (framework). El backend sigue siendo un monolito modular (ADR-01).

### Tabla de decisiones

| Decisión de diseño y ubicación | Justificación y supuestos |
|:--|:--|
| **Crear un modelo de dominio inicial** (todo el backend) | Antes de descomponer funcionalmente hay que conocer las entidades principales y sus relaciones. Si no se hace, el modelo emerge de forma ad hoc. **Alternativa descartada:** derivar módulos directo desde los casos de uso, con riesgo de entidades duplicadas entre Reservas y Viajes. |
| **Organizar el sistema en estilo cliente-servidor:** backend (monolito modular) estructurado con el patrón *Layers* (Servicios, Lógica de negocio, Datos y elementos transversales) y clientes web (SPA) y móvil que solo consumen su API | Ver los pros y contras de las alternativas más abajo. La API es el único punto de contacto de los clientes (táctica *Encapsulate*) y la separación en capas restringe quién puede usar a quién (*Restrict dependencies*). |
| **Definir los módulos por capacidad de negocio** (táctica *Increase cohesion*: redistribuir responsabilidades) **y repartir cada uno en las tres capas** | Cada módulo de la Iteración 1 reúne las responsabilidades de una misma capacidad (viajes, reservas, correo, etc.) y se reparte en las tres capas. **Alternativa descartada:** descomponer directamente por capas técnicas, sin módulos por capacidad. Cada capa mezclaría responsabilidades de todos los casos de uso (baja cohesión) y se dificultaría repartir el trabajo (CRN-02). |
| **Interfaz explícita por módulo** (táctica *Encapsulate*) **y regla de dependencias** (táctica *Restrict dependencies*) | Cada módulo oculta su implementación y solo se usa a través de su interfaz, implementada como fachada. Ningún módulo accede a los datos de otro. Reduce el acoplamiento entre módulos (QA-06) y permite probarlos de forma aislada (CRN-03). |
| **Repositorios en la capa de datos**, como intermediarios entre la lógica de negocio y la base de datos (tácticas *Use an intermediary* y *Abstract data sources*) | Aísla la persistencia y permite probar la lógica de negocio sin base de datos (CRN-03). |
| **Adaptadores para los sistemas externos** en la capa de datos (patrón *Ports & Adapters*: cada adaptador actúa como *wrapper* del sistema externo) con las tácticas *Use an intermediary*, *Abstract common services* y *Tailor interface* | Cada adaptador traduce el formato y el protocolo de un proveedor a un modelo común de Trotamundos y la lógica de negocio solo conoce ese modelo. Un proveedor nuevo (por ej., trenes) se incorpora con un adaptador nuevo (QA-06). Evita integraciones punto a punto desde cada módulo. |
| **Framework de aplicación con inyección de dependencias (inversión de control) y ORM** (componente externo) | Conecta los módulos por sus interfaces y permite sustituir dependencias por dobles de prueba (táctica *Dependency injection*, CRN-03). **Supuesto:** el framework se elige según el conocimiento del equipo. Candidatos: Spring Boot + Hibernate/JPA, NestJS + TypeORM, Django. *A confirmar por el equipo.* |

### Pros y contras de las alternativas para la estructura general

| Alternativa | Pros | Contras | Cómo afecta a la decisión |
|:--|:--|:--|:--|
| **A. Aplicación web renderizada en servidor** (web y móvil responsive) | Un único cliente que construir y mantener (se ajusta al alcance del TP).<br>No hay datos que sincronizar en el cliente.<br>Despliegue simple. | Cada vista exige un viaje al servidor, lo que dificulta QA-01.3 (< 1,4 s) en móvil.<br>El servidor gasta cómputo en generar vistas, lo que perjudica QA-03.<br>Acceso limitado a GPS y notificaciones nativas (QA-07.2).<br>La presentación queda acoplada al backend, lo que complica reutilizarlo con otros clientes (QA-04, QA-06). | Compromete tres drivers de peso (QA-01, QA-03, QA-07) a cambio de un menor costo. **Se descarta**, porque los atributos de calidad pesan más que el ahorro de alcance. |
| **B. Backend con API en capas + SPA web + aplicación móvil** (cliente-servidor) | El servidor entrega datos y no vistas, lo que favorece QA-03.<br>El móvil puede mostrar contenido desde un almacén local (QA-01.3).<br>Una API única reutilizable por varios clientes (QA-06).<br>Acceso a capacidades nativas (QA-07.2). | Dos clientes que construir y mantener.<br>Los clientes pueden mostrar datos levemente desactualizados.<br>Una sola API para dos experiencias puede resultar incómoda si estas divergen. | Es la que mejor sirve a los drivers prioritarios. Sus contras se acotan: el prototipo implementa solo el cliente web, la desactualización se controla en la Iteración 3 y, si las experiencias divergen, se evoluciona a un *Backend for Frontend* por cliente. **Se elige.** |
| **C. Backend con API en capas + una única PWA** | Un solo cliente, de bajo costo.<br>API reutilizable.<br>Puede funcionar sin conexión con un *service worker*. | Soporte desigual de notificaciones push y de capacidades nativas entre plataformas (QA-07.2).<br>Menor control del almacenamiento local y del primer despliegue en móvil. | Cumple QA-01.3 pero debilita QA-07.2, que la especificación pide de forma explícita (GPS). **Se descarta**, aunque queda como alternativa de bajo costo si el alcance lo exige. |

**Elegida: B.** Para acotar el alcance, **el prototipo implementa solo el cliente web**. El cliente móvil queda documentado en las vistas, pero no construido.

> **Pendiente de la Iteración 1:** el patrón de despliegue (*Three-Tier* + *Load-Balanced Cluster*) no se había seleccionado. Se decide en la Iteración 3, al tratar QA-03 y QA-01, que es donde se justifica.

## Paso 5: Instanciar los elementos de la arquitectura, asignar responsabilidades y definir como se relacionan esas instancias

### Tabla de decisiones de instanciación

| ID | Decisión de diseño y ubicación | Justificación |
|:--|:--|:--|
| **8** | Crear **solo un modelo de dominio inicial**, centrado en las entidades de los casos primarios | Se acelera la fase de diseño. El resto del modelo lo completa el integrante responsable de cada módulo. |
| **9** | **Mapear los casos de uso a módulos por capacidad de negocio** e incorporar dos módulos nuevos: **Usuarios y Acceso** y **Notificaciones** | El mapeo (tabla de abajo) mostró funcionalidad sin dueño: identidad y permisos (cuentas, vinculación del correo, itinerarios compartidos) y alertas al usuario (CU-10). |
| **10** | Estructurar **cada módulo del backend en tres capas**: Servicios, Lógica de negocio y Datos. Elementos transversales: seguridad, gestión de operación (logs, métricas) | Aplicación del patrón *Layers*. Las responsabilidades quedan acotadas por capa y las capas superiores usan a las inferiores, no al revés. |
| **11** | Cada módulo expone una **interfaz explícita** (implementada como fachada) y la **única forma de usarlo es a través de ella** (*Encapsulate*). Se fija la regla de dependencias (*Restrict dependencies*, tabla de abajo) | Sin esa regla los módulos se acoplan por sus detalles internos (QA-06). La regla es acíclica y se puede verificar de forma automática. Cada módulo es dueño de sus datos: ningún otro accede directamente a sus tablas. |
| **12** | Los accesos a sistemas externos se hacen mediante **adaptadores** en la capa de datos: `MailProviderAdapter`, `ProveedorAdapter` (un adaptador por tipo de proveedor, detrás de una interfaz común) y `NotificadorAdapter` | Aísla los formatos y protocolos externos (QA-04) y permite incorporar transportes nuevos sin tocar la lógica (QA-06). |
| **13** | Conectar los elementos con el **framework IoC** y asociar el **ORM** a los repositorios de la capa de datos | Permite sustituir dependencias por dobles en pruebas unitarias. Se agrega **CRN-03** al backlog. |
| **14** | **Clientes:** web SPA (vista + lógica de UI + `ApiClient`) y móvil (lo mismo + `AlmacenLocal`) | El almacén local móvil se usará para QA-01.3 (Iteración 3). Acá solo se identifica el elemento. |
| **15** | **Asignar módulos a integrantes** (tabla de asignación del Paso 6) | Resuelve CRN-02. |

### Mapeo de casos de uso a módulos

| Módulo | Casos de uso | Nota |
|:--|:--|:--|
| Gestión de viajes | CU-01, CU-03, ciclo de vida (RF-05), itinerarios compartidos | Iteración 1 |
| Gestión de reservas | CU-02, CU-04, CU-05, detalle de CU-03 | Iteración 1 |
| Procesamiento de correo | CU-08, CU-06, CU-07 | Iteración 1 |
| Integración con terceros | CU-09, CU-10, CU-14 | Iteración 1 |
| Analítica de datos | CU-15 | Iteración 1 (ADR-03) |
| Planificador de tareas | Dispara CU-08, CU-09/10 y la copia analítica | Iteración 1 |
| **Usuarios y Acceso** | Registro, autenticación, vinculación de cuentas de correo, permisos de itinerarios compartidos | **Nuevo** |
| **Notificaciones** | Alertas al usuario por cambios o cancelaciones (CU-10) | **Nuevo** |

### Regla de dependencias entre módulos (relación *usa*)

| Módulo | Puede usar solo a |
|:--|:--|
| Gestión de viajes | Gestión de reservas, Usuarios y Acceso |
| Gestión de reservas | (ninguno) |
| Procesamiento de correo | Gestión de reservas, Gestión de viajes, Usuarios y Acceso |
| Integración con terceros | Gestión de reservas, Gestión de viajes, Notificaciones |
| Notificaciones | (ninguno) |
| Planificador de tareas | Procesamiento de correo, Integración con terceros, Analítica de datos |
| Analítica de datos | (ninguno, trabaja sobre su copia de datos) |
| Usuarios y Acceso | (ninguno) |

Gestión de reservas **no** conoce a Gestión de viajes: quien necesita asociar una reserva a un viaje (Correo, Integración) lo hace llamando a ambas fachadas. Así se evita un ciclo.

## Paso 6: Dibujar las vistas arquitectonicas y registrar las decisiones arquitectonicas

Las decisiones están registradas en **ADR-04 a ADR-08** (página *ADRs*). Las vistas son borradores (*sketches*) a refinar en iteraciones siguientes.

### Vista 1: modelo de dominio inicial

```mermaid
classDiagram
    class Usuario {
        id
        nombre
        idioma
        region
    }
    class CuentaDeCorreo {
        proveedor
        estadoAutorizacion
    }
    class RemitenteSeguro {
        direccion
    }
    class FiltroDeCorreo {
        regla
    }
    class Viaje {
        id
        nombre
        fechaInicio
        fechaFin
        estado
    }
    class Reserva {
        id
        tipo
        estado
        claveExterna
        origen
    }
    class Proveedor {
        id
        tipo
        nombre
    }
    class AgenciaPreferida {
        nombre
        contacto
    }
    class AccesoCompartido {
        rol
    }
    class CambioDeProveedor {
        tipoCambio
        fecha
        detalle
    }
    class Notificacion {
        mensaje
        fecha
    }
    Usuario "1" --> "0..*" CuentaDeCorreo
    CuentaDeCorreo "1" --> "0..*" RemitenteSeguro
    CuentaDeCorreo "1" --> "0..*" FiltroDeCorreo
    Usuario "1" --> "0..*" Viaje : posee
    Viaje "1" --> "0..*" Reserva : agrupa
    Reserva "0..*" --> "1" Proveedor
    Usuario "1" --> "0..1" AgenciaPreferida
    Viaje "1" --> "0..*" AccesoCompartido
    AccesoCompartido "0..*" --> "1" Usuario : destinatario
    Proveedor "1" --> "0..*" CambioDeProveedor
    CambioDeProveedor "0..*" --> "1" Reserva : afecta
    Usuario "1" --> "0..*" Notificacion
```

`Reserva.tipo` permite incorporar trenes y autobuses sin cambiar el modelo (QA-06). La estrategia detallada de extensión se trata en una iteración posterior.

### Vista 2: módulos por capas que soportan los casos primarios

```mermaid
flowchart TB
    subgraph CL["Cliente (Web SPA / Móvil)"]
        VW["ItinerarioView"]
        AC["ApiClient"]
        LS[("AlmacenLocal - móvil")]
        VW --> AC
        AC -.-> LS
    end
    subgraph SV["Servidor: monolito modular en capas"]
        subgraph L1["Capa de servicios"]
            VC["ViajesController"]
            WC["WebhookController"]
        end
        subgraph L2["Capa de lógica de negocio - una fachada por módulo"]
            VF["ViajesFacade"]
            RF["ReservasFacade"]
            CF["CorreoFacade"]
            ITF["IntegracionFacade"]
            NF["NotificacionesFacade"]
            PS["PlanificadorService"]
        end
        subgraph L3["Capa de datos"]
            VR["ViajeRepository"]
            RR["ReservaRepository"]
            MA["MailProviderAdapter"]
            PA["ProveedorAdapter"]
            NA["NotificadorAdapter"]
        end
        XC["Transversal: AccesoFacade, gestión de operación"]
    end
    EXT1["Proveedores de correo"]
    EXT2["Proveedores de viaje y agencias"]
    EXT3["Servicios push"]
    AC --> VC
    VC --> VF
    WC --> ITF
    VF --> RF
    VF --> VR
    RF --> RR
    CF --> RF
    CF --> VF
    CF --> MA
    ITF --> RF
    ITF --> VF
    ITF --> NF
    ITF --> PA
    NF --> NA
    PS --> CF
    PS --> ITF
    MA --> EXT1
    PA --> EXT2
    NA --> EXT3
    VC -.-> XC
    WC -.-> XC
```

### Responsabilidades de los elementos

| Elemento | Capa | Responsabilidad |
|:--|:--|:--|
| `ItinerarioView` | Cliente | Muestra viajes y reservas agrupados y los actualiza. Incluye la lógica de interacción. |
| `ApiClient` | Cliente | Se comunica con la API. En móvil sincroniza con `AlmacenLocal`. |
| `AlmacenLocal` | Cliente móvil | Guarda una copia local del último itinerario. |
| `ViajesController` | Servicios | Expone `GET /viajes` y `GET /viajes/{id}` y traduce a llamadas de `ViajesFacade`. |
| `WebhookController` | Servicios | Recibe las notificaciones de cambios de los proveedores. |
| `ViajesFacade` | Negocio (Gestión de viajes) | Interfaz del módulo. Agrupa reservas en itinerarios y administra el ciclo de vida. |
| `ReservasFacade` | Negocio (Gestión de reservas) | Interfaz del módulo. Registra reservas, deduplica y aplica actualizaciones o cancelaciones. |
| `CorreoFacade` | Negocio (Procesamiento de correo) | Interfaz del módulo. Escanea buzones, aplica remitentes seguros y filtros, extrae reservas (`ExtractorDeReservas`). |
| `IntegracionFacade` | Negocio (Integración con terceros) | Interfaz del módulo. Procesa notificaciones y sondeos de proveedores y los traduce al modelo común. |
| `NotificacionesFacade` | Negocio (Notificaciones) | Interfaz del módulo. Decide y envía alertas al usuario. |
| `PlanificadorService` | Negocio (Planificador) | Dispara periódicamente el escaneo de correos, las consultas a proveedores y la copia analítica. |
| `ViajeRepository`, `ReservaRepository` | Datos | Persistencia de viajes y reservas (intermediario con la base de datos). |
| `MailProviderAdapter` | Datos | Abstrae el acceso a las APIs de los proveedores de correo. |
| `ProveedorAdapter` | Datos | Interfaz común de los adaptadores. Cada adaptador traduce el formato de su proveedor al modelo común. |
| `NotificadorAdapter` | Datos | Abstrae el envío de notificaciones push. |
| `AccesoFacade` (transversal) | Transversal | Identifica al usuario de cada solicitud y verifica permisos. El mecanismo se define en la iteración de seguridad. |

### Vista 3: secuencia de CU-01 (Consultar itinerarios)

```mermaid
sequenceDiagram
    autonumber
    actor U as Viajero
    participant V as ItinerarioView
    participant AC as ApiClient
    participant VC as ViajesController
    participant AF as AccesoFacade
    participant VF as ViajesFacade
    participant VR as ViajeRepository
    participant RF as ReservasFacade
    participant RR as ReservaRepository

    U->>V: abrir panel
    V->>AC: solicitarViajes()
    AC->>VC: GET /viajes
    VC->>AF: identificarUsuario(token)
    AF-->>VC: usuarioId
    VC->>VF: obtenerViajesActivos(usuarioId)
    VF->>VR: buscarActivosPorUsuario(usuarioId)
    VR-->>VF: viajes
    VF->>RF: obtenerReservasDeViajes(viajeIds)
    RF->>RR: buscarPorViajes(viajeIds)
    RR-->>RF: reservas
    RF-->>VF: reservas
    VF-->>VC: itinerarios
    VC-->>AC: 200 con itinerarios
    AC-->>V: itinerarios
    V-->>U: muestra viajes con sus reservas
```

### Vista 4: secuencia de CU-08 (Obtener correos para detectar reservas)

```mermaid
sequenceDiagram
    autonumber
    participant PL as PlanificadorService
    participant CF as CorreoFacade
    participant MA as MailProviderAdapter
    participant RF as ReservasFacade
    participant VF as ViajesFacade

    PL->>CF: escanearBuzon(cuentaId)
    CF->>MA: obtenerCorreosNuevos(cuentaId, desde)
    MA-->>CF: correos
    Note over CF: aplica remitentes seguros y filtros
    loop por cada correo permitido
        Note over CF: ExtractorDeReservas.extraer(correo)
        CF->>RF: registrarReservaDetectada(usuarioId, reserva)
        RF-->>CF: reservaId (deduplica por claveExterna)
        CF->>VF: asociarReserva(usuarioId, reservaId)
    end
    CF->>MA: actualizarCursor(cuentaId, hasta)
```

### Vista 5: secuencia de CU-10 (Obtener actualizaciones y cancelaciones)

```mermaid
sequenceDiagram
    autonumber
    participant P as Proveedor externo
    participant WC as WebhookController
    participant PL as PlanificadorService
    participant ITF as IntegracionFacade
    participant PA as ProveedorAdapter
    participant RF as ReservasFacade
    participant VF as ViajesFacade
    participant NF as NotificacionesFacade

    alt Proveedor con notificaciones
        P->>WC: POST /webhooks/proveedor
        WC->>ITF: procesarNotificacion(proveedor, contenido)
    else Sondeo
        PL->>ITF: consultarActualizaciones(proveedor)
        ITF->>PA: obtenerEstado(reservaExterna)
        PA->>P: consulta de estado
        P-->>PA: estado
        PA-->>ITF: cambio en modelo común
    end
    ITF->>RF: aplicarActualizacion(claveExterna, cambio)
    RF-->>ITF: reservaId
    ITF->>VF: reevaluarViaje(reservaId)
    ITF->>NF: notificarCambio(usuarioId, cambio)
```

> Estas secuencias son **síncronas y en proceso** a propósito: muestran la responsabilidad de cada elemento. La asincronía, la mensajería y los tiempos se diseñan en la Iteración 3.

### Interfaces preliminares (identificadas a partir de las secuencias)

| Elemento | Método | Descripción |
|:--|:--|:--|
| `ViajesController` | `GET /viajes`, `GET /viajes/{id}` | API pública para los clientes. |
| `ViajesFacade` | `obtenerViajesActivos(usuarioId)` | Devuelve los viajes no archivados del usuario con sus reservas. |
| `ViajesFacade` | `asociarReserva(usuarioId, reservaId)` | Agrega la reserva a un viaje existente o crea uno nuevo. |
| `ViajesFacade` | `reevaluarViaje(reservaId)` | Recalcula estado y fechas del viaje tras un cambio. |
| `ReservasFacade` | `obtenerReservasDeViajes(viajeIds)` | Devuelve las reservas de los viajes indicados. |
| `ReservasFacade` | `registrarReservaDetectada(usuarioId, reserva)` | Guarda una reserva evitando duplicados por `claveExterna`. |
| `ReservasFacade` | `aplicarActualizacion(claveExterna, cambio)` | Aplica una actualización o cancelación. |
| `CorreoFacade` | `escanearBuzon(cuentaId)` | Revisa los correos nuevos de una cuenta y registra las reservas detectadas. |
| `IntegracionFacade` | `procesarNotificacion(proveedor, contenido)` | Procesa un cambio notificado por un proveedor. |
| `IntegracionFacade` | `consultarActualizaciones(proveedor)` | Consulta cambios a un proveedor que no notifica. |
| `ProveedorAdapter` | `obtenerEstado(reservaExterna)` | Devuelve el estado actual en el modelo común. |
| `MailProviderAdapter` | `obtenerCorreosNuevos(cuentaId, desde)` | Lee correos nuevos con la autorización de la cuenta. |
| `NotificacionesFacade` | `notificarCambio(usuarioId, cambio)` | Envía una alerta al usuario. |
| `AccesoFacade` | `identificarUsuario(token)` | Devuelve el usuario asociado a una solicitud. |

### Asignación de trabajo (CRN-02)

El arquitecto identificó los módulos de los casos primarios. Otro integrante identifica los de los secundarios, con estas interfaces como guía.

| Módulo | Casos de uso | Integrante (a completar) | Depende de |
|:--|:--|:--|:--|
| Gestión de reservas | CU-02, CU-04, CU-05 | Integrante A | (ninguno) |
| Gestión de viajes | CU-01, CU-03, RF-05 | Integrante B | Reservas, Acceso |
| Procesamiento de correo | CU-08, CU-06, CU-07 | Integrante C | Reservas, Viajes, Acceso |
| Integración con terceros | CU-09, CU-10, CU-14 | Integrante D | Reservas, Viajes, Notificaciones |
| Usuarios y Acceso, Notificaciones | Soporte | Integrante A o B | (ninguno) |
| Planificador, Analítica de datos | CU-15 | Integrante C o D | Correo, Integración |
| Clientes (web, móvil) | CU-01 | Integrante B | API |

### Contratos para el desarrollo guiado por especificaciones

- `specs/api/openapi.yaml`: `GET /viajes` y `GET /viajes/{id}`.
- `specs/modulos/`: un archivo por fachada con los métodos de la tabla de interfaces.
- Prueba automática de la regla de dependencias entre módulos (por ejemplo con una herramienta de verificación de arquitectura del lenguaje elegido).

## Paso 7: Analizar el diseño y el cumplimientos de los driver seleccionados en esta iteración

**Criterio de "completamente abordado" (*definition of addressed*):** el driver tiene módulos identificados en todas las capas involucradas, una secuencia que lo muestra y interfaces preliminares, y los decisores no esperan nuevas decisiones estructurales para él.

### Estado de los drivers (tablero)

| Driver | Estado | Decisiones tomadas durante la iteración |
|:--|:--|:--|
| **CU-01 / CU-03** | **Completamente abordado** | Módulos en todas las capas (`ViajesController`, `ViajesFacade`, `ReservasFacade`, repositorios), secuencia (Vista 3) e interfaces preliminares. |
| **CU-08** | Parcialmente abordado | `CorreoFacade`, `MailProviderAdapter` y secuencia (Vista 4). Falta decidir cómo se extraen las reservas (plantillas, reglas o modelos) y la vinculación autorizada del buzón. |
| **CU-10 (CU-09)** | Parcialmente abordado | `IntegracionFacade`, `ProveedorAdapter` y secuencia (Vista 5). Falta el diseño asíncrono (Iteración 3) y el detalle de adaptadores por proveedor. |
| **CRN-02** | Parcialmente abordado | Tabla de asignación por módulo. Faltan los nombres y los módulos de los casos secundarios. |
| **CRN-03** (nuevo) | Parcialmente abordado | IoC e interfaces explícitas. Falta definir la estrategia de pruebas por capa. |
| QA-06 Evolucionabilidad | Parcialmente abordado | Interfaces explícitas, regla de dependencias, adaptadores por tipo de proveedor. Falta formalizar los contratos. |
| QA-04 Interoperabilidad | Parcialmente abordado | Adaptadores con un modelo común (*Tailor interface*, *Abstract common services*). Falta el detalle por proveedor. |
| QA-05 Seguridad y privacidad | Parcialmente abordado | Módulo Usuarios y Acceso y `AccesoFacade` identificados. Sin mecanismos todavía. |
| QA-01.1, QA-01.2, QA-01.3, QA-03 | Parcialmente abordado (sin cambios) | Sin decisiones relevantes: es necesario conocer los elementos que participan en los casos de uso asociados, ya identificados acá. Se tratan en la Iteración 3. |
| QA-02 Disponibilidad | No abordado | Sin decisiones relevantes. Se trata en la Iteración 4. |
| QA-07 Usabilidad e internacionalización | No abordado | Solo se identificó el elemento `AlmacenLocal` en móvil. |
| CRN-01 Estructura general | Completamente abordado | Quedó completa con la estructura en capas (*Layers*). |

### Preguntas reflexivas (supuestos y riesgos)

Se cuestionan los supuestos de las decisiones de esta iteración. Los riesgos se formulan con la forma *"condición; podría consecuencia"*.

| Riesgo o supuesto | Mitigación prevista |
|:--|:--|
| El equipo todavía no confirmó el framework; **podría obligar a rehacer** la forma de conectar módulos y persistir. | Confirmarlo antes de empezar el prototipo (ADR-08). |
| `ExtractorDeReservas` no tiene estrategia definida; **podría concentrar** la mayor incertidumbre técnica de CU-08. | Prototipar el extractor con 2 o 3 formatos de correo reales. |
| Los módulos Usuarios y Acceso y Notificaciones no estaban en la Iteración 1; **podrían alterar** las estimaciones y las asignaciones. | Revisar la asignación (CRN-02) con todo el equipo. |
| CU-08 y CU-10 llaman a Reservas y Viajes de forma síncrona; **podrían acoplar** los tiempos de la ingesta con las consultas. | Mensajería asíncrona en la Iteración 3. |
| Sin verificación automática de la regla de dependencias; **podría erosionarse** la modularidad con el tiempo. | Prueba de arquitectura en el prototipo (Spec-driven). |
| Se asume un cliente web SPA. Si el equipo prefiere renderizado en servidor, cambian los tiempos de QA-01.2. | Confirmar con el equipo (ADR-04). |

### ¿Hace falta otra iteración?

Sí. Hoja de ruta propuesta, guiada por riesgo:

| Iteración | Objetivo | Drivers |
|:--|:--|:--|
| 3 | Ejecución, ingesta y lecturas a escala | QA-01.1, QA-01.2, QA-01.3, QA-03 |
| 4 | Tolerancia a fallas | QA-02 |
| 5 | Contratos, adaptadores y evolución | QA-04, QA-06, CU-09/CU-10 |
| 6 | Seguridad, internacionalización y requerimiento avanzado (Opción A o B) | QA-05, QA-07, módulo avanzado |