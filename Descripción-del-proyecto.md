<br>
<div align=center>
<h1>Descripcion del Proyecto</h1>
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


## Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Mesa Pérez, Virginia](https://github.com/virmesper) | HH | XX | YY | ZZ | II | Improve Search
[Moreno Moguel, Juan Antonio](https://github.com/JuanAntonioMorenoMoguel) | HH | XX | YY | 17 | 5 | Create Communities y fakenodo | Crear comunidades de usuarios para que sera mas sencillo el acceso a los datasets, crear fakenodo para evitar sobresaturar la api de zenodo 
[Morgado Prudencio, José María](https://github.com/josemorgado) | HH | XX | YY | ZZ | II | Remember My Password 
[Reyes Apresa, Mario](https://github.com/marioreyesapresa) | HH | XX | YY | ZZ | II | Download All Datasets 
[Sánchez Gómez, Paula](https://github.com/paulasanchezg) | HH | XX | YY | 13 | 4 | Filtering Advancing 
[Suárez Linares, Paula María](https://github.com/pausualin) | HH | XX | YY | ZZ | II | View User Profile 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

## Descripción del sistema

### Funcionalidades

**RaboDeToro-Hub1** es un sistema innovador diseñado para la gestión y exploración de conjuntos de datos, concebido para cubrir las necesidades de diversos tipos de usuarios, desde investigadores hasta analistas de datos. El sistema ofrece un acceso rápido, flexible y altamente colaborativo a información estructurada, permitiendo que tanto principiantes como expertos en manejo de datos trabajen de manera más eficiente. Las funcionalidades principales incluyen:

- **Fakenodo: Conexión con una API para buscar datasets simulados:**
Esta característica permite a los usuarios realizar búsquedas rápidas en una base de datos generada artificialmente. Es útil para fines de prueba y demostración, además de ofrecer a los usuarios un entorno seguro para experimentar sin comprometer datos reales. La integración con la API de Fakenodo garantiza que los resultados de búsqueda sean consistentes y representativos, permitiendo pruebas con volúmenes de datos que simulan escenarios reales.

- **Create Communities: Creación de comunidades para compartir y gestionar datasets:**
La capacidad de crear comunidades fomenta la colaboración entre usuarios. Estas comunidades pueden estar enfocadas en temas específicos como análisis financiero, investigación científica o modelado de datos. Dentro de estas comunidades, los usuarios pueden compartir, gestionar y comentar sobre datasets relevantes, lo que genera un entorno de aprendizaje colectivo. Las herramientas adicionales, como foros y chats, enriquecen la experiencia comunitaria.

- **Advanced Filtering: Filtros avanzados para buscar datasets por características y productos:**
Los usuarios pueden buscar datasets utilizando filtros como el número de características (*features*) y el número de productos (*entries*). Esto no solo optimiza el tiempo de búsqueda, sino que también asegura que los usuarios encuentren datasets relevantes a sus proyectos. Por ejemplo, un investigador en biología puede filtrar datasets con un rango de características específicas para identificar tendencias en datos genómicos.

- **Download All Datasets: Descarga masiva de datasets en diferentes formatos:**
Esta funcionalidad permite a los usuarios descargar todos los datasets disponibles con un solo clic. Los formatos admitidos incluyen CSV, JSON y XML, lo que garantiza que los datos sean compatibles con diferentes herramientas y plataformas. Además, el sistema prioriza la eficiencia al comprimir los datasets en un archivo ZIP para facilitar la transferencia de grandes volúmenes de información.

- **Reset Your Password: Recuperación de contraseñas olvidadas mediante correo electrónico:**
La seguridad y accesibilidad son prioridades en **RaboDeToro-Hub1**. Los usuarios pueden restablecer sus contraseñas olvidadas a través de un proceso simple pero seguro, que incluye un enlace de recuperación enviado a su correo electrónico. Este proceso garantiza la integridad de las cuentas mientras ofrece comodidad al usuario.

- **View User Profile: Visualización de perfiles y datasets de otros usuarios:**
La interacción entre usuarios es clave en este sistema. Cada perfil incluye información básica como nombre, afiliación y *ORCID* (si corresponde), además de una lista de datasets asociados. Los usuarios pueden explorar los perfiles para obtener inspiración o colaborar con otros en proyectos similares.

- **Improve Search: Optimización de búsqueda con filtros avanzados por tamaño y fecha:**
Además de los filtros por características y productos, esta funcionalidad permite a los usuarios refinar las búsquedas por tamaño de archivo, tipo de contenido y fecha de creación. Esto es especialmente útil para encontrar datasets más recientes o relevantes en un área específica.

---

### Arquitectura del Sistema

El sistema **RaboDeToro-Hub1** está construido utilizando una arquitectura **Modelo-Vista-Controlador (MVC)**, que separa claramente las responsabilidades entre diferentes componentes. Esto no solo garantiza modularidad y escalabilidad, sino que también facilita el mantenimiento y la evolución del sistema.

- **Modelo (Model):**
La capa de modelo utiliza **SQLAlchemy**, una biblioteca ORM (*Object-Relational Mapping*) que simplifica la interacción con la base de datos. Los modelos definen las entidades principales del sistema, como usuarios, datasets, comunidades y sus respectivas relaciones. Por ejemplo, un dataset puede estar asociado con múltiples autores y pertenecer a varias comunidades.

- **Vista (View):**
La capa de vistas está diseñada para ofrecer interfaces dinámicas y adaptativas. Gracias a tecnologías como **Jinja2** y **Bootstrap**, las vistas son altamente personalizables, lo que permite una experiencia de usuario intuitiva y agradable tanto en dispositivos móviles como de escritorio.

- **Controlador (Controller):** 
Los controladores contienen la lógica del negocio y actúan como intermediarios entre las vistas y los modelos. Se encargan de procesar solicitudes HTTP, realizar validaciones y coordinar la interacción entre los modelos y las vistas. Por ejemplo, el controlador de "Download All Datasets" gestiona la solicitud de descarga, comprime los archivos y devuelve la respuesta adecuada al usuario.

---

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

---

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

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
### Metodología

El desarrollo del proyecto sigue una metodología ágil que promueve la flexibilidad, la colaboración constante y la entrega iterativa de funcionalidades. Este enfoque asegura que los objetivos se logren en plazos definidos, manteniendo la calidad y alineación con los requerimientos de los usuarios. Las iteraciones del proyecto están estructuradas en milestones (M1, M2, M3), cada uno con objetivos específicos y funcionales. Cada funcionalidad se descompone en elementos manejables llamados Work Items (WI), que se asignan a los miembros del equipo para facilitar su seguimiento.

GitHub Projects actúa como la herramienta central para gestionar estas tareas, organizando los Work Items en columnas como To Do, In Progress, Test, In Review, y Done. Esta visualización del flujo de trabajo no solo ayuda a priorizar tareas, sino que también permite a los integrantes del equipo identificar bloqueos rápidamente y mantener una comunicación abierta sobre el progreso.

El uso de una metodología ágil asegura que el equipo pueda adaptarse a los cambios en los requisitos y que las funcionalidades se entreguen de manera incremental, permitiendo la retroalimentación continua de los usuarios. Esta flexibilidad es clave para garantizar que el proyecto permanezca relevante y alineado con las expectativas de los stakeholders.


### Políticas del Equipo
Las políticas internas son esenciales para mantener la cohesión del equipo y garantizar la calidad del código. Estas políticas se aplican al manejo de ramas, commits, pull requests y el estilo de programación, creando un estándar que asegura la claridad y la eficiencia en el trabajo colaborativo.

    Política de Ramas:
    El control de versiones es una parte fundamental del desarrollo, y para ello se utilizan ramas específicas con roles claramente definidos:
        main: Contiene el código listo para producción, estable y funcional.
        develop: Incluye el código en desarrollo, donde se integran los cambios de las ramas feature.
        feature/xxx: Cada funcionalidad o cambio importante se desarrolla en su propia rama, nombrada de manera descriptiva.

   Este sistema asegura que los desarrolladores trabajen de manera aislada en funcionalidades específicas, reduciendo el riesgo de conflictos al integrar el código y garantizando un proceso de revisión más ordenado.
    Commits:
        Seguir el estándar Conventional Commits.
        Ejemplo: feat: add advanced filtering functionality.
                 Descripción.
                 Refs #numero-issue

    Pull Requests:
        Revisión obligatoria por al menos un miembro del equipo.
        Resolución de conflictos antes de fusionar.

    Código
        Funciones claras y comentadas.

Flujo de Trabajo

    Crear Work Items en GitHub con descripciones claras y asignaciones.
    Implementar cambios en ramas feature y realizar commits atómicos.
    Ejecutar pruebas unitarias, de integración, selenium y de carga.
    Revisar pull requests y fusionar en develop. Posteriormente, se fusionará con main.
    Automatizar despliegues en Render con workflows.

Ejemplo de Proceso

Funcionalidad: Ordenar datasets por fecha.

    Crear un Work Item en GitHub: "WI-Download all datasets".
    Rama: feature/download-all-datasets/numeroissue.
    Actualizar modelo, controlador y vistas.
    Pruebas selenium con Rosemary Selenium, pruebas unitarias, de integración y de carga con Locust.
    Revisar y desplegar cambios a producción mediante workflows.

### Entorno de desarrollo (800 palabras aproximadamente)
Herramientas y Configuración

    IDE: Visual Studio Code.
    Base de Datos: PostgreSQL (producción), SQLite (desarrollo).
    Pruebas: Locust (carga), pytest (unitarias e integración), Rosemary Selenium (funcionales).
    Automatización: Workflows de GitHub Actions.
    Contenedores: Docker y Docker Compose para pruebas de integración.
    Vagrant: Para crear entornos homogéneos.

## Instalacion del entorno
Hay 3 maneras disponibles de instalar el proyecto
- Instalación Manual
 
Para realizar la instalacion manual del proyecto primero debera de clonar y acceder al directorio del repositorio

`git clone https://github.com/EGC2425-RaboDeToro-hub/RaboDeToro-hub-1.git`<br>
`cd RaboDeToro-hub-1`

Tras haber realizado estos pasos debera de seguir los pasos de instalacion dentro de la documentacion oficial de [uvlhub](https://docs.uvlhub.io/installation/manual_installation).

- Instalación mediante script

Este método automatiza el proceso de instalación con un script incluido en el repositorio, para realizar la instalacion mediante script del proyecto primero debera de clonar y acceder al directorio del repositorio

`git clone https://github.com/EGC2425-RaboDeToro-hub/RaboDeToro-hub-1.git`<br>
`cd RaboDeToro-hub-1`

Por ultimmo debera de ejecutar el script de configuración:

    `./setup.sh`

**Warning:** Si recibe un error de permisos, otorgue permisos completos al script antes de ejecutarlo:

    `sudo chmod +x setup.sh`

3. Instalación mediante vagrant

Para usar este método, debe tener Vagrant previamente instalado en su sistema. Si no lo tiene, consulte la guía en el enlace anterior.

Este método automatiza el proceso de instalación mediante una maquina virtual que se gestiona mediante vagrant y se provisiona del proyecto usando Ansible, para realizar la instalacion mediante vagrant debera de tener instalada la tecnologia en su ordenador, para ello puede seguir los siguientes paso:

1. Actualizar la lista de paquetes
`sudo apt update`

2. Instalar vagrant, ansible y virtualbox
`sudo apt install vagrant ansible virtualbox`

Si el paquete vagrant no está disponible tendrás que añadir manualmente el repo oficial y la clave GPG:

`wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg`
`echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list`
`sudo apt update && sudo apt install vagrant ansible virtualbox`

Tras instalar vagrant debera de clonarse el repositorio

`git clone https://github.com/EGC2425-RaboDeToro-hub/RaboDeToro-hub-1.git`<br>
`cd RaboDeToro-hub-1`

Una vez este dentro del directorio debera de acceder al directorio de vagrant e iniciar la ejecucion del entorno vagrant:

`cd vagrant`<br>
`vagrant up`

Este comando configurará automáticamente el entorno necesario para el proyecto y podra acceder a la pagina a traves de [localhost](localhost:5000).


Ejecución de Pruebas

A continuación, se describen las opciones disponibles para ejectutar los distintos tipos de pruebas:

Pruebas Unitarias:

`rosemary test`

Pruebas de Cobertura:

`rosemary coverage`

Pruebas de Selenium:

`rosemary selenium`

Pruebas de Carga:

`rosemary locust`


### Ejercicio de propuesta de cambio
Cambio Propuesto

Añadir notificaciones para informar a los usuarios sobre nuevos datasets en sus comunidades.
Pasos para Implementar el Cambio

    Crear WI y Rama: git checkout -b feature/community-notifications

Actualizar Modelo: Añadir una tabla notifications con usuario, mensaje y timestamp.

Modificar Controlador: Lógica para crear y enviar notificaciones.

Actualizar Vistas: Añadir una sección para notificaciones.

Escribir Pruebas: Pruebas funcionales con Selenium, pruebas unitarias, pruebas de integración y pruebas de carga Locust.

Integración y Despliegue: Revisar pull request.
                          Fusionar y desplegar con Render. 

### Conclusiones y trabajo futuro
Hemos llegado a diversas conclusiones relacionadas con temas como el trabajo en equipo, la gestión del código o tecnologías relacionadas con el despliegue y automatización.
Hemos aprendido como el trabajo en equipo a veces es mejor que el trabajo en solitario, sobre todo en el momento tareas complejas que previas a su realización necesitan un análisis complejo para una correcta planificación y ejecución. Tambien hemos aprendido herramientas que pueden ayudar al despliegue y gestion de workflows de manera fácil, como Docker o Render, las cuales han permitido correr la aplicación para que sea visible en Internet.
Cabe destacar también la importancia de los workflows para la automatización de procesos repetitivos como el test de las pruebas de código y a la gestion de la integración continua (CI/CD) asegurando un proceso fiable de pruebas, integración y despliegue de la aplicación.
Nos llevamos de este proyecto valiosas lecciones para los siguientes proyectos, como la gestión de las migraciones de la base de datos o la importancia de la planificación previa.