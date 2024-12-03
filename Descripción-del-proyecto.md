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

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Work Item|
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- | 
[Moreno Moguel, Juan Antonio](https://github.com/JuanAntonioMorenoMoguel) | HH | XX | YY | 17 | 5 | Create Communities | Crear comunidades de usuarios para que sera mas sencillo el acceso a los datasets 
[Sánchez Gómez, Paula](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | Filtering Advanced | Filtrar por número de características y número de productos de los datasets
[Reyes Apresa, Mario](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | Download all datasets | Descarga todos los datasets
[Mesa Pérez, Virginia](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | Improve Search | Mejora la búsqueda pudiendo filtrar por fecha o tamaño de los datasets
[Suárez Linares, Paula María](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | View User Profile | Visualizar los datasets subidos por un usuario 
[Morgado Prudencio, José María](https://github.com/nombredeusuariodegithub) | HH | XX | YY | ZZ | Remember My Password | Recuperar y cambiar su contraseña en caso de que la hayan olvidado a través de un correo electrónico 
**TOTAL** | tHH  | tXX | tYY | tZZ | tII | Descripción breve 

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma: 
  * Horas: número de horas empleadas en el proyecto
  * Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
  * LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
  * Test: solo contar los test realizados por el equipo nuevos
  * Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
  * Work Item: principal WI del que se ha hecho cargo el miembro del proyecto

### Descripción del sistema (1.500 palabras aproximadamente)
Funcionalidades

RaboDeToro-Hub1 es un sistema enfocado en la gestión y exploración de conjuntos de datos, diseñado para satisfacer las necesidades de usuarios que buscan un acceso rápido, flexible y colaborativo a información estructurada. Sus principales funcionalidades incluyen:

    Fakenodo: Conexión con una API para buscar datasets simulados.
    Create Communities: Creación de comunidades para compartir y gestionar datasets.
    Advanced Filtering: Filtros avanzados para buscar datasets por características y productos.
    Download All Datasets: Descarga masiva de datasets en diferentes formatos.
    Reset Your Password: Recuperación de contraseñas olvidadas mediante correo electrónico.
    View User Profile: Visualización de perfiles y datasets de otros usuarios.
    Improve Search: Optimización de búsqueda con filtros avanzados por tamaño y fecha.

Arquitectura del Sistema

El sistema utiliza una arquitectura Modelo-Vista-Controlador (MVC) implementada en Flask para garantizar modularidad, escalabilidad y facilidad de mantenimiento.

    Modelo (Model): Utiliza SQLAlchemy para gestionar la base de datos y define las entidades del sistema (usuarios, datasets y comunidades).
    Vista (View): Responsable de generar las interfaces de usuarios dinámicas y adaptativas a partir de los datos procesados por el controlador.
    Controlador (Controller): Contiene la lógica del negocio y se encarga de procesar solicitudes y coordinar la interacción entre modelos y vistas.

Relación con Subsistemas

    API de Fakenodo: Proporciona datos simulados para la funcionalidad de búsqueda.
    Render: Se utiliza para el despliegue en producción.
    Codacy: Analiza la calidad del código y asegura el cumplimiento de estándares.
    Vagrant: Garantiza un entorno de desarrollo homogéneo.
    GitHub Actions: Automatiza pruebas e integración continua.

Cambios Realizados

    Desarrollo de la funcionalidad Fakenodo para búsquedas simuladas.
    Implementación de Create Communities.
    Inclusión de Advanced Filtering.
    Creación del botón Download All Datasets.
    Desarrollo de Reset Your Password.
    Implementación de View User Profile.
    Optimización de Improve Search.
    Configuración de Codacy para análisis estático del código.
    Despliegue en Render.
    Integración con Vagrant para uniformidad en los entornos de desarrollo.
    Automatización de workflows en GitHub Actions para CI/CD.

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