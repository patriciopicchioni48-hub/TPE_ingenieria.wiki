## ADD Iteración 5: Diseño de Seguridad, Autenticación y Privacidad

### Paso 2: Seleccionar los drivers a diseñar
**Objetivo de la Iteración 5:** Definir los mecanismos de seguridad perimetral e interna del sistema para garantizar la privacidad de los datos de los usuarios, el acceso controlado a funcionalidades compartidas y la autorización segura para la lectura de correos electrónicos externos.

*   **QA-05 (Seguridad y Privacidad):** Proteger la información personal, asegurar el acceso autorizado al correo y garantizar que los itinerarios compartidos solo sean visibles por las personas designadas.
*   **CU-08 (Obtener correos):** Requiere un mecanismo que permita a Trotamundos leer la bandeja de entrada sin conocer ni almacenar la contraseña del usuario.
*   **QA-03 (Escalabilidad):** El mecanismo de autenticación debe soportar 2 millones de usuarios semanales sin convertirse en un cuello de botella para los servidores (debe escalar horizontalmente).

### Paso 3: Definir qué elemento del sistema voy a diseñar
El diseño impacta directamente en el módulo transversal de **Usuarios y Acceso** y en la **Capa de Servicios (API)**, abarcando:
1. El mecanismo de autenticación de usuarios (Web/Móvil a API).
2. El mecanismo de autorización delegada para acceder a APIs de correo (Gmail, Outlook).
3. El control de acceso basado en atributos (ABAC) para la privacidad de itinerarios compartidos.

### Paso 4: Seleccionar conceptos y diseños (Comparativa Arquitectónica)
Para la seguridad perimetral y el acceso al correo, se evalúan las siguientes alternativas:

| Alternativa | Descripción Técnica | Análisis frente a los Drivers (Pros / Contras) |
| :--- | :--- | :--- |
| **A. Gestión propia (Sesiones con estado) + Credenciales directas** | Trotamundos guarda contraseñas hasheadas, maneja sesiones en memoria/Redis y le pide al usuario su contraseña de correo para leer la bandeja mediante IMAP clásico. | **Pros:** Control total del flujo.<br>**Contras:** Violación crítica de seguridad moderna (almacenar contraseñas de correos de terceros es inaceptable y bloqueado por proveedores). Las sesiones en memoria penalizan la escalabilidad (**QA-03**). |
| **B. Autenticación con estado centralizada (Stateful SSO)** | Uso de un servidor centralizado (ej. CAS) que mantiene el estado de la sesión de cada usuario conectado. | **Pros:** Mejora la seguridad respecto a contraseñas propias.<br>**Contras:** Obliga a los nodos del monolito modular a consultar al servidor central en cada solicitud (latencia adicional y cuello de botella de escalabilidad). |
| **C. Identity Provider (IdP) Externo + JWT Stateless + OAuth2** | Delegar el inicio de sesión a un IdP (ej. Auth0, AWS Cognito). La API se protege validando tokens JWT sin estado. Para el correo, se utiliza el flujo OAuth2 (solicitando alcance `mail.read`), guardando solo el *Refresh Token* cifrado. | **Pros:** Seguridad de grado empresarial. La validación JWT es local y sin estado, escalando infinitamente (QA-03). OAuth2 permite leer correos sin tocar contraseñas ajenas (QA-05).<br>**Contras:** Dependencia de un servicio de identidad externo y complejidad en la rotación de tokens criptográficos. |

**Decisión (ADR-12): Se selecciona la Alternativa C.**
*Justificación:* Para cumplir con los estrictos requerimientos de privacidad (**QA-05**), es imperativo el uso de **OAuth2** para el acceso a buzones de correo externos, evitando almacenar contraseñas. Además, el uso de tokens **JWT (JSON Web Tokens)** permite que cualquier instancia del balanceador de carga valide al usuario matemáticamente sin consultar a la base de datos, protegiendo el rendimiento y la escalabilidad del sistema (**QA-03**). El control de acceso a viajes compartidos se implementará a nivel lógico mediante validaciones de propiedad dentro de `AccesoFacade`.

### Paso 5: Instanciar los elementos de la arquitectura y asignar responsabilidades

| Elemento | Capa | Responsabilidad |
| :--- | :--- | :--- |
| `SecurityInterceptor` / `AuthMiddleware` | Servicios (Transversal) | Intercepta todas las peticiones HTTP entrantes, verifica la firma criptográfica del JWT y rechaza (401 Unauthorized) peticiones inválidas antes de que toquen los controladores. |
| `AccesoFacade` | Negocio | Extrae el `usuarioId` del token JWT verificado y aplica reglas de autorización (ej. *¿El usuario 123 tiene rol "Lector" en el Viaje 456?*). |
| `OAuth2Adapter` | Datos (Integración) | Gestiona el flujo de redirección (*Authorization Code Flow*) con Google/Microsoft para obtener el token de acceso al correo. |
| `TokenVault` / `SecretStore` | Datos | Almacena los *Refresh Tokens* de los correos de los usuarios encriptados en reposo (AES-256) en la base de datos. |

### Paso 6: Dibujar las vistas arquitectónicas

**Vista 7: Secuencia de Autenticación Stateless y Autorización OAuth2 (Acceso a Correo)**
Demuestra cómo Trotamundos valida usuarios de forma escalable (JWT) y cómo obtiene permiso para leer correos sin conocer la contraseña del usuario.

```mermaid
sequenceDiagram
    autonumber
    actor U as Viajero
    participant SPA as Cliente Web (SPA)
    participant IdP as Identity Provider (Auth0/Cognito)
    participant API as API (AuthMiddleware)
    participant AF as AccesoFacade
    participant OA as OAuth2Adapter
    participant Mail as API Correo (Gmail/Outlook)

    Note over U, IdP: 1. Inicio de Sesión Stateless (JWT)
    U->>SPA: Click "Iniciar Sesión"
    SPA->>IdP: Redirección a portal de login
    IdP-->>SPA: Devuelve ID Token + Access Token (JWT)
    
    Note over U, AF: 2. Petición autenticada al Backend
    SPA->>API: GET /viajes (Header: Authorization Bearer <JWT>)
    Note over API: Valida firma del JWT matemáticamente (sin DB)
    API->>AF: verificarPermiso(usuarioId, recurso)
    AF-->>API: Autorizado
    API-->>SPA: HTTP 200 OK (Datos del usuario)
    
    Note over U, Mail: 3. Autorización para escaneo de correo (CU-08)
    U->>SPA: Click "Vincular Correo"
    SPA->>OA: Solicitar vinculación OAuth2
    OA->>Mail: Inicia flujo OAuth2 (Scope: mail.read)
    Mail-->>U: Pantalla de consentimiento de Google/Microsoft
    U->>Mail: Acepta permisos
    Mail-->>OA: Código de Autorización
    OA->>Mail: Intercambia código por Tokens
    Mail-->>OA: Access Token & Refresh Token
    Note over OA: Guarda Refresh Token encriptado en TokenVault
```

### Paso 7: Analizar el diseño y el cumplimiento de los drivers

| Driver / ID | Decisiones de Diseño Tomadas durante la Iteración 5 | Estado |
| :--- | :--- | :--- |
| **QA-05 — Seguridad y Privacidad** | Se implementó OAuth2 para el acceso delegado a correos externos (sin contraseñas) y validación de tokens centralizada para proteger los recursos y viajes compartidos. Los *secrets* se guardan encriptados. | **Abordado** |
| **CU-08 — Obtener correos** | Se resolvió el mecanismo técnico de autorización (OAuth2) que permite a `CorreoFacade` ejecutar el escaneo periódico de manera desatendida pero segura. | **Abordado** |
| **QA-03 — Escalabilidad** | El uso de tokens JWT sin estado (Stateless) garantiza que las múltiples instancias del monolito puedan validar usuarios concurrentes sin cuellos de botella de red o base de datos. | **Abordado** |