## Árbol de utilidad

| ID | Importancia para el cliente | Dificultad de implementación según el arquitecto |  
| :---: | :--- | :--- |
| **QA1** | ALTO | ALTO |
| **QA2** | ALTO | ALTO |
| **QA3** | ALTO | ALTO |
| **QA4** | ALTO | MEDIO|
| **QA5** | MEDIO| ALTA |
| **QA6** | BAJA | MEDIO|
| **QA7** | MEDIO| BAJA |

## Selección de drivers priorizados
### Primero haremos una evaluación de cada atributo de calidad y requerimiento funcional para ver si es un driver, es decir, que es importante a la hora de desarrollar la arquitectura o no y después se le dara una prioridad para atacar en cada iteración.

QA-01 — Rendimiento y latencia: Driver prioritario. Los límites de tiempo para actualizar reservas, responder a solicitudes web y mostrar el primer contenido móvil condicionan las decisiones arquitectónicas relacionadas con el procesamiento, la comunicación y la entrega de información.

QA-02 — Disponibilidad: Driver prioritario. Porque el objetivo de disponibilidad impone exigencias concretas sobre cómo diseñar y operar el sistema. No alcanza con agregar una función: puede condicionar la estructura y el comportamiento de varios componentes.

QA-03 — Escalabilidad: Driver prioritario. La plataforma debe soportar 15 millones de cuentas, 2 millones de usuarios activos semanales y picos de tráfico. Este requisito condiciona las decisiones arquitectónicas relacionadas con la distribución de carga y la capacidad de escalar los componentes.

QA-04 — Interoperabilidad: Driver prioritario. Trotamundos debe intercambiar información con múltiples sistemas externos. Esto condiciona el diseño de interfaces, contratos de comunicación y componentes de integración que permitan aislar las diferencias entre proveedores.

QA-05 — Seguridad y privacidad: Driver prioritario. Trotamundos maneja información personal y accede a correos e itinerarios privados. Esto condiciona el diseño de los mecanismos de autenticación, autorización y protección de la información.

QA-06 — Evolucionabilidad y mantenibilidad: Driver no tan prioritario. El sistema debe facilitar la incorporación de nuevos medios de transporte y el mantenimiento de sus integraciones. Esto condiciona la modularidad, las interfaces y el acoplamiento entre componentes.

QA-06 — Usabilidad e internacionalización: Driver no tan prioritario. Las necesidades de las interfaces web y móvil, las capacidades nativas y la preparación para mercados internacionales pueden condicionar la organización de las aplicaciones y sus componentes. Su prioridad arquitectónica no es tan importante o no influye tanto como los qa anteriores.


RF-01 — Procesamiento de correo: Driver arquitectónico. El sistema debe detectar automáticamente reservas en los correos de los usuarios. Esto condiciona la integración con el proveedor de correo, el procesamiento de mensajes y la comunicación con los componentes que gestionan las reservas.

Se relaciona además con QA-04 (interoperabilidad), QA-05 (seguridad y privacidad) y QA-01 (rendimiento y latencia).

RF-02 — Filtros y whitelists: Driver secundario. Requiere administrar y aplicar reglas para seleccionar los correos relevantes, pero estas responsabilidades pueden integrarse al procesamiento de correo sin determinar por sí solas la estructura global del sistema.

RF-03 — Integración con terceros: Driver arquitectónico principal. La necesidad de intercambiar información con múltiples proveedores externos condiciona el diseño de las interfaces, los componentes de integración y el manejo de errores, procurando aislar las diferencias entre proveedores y facilitar futuras incorporaciones.

RF-04 — Gestión manual de reservas: Driver secundario. El sistema debe permitir agregar, actualizar y eliminar reservas manualmente. Estas operaciones requieren componentes para gestionar las reservas y validar sus datos, pero no determinan por sí solas la estructura global de la arquitectura.

RF-05 — Ciclo de vida del viaje: Driver arquitectónico principal provisional. La agrupación de reservas por viaje y la gestión de los viajes completados pueden condicionar el modelo de dominio, las relaciones entre los datos y las operaciones de consulta y archivado.

RF-06 — Resolución de problemas: Driver arquitectónico principal provisional. La integración con agencias de viaje puede condicionar las interfaces externas, los mecanismos de comunicación y el flujo de asistencia al usuario.



| Prioridad | ID | Driver | Importancia | Justificación |
| :--- | :--- | :--- | :--- | :--- |
| **1** | QA-03 | Escalabilidad | Alta | Debe soportar 15 millones de cuentas, 2 millones de usuarios activos semanales y picos de tráfico. |
| **2** | QA-04 | Interoperabilidad | Alta | La comunicación con proveedores de viajes y servicios de correo es fundamental para las integraciones. |
| **3** | QA-01 | Rendimiento y latencia | Alta | Exige tiempos concretos de respuesta y actualización de reservas. |
| **4** | QA-05 | Seguridad y privacidad | Alta | Se manejan datos personales, acceso a correos y permisos para compartir itinerarios. |
| **5** | QA-02 | Disponibilidad | Alta | Se requiere acceso global continuo y un máximo de 5 minutos mensuales de caída no planificada. |
| **6** | QA-06 | Evolucionabilidad y mantenibilidad | Alta | Debe facilitar futuras integraciones y la incorporación de nuevos medios de transporte. |
| **7** | RF-01 | Procesamiento de correo | Alta | Introduce la detección automática de reservas a partir de correos electrónicos. |
| **8** | RF-03 | Integración con terceros | Alta | Define la obtención de detalles, actualizaciones y cancelaciones desde proveedores externos. |
| **9** | RF-07 | Analítica de datos | Alta | Las consultas pesadas pueden competir por recursos con las operaciones habituales. |
| **10** | RF-05 | Ciclo de vida del viaje | Media-alta | La agrupación y el archivado de viajes influyen en el modelo del dominio y las consultas. |
| **11** | QA-07 | Usabilidad e internacionalización | Media-alta | Condiciona la experiencia web y móvil y la adaptación a distintos mercados. |
| **12** | RF-06 | Resolución de problemas | Media | La integración con la agencia puede condicionar el flujo de asistencia. |
| **13** | RF-04 | Gestión manual de reservas | Media | Es necesaria, pero sus operaciones podrían resolverse dentro de los componentes de gestión de reservas. |
| **14** | RF-02 | Filtros y whitelists | Media | Puede implementarse como parte de la configuración y el procesamiento del correo. |