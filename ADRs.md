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