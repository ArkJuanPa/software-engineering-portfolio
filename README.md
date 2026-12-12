# Juan Pablo Martínez Rosero

**Desarrollo backend y full stack · Java y Python**

Estudio Ingeniería de Sistemas en la Universidad Icesi. Desarrollo APIs REST y aplicaciones web con Spring Boot, Django y React. En mis proyectos he implementado reglas de negocio, trabajado con bases de datos relacionales y evaluado sistemas distribuidos con pruebas de carga y recuperación.

[Descargar CV (PDF)](docs/Juan-Pablo-Martinez-Rosero-CV.pdf) · [Contactarme por correo](mailto:martinezroserojuanpablo@gmail.com)

## Proyectos destacados

| Proyecto | Qué puedes ver |
| --- | --- |
| [Smart Grid AMI](#ami) | Arquitectura de nueve servicios y medición de recuperación |
| [Consultorio Jurídico](#consultorio) | Captura del agendamiento y pruebas de extremo a extremo |
| [BlackBulls Finanzas](#finanzas) | Reglas de ahorro compartido y pruebas de integración |
| [GoEmotions](#goemotions) | Preparación de datos y comparación de clasificadores |

<a name="ami"></a>

### Smart Grid AMI · Telemetría de redes eléctricas

Proyecto de Ingeniería de Software IV (2026-2). El sistema recibe telemetría de medidores simulados, clasifica eventos, notifica al operador y calcula balances energéticos mensuales. El equipo implementó el mismo flujo en un monolito y en una arquitectura de nueve servicios con ZeroC Ice. También construyó un simulador concurrente y una interfaz web.

**Mi aporte** · Documenté las máquinas de estados de las alarmas y de la sesión del operador y participé en la preparación y documentación de las pruebas de arquitectura.

| Prueba del equipo | Resultado |
| --- | --- |
| Recuperación tras una parada ordenada de la ingesta, en tres corridas | **504 a 515 ms** de restablecimiento y **100 señales críticas registradas sin duplicados** |
| Analítica de un año con caché fría | La versión distribuida con cuatro trabajadores tardó **9,1 % más** que el monolito |
| Analítica de tres meses con caché caliente | Con cuatro trabajadores, la versión distribuida tardó el **30,2 %** del tiempo del monolito |

**Tecnologías** · Java, ZeroC Ice, Spring Boot, React, PostgreSQL y Gradle.

**Flujo de telemetría**

```mermaid
flowchart LR
    A["Medidor simulado"] --> B["Servicio de ingesta"]
    B --> C["Cola de eventos"]
    C --> D["Clasificación del evento"]
    D --> E["Actualización del estado de la red"]
    E --> F["Notificación al operador"]
```

<details>
<summary>Prueba de recuperación de la ingesta</summary>

El equipo movió la ingesta de una máquina a otra durante una parada ordenada y midió el tiempo de restablecimiento. El escenario exigía recuperar el servicio en **30 segundos o menos**.

| Repetición | Tiempo de restablecimiento |
| --- | ---: |
| 1 | 515 ms |
| 2 | 507 ms |
| 3 | 504 ms |

Se registraron las **100 señales críticas** del escenario sin duplicados y sin reconfigurar clientes. El experimento se realizó con una sola carga y con la analítica inactiva.

</details>

<a name="consultorio"></a>

### Consultorio Jurídico · Gestión de citas y casos

Sistema web para gestionar beneficiarios, estudiantes, citas, casos y comunicaciones.

**Mi aporte** · Participé en el diseño y desarrollo del agendamiento, con calendario y gestión de disponibilidad. La entrega incluye pruebas de navegador para los flujos de citas, autenticación y permisos.

**Tecnologías** · Python, Django, SQLite en desarrollo, Selenium, Behave y Gherkin.

![Formulario de agendamiento del Consultorio Jurídico con campos vacíos y calendario de disponibilidad](images/primeraVez-consultorio.png)

**Flujo de agendamiento por primera vez**

```mermaid
flowchart LR
    A["Elegir fecha y hora"] --> B["Enviar formulario"]
    B --> C{"¿El documento ya está registrado?"}
    C -->|Sí| D["Reutilizar el registro"]
    C -->|No| E["Crear registro"]
    D --> F["Guardar la cita"]
    E --> F
    F --> G["Abrir el portal en la sesión del beneficiario"]
```

<details>
<summary>Pruebas del flujo de citas</summary>

| Nivel | Caso | Qué comprueba la prueba |
| --- | --- | --- |
| Django | Agendamiento con un documento nuevo | Se registra al beneficiario, se guarda una cita de primera vez y se establece la sesión |
| Django | Agendamiento con un documento registrado | El sistema reutiliza el registro existente para ese documento |
| Selenium y Behave | Filtrar las citas desde la vista de secretaría | La lista muestra las citas del estado seleccionado |

</details>

<a name="finanzas"></a>

### BlackBulls Finanzas · Aplicación de finanzas personales

Aplicación de equipo para administrar cuentas, movimientos, presupuestos, deudas y planes de ahorro. Integra un módulo administrativo con Spring MVC y una API REST para 12 entidades de negocio. El frontend consume la API con autenticación JWT. La entrega incluye documentación OpenAPI, una colección de Postman y pruebas con JUnit y Mockito.

**Mi aporte** · Implementé invitaciones y reglas de negocio para planes de ahorro compartidos y documenté y probé los flujos de deudas, abonos y aportes con Postman.

**Tecnologías** · Java, Spring Boot, Spring Security, Spring Data JPA, Thymeleaf, H2, React y Vite.

<details>
<summary>Pruebas de integración de los planes de ahorro compartidos</summary>

| Caso | Qué comprueba la prueba |
| --- | --- |
| La persona invitada acepta | Puede ver el plan y registrar un aporte |
| La persona invitada rechaza | El plan queda oculto para esa persona |
| Otra persona intenta responder | Solo la persona invitada puede aceptar o rechazar |
| Un participante sale del plan | Pierde acceso al plan y sus aportes se conservan |

</details>

<a name="goemotions"></a>

### GoEmotions · Análisis de sentimiento en Reddit

Proyecto de clasificación binaria de comentarios positivos y negativos.

**Mi aporte** · Preparé los datos, implementé el preprocesamiento y realicé el análisis exploratorio.

El equipo comparó una línea base, una red densa con TF-IDF, una RNN, una LSTM y DistilBERT. En la partición de prueba de **200 comentarios**, DistilBERT obtuvo un **F1 de 0,925** y la red densa obtuvo **0,805**.

**Tecnologías** · Python, Jupyter, scikit-learn, TF-IDF y DistilBERT.

## Otros proyectos

### ResumeLens · Análisis de hojas de vida con autómatas

Proyecto en Python que extrae información de hojas de vida en texto y evalúa las habilidades frente a perfiles configurados. Mi aporte fue definir los perfiles, normalizar variantes de nombres de habilidades mediante transductores y construir los autómatas de reconocimiento. La entrega incluye una gramática con textX y generación de fichas HTML.

### Chat JJJ · Mensajería en tiempo real

Aplicación web con mensajes, notas de voz, llamadas y gestión de contactos. Combina un cliente en JavaScript, un servidor TCP en Java, un proxy HTTP–TCP en Node.js y llamadas remotas con ZeroC Ice. Aplica los patrones Observer y Proxy.

### ApexStore · Checkout distribuido

Prototipo académico con cuatro nodos para el cliente, el checkout, las pasarelas de pago simuladas y la persistencia. Usa callbacks para las respuestas de pago y un circuit breaker para manejar fallos. Desarrollado con Java, ZeroC Ice, PostgreSQL, Docker y Gradle.

### SID-RUMBEA · Base de datos transaccional

Proyecto de Sistemas Intensivos en Datos. El equipo convirtió los requerimientos del caso de estudio en un modelo entidad-relación y un esquema relacional normalizado hasta tercera forma normal. La entrega incluye la implementación de la base de datos con SQL y PL/SQL.

### Árbol B inmutable · Indexación de un catálogo

Implementación funcional en Scala con búsqueda recursiva e inserción con división anticipada de nodos. El equipo construyó dos índices sobre un conjunto de películas y series de Netflix, con claves de origen numérico y textual, y midió tiempos de inserción y búsqueda.

### Simulador educativo de seguridad vial

Juego de escritorio en Java y JavaFX orientado a la prevención de incidentes viales en Palmira. Modela vehículos, incidentes, prioridades y puntuación para evaluar las decisiones del jugador en escenarios simulados.

### Haunted House Adventure · Exploración con grafos

Juego de escritorio en Java y JavaFX que representa el espacio de juego con un grafo y utiliza recorridos para la navegación.

## Tecnologías

| Área | Herramientas y conceptos |
| --- | --- |
| Lenguajes | Java, Python, JavaScript, Scala y SQL |
| Desarrollo web y escritorio | Spring Boot, Django, React, Thymeleaf, HTML, CSS y JavaFX |
| Datos | PostgreSQL, SQLite, H2, PL/SQL y modelado relacional |
| Sistemas distribuidos | ZeroC Ice, mensajería asíncrona, simulación de carga y medición de rendimiento |
| Pruebas y herramientas | JUnit, Mockito, pytest, Selenium, Behave, Postman, Git, Gradle, Maven y Docker |
