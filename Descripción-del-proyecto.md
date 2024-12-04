<br>
<div align=center>
<h1>Descripcion del Proyecto</h1>
</div>
<br>
<div align=center>
<img src="https://github.com/user-attachments/assets/2780ac75-1f64-48db-b317-0b2e3006e1d5" alt="image" width="600"/>
</div>

<h2>Indice</h2>

1. [Resumen Ejecutivo](#resumen-ejecutivo)
2. [Indicadores del Proyecto](#indicadores-del-proyecto)
3. [Descripción del Sistema](#descripción-del-sistema)
4. [Visión Global del Proceso de Desarrollo](#visión-global-del-proceso-de-desarrollo)
5. [Entorno de Desarrollo](#entorno-de-desarrollo)
6. [Ejercicio de Propuesta de Cambio](#ejercicio-de-propuesta-de-cambio)
7. [Conclusiones y Trabajo Futuro](#conclusiones-y-trabajo-futuro)

## Resumen ejecutivo (800 palabras aproximadamente)
Se sintetizará de un vistazo lo hecho en el trabajo y los datos fundamentales. Se usarán palabras para resumir el proyecto presentado. Contendrá, al menos la siguiente información: 

### Indicadores del proyecto

(_debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces_)

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Moreno Moguel, Juan Antonio](https://github.com/JuanAntonioMorenoMoguel) | HH | XX | YY | 17 | 5 | Create Communities | Crear comunidades de usuarios para que sera mas sencillo el acceso a los datasets 
[Sánchez Gómez, Paula](https://github.com/paulasanchezg) | HH | XX | YY | ZZ | II | Filtering Advancing 
[Reyes Apresa, Mario](https://github.com/marioreyesapresa) | HH | XX | YY | ZZ | II | Download All Datasets 
[Mesa Pérez, Virginia](https://github.com/virmesper) | HH | XX | YY | ZZ | II | Improve Search
[Suárez Linares, Paula María](https://github.com/pausualin) | HH | XX | YY | ZZ | II | View User Profile 
[Morgado Prudencio, José María](https://github.com/josemorgado) | HH | XX | YY | ZZ | II | Remember My Password 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto

### Descripción del sistema (1.500 palabras aproximadamente)
Funcionalidades

RaboDeToro-Hub1 es un sistema avanzado diseñado para la gestión y exploración de conjuntos de datos, enfocado en satisfacer las necesidades tanto de usuarios individuales como de comunidades colaborativas. Este sistema combina una interfaz intuitiva con un conjunto de herramientas potentes que permiten un acceso rápido, flexible y personalizado a información estructurada. Las principales funcionalidades del sistema incluyen:

    Fakenodo: Conexión con una API externa que proporciona datasets simulados para pruebas y exploración. Esta funcionalidad es especialmente útil para usuarios que desean experimentar con datos sin comprometer la seguridad o privacidad de conjuntos reales. Los datasets simulados se generan dinámicamente, garantizando diversidad y relevancia.
    Create Communities: Una herramienta para la creación de comunidades virtuales donde los usuarios pueden colaborar en la gestión, edición y análisis de datasets. Estas comunidades fomentan la interacción entre usuarios con intereses comunes, permitiendo compartir conocimientos y recursos.
    Advanced Filtering: Filtros avanzados diseñados para facilitar la búsqueda de datasets específicos según características clave, como el número de atributos o productos que contienen. Los usuarios pueden definir rangos y criterios personalizados, optimizando el proceso de búsqueda.
    Download All Datasets: Funcionalidad que permite la descarga masiva de múltiples datasets en formatos compatibles como CSV, JSON o ZIP. Esto simplifica la recolección de datos para análisis offline y proyectos de gran escala.
    Reset Your Password: Sistema de recuperación de contraseñas mediante un enlace enviado por correo electrónico, garantizando que los usuarios puedan acceder a sus cuentas de manera segura en caso de pérdida de credenciales.
    View User Profile: Permite a los usuarios visualizar los perfiles y los datasets de otros usuarios, fomentando la transparencia y el intercambio de conocimiento. Esta funcionalidad incluye detalles como nombre, afiliación y contribuciones a proyectos.
    Improve Search: Optimización continua de las búsquedas mediante filtros adicionales, como tamaño del dataset, fecha de creación y popularidad. Esto asegura resultados más relevantes y personalizados para cada usuario.

Arquitectura del Sistema

El sistema RaboDeToro-Hub1 está construido utilizando una arquitectura Modelo-Vista-Controlador (MVC), que separa claramente las responsabilidades entre diferentes componentes. Esto no solo garantiza modularidad y escalabilidad, sino que también facilita el mantenimiento y la evolución del sistema.

    Modelo (Model): La capa de modelo utiliza SQLAlchemy, una biblioteca ORM (Object-Relational Mapping) que simplifica la interacción con la base de datos. Los modelos definen las entidades principales del sistema, como usuarios, datasets, comunidades y sus respectivas relaciones. Por ejemplo, un dataset puede estar asociado con múltiples autores y pertenecer a varias comunidades.
    Vista (View): La capa de vista se encarga de generar interfaces dinámicas y adaptativas basadas en los datos procesados por el controlador. Estas interfaces están diseñadas para ofrecer una experiencia de usuario atractiva y funcional, compatible con diferentes dispositivos y tamaños de pantalla.
    Controlador (Controller): La capa de controlador contiene la lógica de negocio y actúa como intermediaria entre el modelo y la vista. Se encarga de procesar las solicitudes del usuario, aplicar las reglas de negocio y devolver los datos formateados para su presentación.


Relación con Subsistemas

RaboDeToro-Hub1 no funciona de manera aislada, sino que interactúa con varios subsistemas externos e internos que complementan sus funcionalidades. Estos subsistemas incluyen:

    API de Fakenodo:  Proporciona datos simulados para facilitar pruebas y experimentación. Los datasets generados permiten a los usuarios practicar análisis y pruebas sin depender de datos reales, asegurando flexibilidad.
    Render:Una plataforma de despliegue en la nube que aloja la aplicación en producción, garantizando alta disponibilidad y escalabilidad.
    Codacy: Herramienta de análisis de código que asegura el cumplimiento de estándares de calidad, detectando posibles errores y proponUn sistema que permite a los desarrolladores trabajar en un entorno de desarrollo uniforme, minimizando problemas de compatibilidad entre diferentes máquinas.
    Vagrant: Un sistema que permite a los desarrolladores trabajar en un entorno de desarrollo uniforme, minimizando problemas de compatibilidad entre diferentes máquinas.
    GitHub Actions: Automatiza pruebas, integración continua (CI) y despliegue continuo (CD), permitiendo que el equipo de desarrollo mantenga un ciclo de desarrollo ágil y confiable.

Cambios Realizados
A lo largo de su desarrollo, RaboDeToro-Hub1 ha incorporado varias mejoras y funcionalidades nuevas que refuerzan su valor para los usuarios. Algunos de los cambios más significativos incluyen:

    Desarrollo de Fakenodo: Integración de una API para proporcionar datasets simulados. Esto incluyó el diseño de endpoints y pruebas para garantizar la fiabilidad de los datos generados.

     Implementación de Create Communities: Una funcionalidad clave para fomentar la colaboración entre usuarios, permitiendo compartir datasets y conocimientos de manera eficiente.

      Inclusión de Advanced Filtering: Mejora significativa en las opciones de búsqueda, permitiendo a los usuarios encontrar datasets específicos con mayor rapidez y precisión.

      Creación del botón Download All Datasets: Simplificación del proceso de recolección de datos al permitir descargas masivas en un solo paso.

      Desarrollo de Reset Your Password: Sistema robusto y seguro para recuperación de contraseñas, que utiliza correos electrónicos autenticados para proteger las cuentas de los usuarios.

      Implementación de View User Profile: Una nueva funcionalidad que enriquece la experiencia social, permitiendo a los usuarios conocer las contribuciones y trabajos de otros miembros de la plataforma.

      Optimización de Improve Search: Incorporación de filtros avanzados y mejoras en la lógica de búsqueda para ofrecer resultados más relevantes.

      Configuración de Codacy: Asegura que el código cumple con los más altos estándares de calidad, detectando vulnerabilidades y errores potenciales.

Despliegue en Render: Migración del sistema a una plataforma de producción confiable, asegurando rendimiento y estabilidad.

      Integración con Vagrant: Garantiza que todos los desarrolladores trabajen en un entorno de desarrollo homogéneo, reduciendo errores y conflictos.

      Automatización con GitHub Actions: Configuración de workflows para automatizar pruebas, despliegues y otras tareas críticas del ciclo de desarrollo.

### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Metodología

El proyecto sigue una metodología ágil, con iteraciones definidas por milestones (M1, M2, M3). Cada funcionalidad se descompone en Work Items (WI) asignados a los miembros del equipo, y su progreso se gestiona mediante GitHub Projects, organizando las tareas en las columnas To Do, In Progress, Test, In Review, y Done.
Políticas del Equipo

    Política de Ramas:
        main: Código en producción.
        develop: Código en desarrollo.
        feature/xxx: Funcionalidades específicas.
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

Instalación Paso a Paso

    Clonar el Repositorio: git clone https://github.com/EGCETSII/RaboDeToro-hub1.git
                           cd RaboDeToro-hub1

Configurar Vagrant: vagrant up
                    vagrant ssh

Crear Entorno Virtual: python3 -m venv RaboDeToroHub1venv
                       source RaboDeToroHub1venv/bin/activate

Instalar Dependencias: pip install -r requirements.txt

Variables de Entorno: Copiar .env.local.example a .env: cp .env.local.example .env

Ejecutar el Servidor: flask run --host=0.0.0.0 --reload --debug

Ejecutar Pruebas (Ejemplo con notepad): pytest app/modules/notepad/tests/test_unit.py
                                        pytest app/modules/notepad/tests/test_integration.py
                                        locust -f app/modules/notepad/tests/locustfile.py
                                        rosemary selenium notepad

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