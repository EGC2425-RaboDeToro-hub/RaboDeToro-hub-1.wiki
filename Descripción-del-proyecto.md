<br>
<div align=center>
<h1>Descripción del Proyecto</h1>
</div>
<br>
<div align=center>
<img src="https://github.com/user-attachments/assets/2780ac75-1f64-48db-b317-0b2e3006e1d5" alt="image" width="600"/><br>
G1: Evolución y Gestión de la Configuración<br>
2024/2025<br><br><br>
</div>

<h2>Indice</h2>

1. [Indicadores del Proyecto](#indicadores-del-proyecto)
2. [Resumen Ejecutivo](#resumen-ejecutivo)
3. [Descripción del Sistema](#descripción-del-sistema)
4. [Visión Global del Proceso de Desarrollo](#visión-global-del-proceso-de-desarrollo)
5. [Entorno de Desarrollo](#entorno-de-desarrollo)
6. [Ejercicio de Propuesta de Cambio](#ejercicio-de-propuesta-de-cambio)
7. [Conclusiones y Trabajo Futuro](#conclusiones-y-trabajo-futuro)

---

## Indicadores del proyecto

- [Pruebas de horas y LoC](https://github.com/EGC2425-RaboDeToro-hub/RaboDeToro-hub-1/graphs/contributors)
- [Pruebas de issues de Juan Antonio Moreno Moguel](https://github.com/EGC2425-RaboDeToro-hub/RaboDeToro-hub-1/issues?q=is%3Aissue+assignee%3AJuanAntonioMorenoMoguel)
- [Pruebas de issues de Virginia Mesa Pérez](https://github.com/EGC2425-RaboDeToro-hub/RaboDeToro-hub-1/issues?q=is%3Aissue+assignee%3Avirmesper)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Mesa Pérez, Virginia](https://github.com/virmesper) | 43h08min | 49 | 2235 | 20 | 6 | Improve Search
[Moreno Moguel, Juan Antonio](https://github.com/JuanAntonioMorenoMoguel) | 49h21min | 34 | 3094 | 35 | 10 | Create Communities y fakenodo
[Morgado Prudencio, José María](https://github.com/josemorgado) | 29h49min | 10 | 1815 | 7 | 3 | Remember My Password 
[Reyes Apresa, Mario](https://github.com/marioreyesapresa) | 37h45min | 49 | 844 | 10 | 6 | Download All Datasets 
[Sánchez Gómez, Paula](https://github.com/paulasanchezg) | 43h52min | 26 | 4879 | 14 | 7 | Filtering Advancing 
[Suárez Linares, Paula María](https://github.com/pausualin) | 39h20min | 18 | 158 | 1 | 5 | View User Profile 
**TOTAL** | 242h40min  | 186 | 1325 | 87 | 37 | 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * **Horas**: número de horas empleadas en el proyecto
  * **Commits**: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * **LoC** (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * **Test**: solo contar los test realizados por el equipo nuevos
  * **Issues**: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * **Work Item**: principal WI del que se ha hecho cargo el miembro del proyecto

---

## Resumen ejecutivo 

El proyecto RaboDeToro-hub es una plataforma diseñada para la interacción y gestión de datos comunitarios, cuyo desarrollo e implementación se llevaron a cabo siguiendo prácticas modernas y eficientes. Este documento resume los aspectos clave del proyecto, incluyendo las metodologías de trabajo, políticas de equipo, flujos operativos, entorno de desarrollo, procesos de instalación, ejecución de pruebas, una propuesta de mejora y las conclusiones alcanzadas.

Para el desarrollo, se adoptó una metodología ágil que permitió la entrega iterativa de funcionalidades mediante milestones y Work Items (WIs). La gestión de tareas se centralizó en GitHub Projects, lo que facilitó el seguimiento del progreso y la resolución de bloqueos. Este enfoque garantizó flexibilidad ante cambios, alineación con los objetivos del proyecto y retroalimentación constante de los usuarios, lo que permitió mejorar de manera continua tanto el producto como el proceso de desarrollo.

El equipo estableció políticas claras para garantizar la cohesión y calidad del código. Se utilizó el modelo GitFlow, organizando las ramas en categorías como funcionalidades (feature), correcciones urgentes (hotfix), desarrollo (develop) y producción (main). Además, se aplicaron estándares como Conventional Commits para asegurar mensajes consistentes y claros en los commits. Las pull requests pasaron por revisiones obligatorias por pares antes de su integración, lo que ayudó a mantener un código limpio y reducir errores. Los issues se diseñaron con títulos concisos, descripciones claras y etiquetas específicas, asignando responsables para su resolución. También se priorizó un estilo de código bien comentado, con funciones atómicas y nombres descriptivos.

El flujo de trabajo se estructuró en etapas definidas que incluían planificación, desarrollo, pruebas, revisión, fusión y despliegue. La planificación se llevó a cabo mediante la creación de WIs detallados en GitHub. Durante el desarrollo, se utilizó un sistema de commits atómicos en ramas específicas. Las pruebas incluyeron análisis unitarios, de integración, funcionales y de carga, utilizando herramientas como pytest, Selenium y Locust. Las pull requests fueron revisadas cuidadosamente antes de su integración, y el despliegue se automatizó mediante workflows de GitHub Actions. Un ejemplo práctico de este flujo de trabajo fue la implementación de la funcionalidad "Ordenar datasets por fecha", que demostró la eficacia del enfoque empleado.

El entorno de trabajo se diseñó para garantizar consistencia, eficiencia y escalabilidad. Se utilizó Visual Studio Code como IDE principal, optimizado con extensiones para Python y Docker. Para la gestión de bases de datos, se empleó Mariadb en entornos de producción y desarrollo. Las pruebas se integraron en el flujo de trabajo mediante herramientas como pytest, Selenium y Locust. Además, se implementaron contenedores Docker y entornos virtualizados con Vagrant para replicar configuraciones consistentes. Este enfoque facilitó la colaboración entre los miembros del equipo, redujo errores de configuración y aseguró un rendimiento estable.

Para la instalación del proyecto, se ofrecieron tres métodos: instalación manual mediante la clonación del repositorio, instalación automática a través de un script (setup.sh) y configuración mediante Vagrant utilizando Ansible. Estos métodos permitieron que tanto usuarios técnicos como no técnicos pudieran implementar la plataforma de manera efectiva.

El proyecto integró pruebas en múltiples niveles para garantizar su calidad y funcionalidad. Las pruebas unitarias se enfocaron en validar módulos individuales, mientras que las pruebas de cobertura evaluaron el alcance del código implementado. Las pruebas funcionales, automatizadas con Selenium, garantizaron que la interfaz gráfica funcionara correctamente. Por último, las pruebas de carga, realizadas con Locust, simularon usuarios concurrentes para evaluar el desempeño bajo condiciones reales.

Como propuesta de mejora, se sugirió implementar un sistema de notificaciones que informe a los usuarios sobre nuevos datasets en sus comunidades. Esta mejora incluiría la creación de una tabla notifications en la base de datos, el desarrollo de lógica específica en el controlador, el diseño de una sección en la interfaz para mostrar las notificaciones y pruebas funcionales y de rendimiento para validar su implementación. La integración de esta funcionalidad seguiría el flujo establecido de revisiones de PR y despliegue automatizado.

En las conclusiones, se destacó la importancia del trabajo colaborativo, la planificación estratégica y el uso de herramientas modernas como Docker y GitHub Actions para la integración y el despliegue continuo (CI/CD). El proyecto permitió al equipo adquirir habilidades avanzadas y adoptar mejores prácticas en la gestión de código, la automatización de tareas y la colaboración. Sin embargo, se identificaron áreas de mejora, como la optimización de la infraestructura para garantizar escalabilidad y la gestión robusta de migraciones de bases de datos.

En resumen, el proyecto RaboDeToro-hub representa un ejemplo exitoso de desarrollo colaborativo en un entorno ágil, utilizando herramientas modernas y técnicas de programación avanzadas. Los aprendizajes obtenidos durante su desarrollo preparan al equipo para enfrentar desafíos más complejos en futuros proyectos tecnológicos.

---

## Descripción del sistema

### Funcionalidades

**RaboDeToro-Hub1** es un sistema innovador diseñado para la gestión y exploración de conjuntos de datos, concebido para cubrir las necesidades de diversos tipos de usuarios, desde investigadores hasta analistas de datos. El sistema ofrece un acceso rápido, flexible y altamente colaborativo a información estructurada, permitiendo que tanto principiantes como expertos en manejo de datos trabajen de manera más eficiente. Las funcionalidades principales incluyen:

- **Fakenodo: Conexión con una API para buscar datasets simulados:**
Esta característica permite a los usuarios realizar búsquedas rápidas en una base de datos generada artificialmente. Es útil para fines de prueba y demostración, además de ofrecer a los usuarios un entorno seguro para experimentar sin comprometer datos reales. La integración con la API de Fakenodo garantiza que los resultados de búsqueda sean consistentes y representativos, permitiendo pruebas con volúmenes de datos que simulan escenarios reales.

- **Create Communities: Creación de comunidades para compartir y gestionar datasets:**
La capacidad de crear comunidades fomenta la colaboración entre usuarios. Estas comunidades pueden estar enfocadas en temas específicos como análisis financiero, investigación científica o modelado de datos. Dentro de estas comunidades, los usuarios pueden compartir, gestionar y comentar sobre datasets relevantes, lo que genera un entorno de aprendizaje colectivo. Las herramientas adicionales, como foros y chats, enriquecen la experiencia comunitaria.

- **Advanced Filtering: Filtros avanzados para buscar datasets por número de características y número de productos:**
Los usuarios pueden buscar datasets utilizando filtros como el número de características (*features*) y el número de productos que tiene cada dataset (*models_uvl*). Esto no solo optimiza el tiempo de búsqueda, sino que también asegura que los usuarios encuentren datasets relevantes a sus proyectos. Por ejemplo, un investigador en biología puede filtrar datasets con un rango de características específicas para identificar tendencias en datos genómicos.

- **Download All Datasets: Descarga masiva de datasets en diferentes formatos:**
Esta funcionalidad permite a los usuarios descargar todos los datasets disponibles con un solo clic. Los formatos admitidos incluyen CSV, JSON y XML, lo que garantiza que los datos sean compatibles con diferentes herramientas y plataformas. Además, el sistema prioriza la eficiencia al comprimir los datasets en un archivo ZIP para facilitar la transferencia de grandes volúmenes de información.

- **Reset Your Password: Recuperación de contraseñas olvidadas mediante correo electrónico:**
La seguridad y accesibilidad son prioridades en **RaboDeToro-Hub1**. Los usuarios pueden restablecer sus contraseñas olvidadas a través de un proceso simple pero seguro, que incluye un enlace de recuperación enviado a su correo electrónico. Este proceso garantiza la integridad de las cuentas mientras ofrece comodidad al usuario.

- **View User Profile: Visualización de perfiles y datasets de otros usuarios:**
La interacción entre usuarios es clave en este sistema. Cada perfil incluye información básica como nombre, afiliación y *ORCID* (si corresponde), además de una lista de datasets asociados. Los usuarios pueden explorar los perfiles para obtener inspiración o colaborar con otros en proyectos similares.

- **Improve Search: Optimización de búsqueda con filtros avanzados por tamaño y fecha:**
Además de los filtros por características y productos, esta funcionalidad permite a los usuarios refinar las búsquedas por tamaño de archivo, tipo de contenido y fecha de creación. Esto es especialmente útil para encontrar datasets más recientes o relevantes en un área específica.


### Arquitectura del Sistema

El sistema **RaboDeToro-Hub1** está construido utilizando una arquitectura **Modelo-Vista-Controlador (MVC)**, que separa claramente las responsabilidades entre diferentes componentes. Esto no solo garantiza modularidad y escalabilidad, sino que también facilita el mantenimiento y la evolución del sistema.

- **Modelo (Model):**
La capa de modelo utiliza **SQLAlchemy**, una biblioteca ORM (*Object-Relational Mapping*) que simplifica la interacción con la base de datos. Los modelos definen las entidades principales del sistema, como usuarios, datasets, comunidades y sus respectivas relaciones. Por ejemplo, un dataset puede estar asociado con múltiples autores y pertenecer a varias comunidades.

- **Vista (View):**
La capa de vistas está diseñada para ofrecer interfaces dinámicas y adaptativas. Gracias a tecnologías como **Jinja2** y **Bootstrap**, las vistas son altamente personalizables, lo que permite una experiencia de usuario intuitiva y agradable tanto en dispositivos móviles como de escritorio.

- **Controlador (Controller):** 
Los controladores contienen la lógica del negocio y actúan como intermediarios entre las vistas y los modelos. Se encargan de procesar solicitudes HTTP, realizar validaciones y coordinar la interacción entre los modelos y las vistas. Por ejemplo, el controlador de "Download All Datasets" gestiona la solicitud de descarga, comprime los archivos y devuelve la respuesta adecuada al usuario.

### Relación con Subsistemas

**RaboDeToro-Hub1** no funciona de manera aislada, sino que interactúa con varios subsistemas externos e internos que complementan sus funcionalidades. Estos subsistemas incluyen:

- **API de Fakenodo:**
Proporciona datos simulados para facilitar pruebas y experimentación. Los datasets generados permiten a los usuarios practicar análisis y pruebas sin depender de datos reales, asegurando flexibilidad.

- **Render:**
Render es la plataforma utilizada para el despliegue del sistema en un entorno de producción. Su capacidad para manejar cargas de trabajo escalables garantiza que **RaboDeToro-Hub1** sea confiable incluso durante picos de uso.

- **Codacy:**
Esta herramienta realiza análisis estáticos del código para garantizar que cumple con los estándares de calidad. Ayuda a identificar posibles errores y mejorar la legibilidad y mantenibilidad del código.

- **Vagrant:**
Utilizado para mantener un entorno de desarrollo homogéneo entre todos los desarrolladores. Esto reduce problemas de compatibilidad y asegura que las nuevas funcionalidades se desarrollen en condiciones óptimas.

- **GitHub Actions:**
Automatiza pruebas, despliegues e integración continua (**CI/CD**). Los *workflows* configurados en **GitHub Actions** permiten que cada cambio en el código pase por un proceso de validación exhaustivo antes de ser integrado en la rama principal.


### Cambios Realizados

A lo largo de su desarrollo, **RaboDeToro-Hub1** ha incorporado varias mejoras y funcionalidades nuevas que refuerzan su valor para los usuarios. Algunos de los cambios más significativos incluyen:

- **Desarrollo de Fakenodo**: Integración de una API para proporcionar datasets simulados. Esto incluyó el diseño de *endpoints* y pruebas para garantizar la fiabilidad de los datos generados.
- **Implementación de Create Communities**: Una funcionalidad clave para fomentar la colaboración entre usuarios, permitiendo compartir datasets y conocimientos de manera eficiente.
- **Inclusión de Advanced Filtering**: Mejora significativa en las opciones de búsqueda, permitiendo a los usuarios encontrar datasets específicos con mayor rapidez y precisión.
- **Creación del botón Download All Datasets**: Simplificación del proceso de recolección de datos al permitir descargas masivas en un solo paso.
- **Desarrollo de Reset Your Password**: Sistema robusto y seguro para recuperación de contraseñas, que utiliza correos electrónicos autenticados para proteger las cuentas de los usuarios.
- **Implementación de View User Profile**: Una nueva funcionalidad que enriquece la experiencia social, permitiendo a los usuarios conocer las contribuciones y trabajos de otros miembros de la plataforma.
- **Optimización de Improve Search**: Incorporación de filtros avanzados y mejoras en la lógica de búsqueda para ofrecer resultados más relevantes.
- **Configuración de Codacy**: Asegura que el código cumple con los más altos estándares de calidad, detectando vulnerabilidades y errores potenciales.
- **Despliegue en Render**: Migración del sistema a una plataforma de producción confiable, asegurando rendimiento y estabilidad.
- **Integración con Vagrant**: Garantiza que todos los desarrolladores trabajen en un entorno de desarrollo homogéneo, reduciendo errores y conflictos.
- **Automatización con GitHub Actions**: Configuración de *workflows* para automatizar pruebas, despliegues y otras tareas críticas del ciclo de desarrollo.

---

## Visión global del proceso de desarrollo
### Metodología

El desarrollo del proyecto sigue una metodología ágil que promueve la flexibilidad, la colaboración constante y la entrega iterativa de funcionalidades. Este enfoque asegura que los objetivos se logren en plazos definidos, manteniendo la calidad y alineación con los requerimientos de los usuarios. Las iteraciones del proyecto están estructuradas en milestones (M1, M2, M3), cada uno con objetivos específicos y funcionales. Cada funcionalidad se descompone en elementos manejables llamados Work Items (WI), que se asignan a los miembros del equipo para facilitar su seguimiento.

GitHub Projects actúa como la herramienta central para gestionar estas tareas, organizando los Work Items en columnas como To Do, In Progress, Test, In Review, y Done. Esta visualización del flujo de trabajo no solo ayuda a priorizar tareas, sino que también permite a los integrantes del equipo identificar bloqueos rápidamente y mantener una comunicación abierta sobre el progreso.

El uso de una metodología ágil asegura que el equipo pueda adaptarse a los cambios en los requisitos y que las funcionalidades se entreguen de manera incremental, permitiendo la retroalimentación continua de los usuarios. Esta flexibilidad es clave para garantizar que el proyecto permanezca relevante y alineado con las expectativas de los stakeholders.

### Políticas del Equipo
Las políticas internas son esenciales para mantener la cohesión del equipo y garantizar la calidad del código. Estas políticas se aplican al manejo de ramas, commits, pull requests y el estilo de programación, creando un estándar que asegura la claridad y la eficiencia en el trabajo colaborativo.


#### Política de Ramas:
El equipo adopta la estrategia GitFlow para la gestión de ramas. Esto permite un desarrollo estructurado y un control eficiente de las funcionalidades en desarrollo y las correcciones en producción. Se distinguen dos tipos principales de ramas:
* **Ramas principales**

        - main: Contiene el código en producción, siempre en su versión más estable.
        - develop: Incluye el código en desarrollo, donde se integran las funcionalidades antes de fusionarlas con la rama main.
        
* **Ramas de soporte**
  
       - feature/nombre-funcionalidad/numero-issue: Utilizadas para desarrollar nuevas funcionalidades. 
           Se crean a partir de develop y, al completar la funcionalidad, se fusionan de vuelta en ella.
       - hotfix/nombre-error: Utilizadas para solucionar errores críticos en producción. 
           Estas ramas se crean a partir de main y se fusionan tanto en main como en develop tras resolver el problema.
   Este sistema asegura que los desarrolladores trabajen de manera aislada en funcionalidades específicas, reduciendo el riesgo de conflictos al integrar el código y garantizando un proceso de revisión más ordenado.

##### Cómo desarrollar ramas `feature`
Cuando se vaya a desarrollar una nueva funcionalidad, se creará una rama
de feature a partir de la rama develop con el siguiente comando:

`git checkout -b feature/nombre-de-la-funcionalidad/numero-issue develop`

Una vez que la funcionalidad esté completada se creará una pull request de nuestra rama de feature a la rama develop, incluyendo el nombre del issue al final del nombre de la pull request:

`git push origin feature/nombre-de-la-funcionalidad/numero-issue`

Para revisar la pull request y fusionarla en la rama **develop**, se seguirá el proceso de revisión por pares.


#### Política de Commits 
Los mensajes de commit son fundamentales para comunicar los cambios realizados. El equipo sigue las siguientes reglas:
- Separar el asunto del cuerpo con una línea en blanco.
- Limitar el asunto a 50 caracteres.
- Usar el modo imperativo en la línea del asunto (e.g., "Añadir", "Corregir").
- Escribir en mayúscula la primera letra del asunto.
- Evitar puntos finales en el asunto.
- Ajustar el cuerpo del commit a 72 caracteres por línea.

Además, se utiliza la convención **Conventional Commits** con prefijos que identifican el tipo de cambio: 
- **feat:** Para nuevas funcionalidades.
- **fix:** Para correcciones de errores.
- **docs:** Para modificaciones en la documentación.
- **style:** Para cambios de formato o estilo que no afectan la lógica.
- **test:** Para la adición o mejora de pruebas.

      Ejemplo: feat: Añadir función de inicio de sesión.
               Este commit implementa una función que permite a los usuarios
               iniciar sesión utilizando su correo electrónico y contraseña.
               Refs #16


#### Política de Pull Requests:
Cada cambio en el código se somete a un proceso de revisión por pares antes de integrarse en las ramas principales. El proceso incluye:
- Solicitar revisión a un miembro del equipo
- El revisor realiza comentarios o sugiere cambios.
- El autor implementa las modificaciones solicitadas.
- Si el revisor aprueba, la pull request se fusiona con la rama correspondiente.

Este sistema asegura que cada cambio sea revisado desde múltiples perspectivas, lo que reduce errores y mejora la calidad general del proyecto.
        Revisión obligatoria por al menos un miembro del equipo.
        Resolución de conflictos antes de fusionar.

#### Política de Issues:
Todas las Issues deben seguir estas pautas:
- **Estructura**:
  - **Título**:  Breve texto en español que resume el objetivo principal. Las Issues asociadas a Work Items (WI) deben nombrarse como `WI-nombre del workitem.`
  - **Descripción**: Texto de 30-40 palabras en inglés que detalla la funcionalidad o tarea de la Issue.
  - **Asignees**: Miembro del equipo, usuario de GitHub, encargado de la Issue.
  - **Labels**: Etiquetas que clasifican la Issue según prioridad y tipo.
  - **Development**: Rama de desarrollo asociada a la Issue.
  - **Milestone**: Milestone del proyecto al que pertenece (M1, M2, M3).


#### Política de Código
Se creará un código limpio, utilizando el estilo de escritura **camelCase**, con funciones atómicas que realicen una única tarea.
El código estará comentado de manera precisa y necesaria para facilitar su
comprensión. Además, los nombres de las variables deben ser descriptivos
y justificados.


### Flujo de Trabajo

El flujo de trabajo estándar sigue estos pasos para asegurar la eficiencia y la calidad:
1. **Planificación:** Se crean Work Items en GitHub con descripciones claras y responsables asignados.
2. **Desarrollo en ramas feature:** Los dearrolladores trabajan en ramas específicas para cada funcionalidad, realizando commits atómicos según las plíticas establecidas.
3. **Pruebas:** Los cambios se someten a pruebas rigurosas, incluyendo:
  - **Pruebas unitarias:** Para validar la funcionalidad individual de los módulos.
  - **Pruebas de integración:** Para garantizar la correcta interacción entre módulos
  - **Pruebas de interfaz con Selenium:** Para verificar la experiencia del usuario.
  - **Pruebas de carga con Locust:** Para evaluar el rendimiento en diferentes escenarios.
4. **Revisión y fusión**: Se envían pull request para revisión y, tras su aprobación, los cambios se fusionan en `develop`y eventualmente en `main`.
5. **Despliegue automatizado:** Lo cambios en `main` desencadenan workflows que automatizan el despliegue en Render.

### Ejemplo de Proceso

#### Funcionalidad: Ordenar datasets por fecha.
1. **Creación del Work Item:** Se documenta la tarea en GitHub como "Ordenar datasets por fecha", asignándola a un desarrollador.
2. **Creación de la rama:**
`git checkout -b feature/ordenar-datasets-por-fecha/1 develop`
3. **Implementación:**
- Se actualiza el modelo para soportar ordenación por fecha.
- Se modifica el controlador y las vistas para aceptar y mostrar la ordenación
4. **Pruebas**:
- Se escriben pruebas unitarias y de integración.
- Las pruebas de Selenium verifican la funcionalidad en la interfaz.
- Locust simula múltiples usuarios realizando ordenaciones simultáneamente.
5. **Revisión:**
- Se envía una pull requiest a `develop`, solicitando revisión.
- Tras la aprobación, los cambios se fusionan y se despliegan automáticamente.

---

## Entorno de desarrollo
### Herramientas y Configuración
#### IDE: Visual Studio Code
**Visual Studio Code (VS Code)** es el entorno de desarrollo integrado (IDE) principal utilizado en el proyecto. Este IDE fue elegido por sus extensiones versátiles, su rendimiento y su capacidad para integrarse con herramientas de desarrollo modernas. 

Algunas de las extensiones clave utilizadas son:
- **Python:** Para soporte avanzado de desarrollo en Python, incluyendo depuración, linting y formateo de código.
- **Docker:** Para manejar contenedores directamente desde el IDE.

VS Code también está configurado con ajustes específicos del proyecto, como tareas integradas para ejecutar pruebas o compilar el código.

#### Base de Datos
El proyecto utiliza dos bases de datos en diferentes etapas del desarrollo:
- **Mariadb:** Es la base de datos utilizada en el entorno de producción y desarrollo. Esta base de datos se seleccionó por su robustez, escalabilidad y características avanzadas, como transacciones ACID.

#### Pruebas
Para asegurar la calidad del código y el correcto funcionamiento de las funcionalidades, el proyecto incluye un conjunto robusto de herramientas de prueba, que cubren diferentes niveles de verificación:

- **Pruebas de carga con Locust**: Se utiliza **Locust** para realizar pruebas de carga y medir el rendimiento del sistema bajo condiciones de estrés. Estas pruebas son cruciales para identificar cuellos de botella y garantizar que el sistema pueda manejar un alto columen de usuarios concurrentes sin degradar su rendimiento.
- **Pruebas unitarias e integración con pytest**: **pytest** es el marco principal para ejecutar pruebas unitarias e integración. Este framework fue elegido por su simplicidad y capacidad para extenderse con plugins. Cada módulo del sistema tiene pruebas diseñadas para verificar su funcionalidad individual, mientras que las pruebas de integración aseguran que diferentes módulos trabajen correctamente en conjunto.
- **Pruebas funcionales con Rosemary Selenium**: **Rosemary Selenium** permite automatizar pruebas de interfaz de usuario (UI), simulando interacciones reales de los usuarios con la aplicación. Estas pruebas verifican que los flujos de trabajo principales (como el inicio de sesión o la ordenación de datasets) se comporten como se espera en los navegadores soportados.
 
Para las pruebas funcionales y de integración el equipo utiliza contenedores Docker y Docker Compose, que replican el entorno de producción, asegurando que las pruebas sean consistentes y representativas.

#### Automatización: Workflows de GitHub Actions
La automatización es un componente esencial para garantizar la eficiencia del equipo. Los **workflows de GitHub Actions** manejan tareas como:
- Ejecución de pruebas unitarias e integración en cada commit.
- Construcción y despliegue del sistema en los entornos de desarrollo y producción.
- Análisis de calidad del código con herramientas como Codacy o SonarQube.

Estos workflows están configurados para ejecutarse automáticamente al realizar cambios en las ramas principales (`main` y `develop`), brindando retroalimentación inmediata sobre el impacto de los cambios realizados.

    
#### Contenedores: Docker y Docker Compose
El uso de **Docker** asegura que el entorno de desarrollo y prueba sea consistente en todas las máquinas del equipo. Los desarrolladores pueden levantar servicios como bases de datos, servidores web y aplicaciones utilizando **Docker Compose**, lo que simplifica la configuración inicial y evita conflictos entre entornos.

Por ejemplo, un archivo `docker-compose.yml` puede levantar instancias de PostgreSQL, un servidor NGINX y la aplicación Python con un solo comando:
`docker-compose up`

Esta configuración no solo simplifica el desarrollo local, sino que también se utiliza en las pruebas de integración para garantizar que todos los componentes del sistema interactúen correctamente.

#### Vagrant
**Vagrant** es una herramienta utilizada para crear entornos virtualizados homogéneos. Este enfoque es especialmente útil para configurar entornos de desarrollo en sistemas operativos diferentes, asegurando que todos los desarrolladores trabajen en un entorno idéntico, independientemente de su plataforma local.

La configuración de Vagrant incluye:
- Instalación de dependencias como Python, PostgreSQL y Docker.
- Scripts de provisión que configuran automáticamente el entorno al levantar la máquina virtual.
Por ejemplo, con el comando `vagrant up` se levanta una máquina virtual completamente configurada, eliminando las discrepancias entre entornos locales.

### Ventajas del Entorno de Desarrollo
La configuración descrita presenta múltiples ventajas para el equipo:
- **Consistencia:** El uso de Docker y Vagrant garantiza que el entorno de desarrollo sea el mismo para todos los desarrolladores.
- **Eficiencia:** Herramientas como VS Code, workflows automatizados y Docker Compose reducen el tiempo invertido en tareas repetitivas.
- **Calidad:** Las pruebas automatizadas y la revisión de calidad del código aseguran que los cambios sean estables y cumplan con los estándares establecidos.
- **Escalabilidad:** Al utilizar PostgreSQL y herramientas de pruebas de carga, el sistema está preparado para manejar un crecimiento en usuarios y datos.


### Instalación del entorno
Hay 3 maneras disponibles de instalar el proyecto:
- **Instalación Manual**
 
Para realizar la instalación manual del proyecto primero deberá clonar y acceder al directorio del repositorio

`git clone https://github.com/EGC2425-RaboDeToro-hub/RaboDeToro-hub-1.git`<br>
`cd RaboDeToro-hub-1`

Tras haber realizado estos pasos deberá de seguir los pasos de instalación dentro de la documentación oficial de [uvlhub](https://docs.uvlhub.io/installation/manual_installation).

- **Instalación mediante script**

Este método automatiza el proceso de instalación con un script incluido en el repositorio, para realizar la instalación mediante script del proyecto primero deberá clonar y acceder al directorio del repositorio

`git clone https://github.com/EGC2425-RaboDeToro-hub/RaboDeToro-hub-1.git`<br>
`cd RaboDeToro-hub-1`

Por último deberá ejecutar el script de configuración:

    `./setup.sh`

**Warning:** Si recibe un error de permisos, otorgue permisos completos al script antes de ejecutarlo con el comando:

    `sudo chmod +x setup.sh`

- **Instalación mediante Vagrant**

Para usar este método, debe tener **Vagrant** previamente instalado en su sistema. Si no lo tiene, consulte la guía en el enlace anterior.

Este método automatiza el proceso de instalación mediante una máquina virtual que se gestiona mediante Vagrant y se provisiona del proyecto usando Ansible, para realizar la instalación mediante Vagrant deberá tener instalada la tecnología en su ordenador, para ello puede seguir los siguientes paso:

**1. Actualizar la lista de paquetes**

`sudo apt update`

**2. Instalar vagrant, ansible y virtualbox**

`sudo apt install vagrant ansible virtualbox`

Si el paquete **vagrant ** no está disponible tendrá que ser añadido manualmente el repositorio oficial y la clave GPG:

`wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg`
`echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list`
`sudo apt update && sudo apt install vagrant ansible virtualbox`

Tras instalar Vagrant deberá clonarse el repositorio

`git clone https://github.com/EGC2425-RaboDeToro-hub/RaboDeToro-hub-1.git`<br>
`cd RaboDeToro-hub-1`

Una vez dentro del directorio deberá acceder al directorio de Vagrant e iniciar la ejecución del entorno Vagrant:

`cd vagrant`<br>
`vagrant up`

Este comando configurará automáticamente el entorno necesario para el proyecto y podrá acceder a la página a través de [localhost](localhost:5000).

### Ejecución de Pruebas

A continuación, se señalas las opciones de comandos disponibles para ejecutar los distintos tipos de pruebas:

- **Pruebas Unitarias**:

`rosemary test`

- **Pruebas de Cobertura**:

`rosemary coverage`

- **Pruebas de Selenium:**

`rosemary selenium`

- **Pruebas de Carga:**

`rosemary locust`

---

## Ejercicio de propuesta de cambio
### Cambio Propuesto

Añadir notificaciones para informar a los usuarios sobre nuevos datasets en sus comunidades.
### Pasos para Implementar el Cambio

- **Crear WI y Rama**: 
  git checkout -b feature/community-notifications

- **Actualizar Modelo**: Añadir una tabla notifications con usuario, mensaje y timestamp.

- **Modificar Controlador**: Lógica para crear y enviar notificaciones.

- **Actualizar Vistas**: Añadir una sección para notificaciones.

- **Escribir Pruebas**: Pruebas funcionales con Selenium, pruebas unitarias, pruebas de integración y pruebas de carga Locust.

- **Integración y Despliegue**: Revisar pull request.
                          Fusionar y desplegar con Render. 

---

## Conclusiones y trabajo futuro
Hemos llegado a diversas conclusiones relacionadas con temas como el trabajo en equipo, la gestión del código o tecnologías relacionadas con el despliegue y automatización.

Hemos aprendido como el trabajo en equipo a veces resulta ser más productivo que el trabajo en solitario, sobre todo en el momento tareas complejas que previas a su realización necesitan un análisis complejo para una correcta planificación y ejecución. También se ha adquirido conocimiento sobre herramientas que pueden ayudar al despliegue y gestión de workflows de manera fácil, como Docker o Render, las cuales han permitido correr la aplicación para que sea visible en Internet.

Cabe destacar también la importancia de los workflows para la automatización de procesos repetitivos como el test de las pruebas de código y a la gestión de la integración continua (CI/CD) asegurando un proceso fiable de pruebas, integración y despliegue de la aplicación.

Nos llevamos de este proyecto valiosas lecciones para los siguientes proyectos, como la gestión de las migraciones de la base de datos o la importancia de la planificación previa.