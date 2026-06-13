# Arquitectura de Software - Actividad #14 - Práctica .NET: Implementar MVC con ASP.NET Core

## Información del Estudiante

* **Nombre:** Patricio Medina Batún
* **Grupo:** 1B
* **Cuatrimestre:** Tercer Cuatrimestre
* **Carrera:** Ingeniería en Desarrollo de Software y Negocios Digitales
* **Universidad:** Tecnológico de Software
* **Profesor:** Jorge Javier Pedrozo Romero

---

## Sistema de Gestión de Citas Médicas

Este proyecto es una aplicación web MVC desarrollada en .NET que permite administrar información relacionada con pacientes, médicos y citas médicas, siendo este un proyecto académico para el curso de estructura de software.

El sistema facilita el registro y visualización de pacientes, médicos y citas, organizando la información mediante el patrón de arquitectura Modelo-Vista-Controlador (MVC). Esto permite mantener una estructura ordenada, escalable y fácil de mantener.

## Características

* Registro y gestión de pacientes.
* Registro y gestión de médicos.
* Administración de citas médicas.
* Organización mediante arquitectura MVC.
* Interfaz web desarrollada con Razor Views.
* Separación clara entre modelos, vistas y controladores.
* Código estructurado para futuras ampliaciones.

## Cómo funciona el sistema

* **Inicio de la aplicación:** El usuario accede al sistema desde el navegador.
* **Gestión de pacientes:** Se pueden visualizar y administrar los datos de los pacientes.
* **Gestión de médicos:** Se registran y consultan médicos con su especialidad y número de licencia.
* **Gestión de citas:** Se programan citas asociando pacientes y médicos.
* **Controladores MVC:** Procesan las solicitudes y retornan las vistas correspondientes.
* **Modelos:** Representan las entidades principales del sistema.
* **Vistas:** Presentan la información de manera visual e interactiva.

## Estructura del proyecto

    CitasApp/
    ├── Areas/
    │   └── Identity/
    │
    ├── Controllers/
    │   ├── HomeController.cs
    │   ├── PacienteController.cs
    │   ├── MedicoController.cs
    │   └── CitaController.cs
    │
    ├── Data/
    │   ├── ApplicationDbContext.cs
    │   ├── Pacientes.json
    │   ├── Medico.json
    │   └── Cita.json
    │
    ├── Migrations/
    │
    ├── Models/
    │   ├── Paciente.cs
    │   ├── Medico.cs
    │   ├── Cita.cs
    │   ├── EstadoCita.cs
    │   └── ErrorViewModel.cs
    │
    ├── Properties/
    │
    ├── Views/
    │   ├── Cita/
    │   │   ├── Crear.cshtml
    │   │   ├── Index.cshtml
    │   │   └── PorPaciente.cshtml
    │   │
    │   ├── Home/
    │   │   ├── Index.cshtml
    │   │   └── Privacy.cshtml
    │   │
    │   ├── Medico/
    │   │   ├── Crear.cshtml
    │   │   ├── Detalle.cshtml
    │   │   └── Index.cshtml
    │   │
    │   ├── Paciente/
    │   │   ├── Crear.cshtml
    │   │   ├── Detalle.cshtml
    │   │   └── Index.cshtml
    │   │
    │   └── Shared/
    │       ├── _Layout.cshtml
    │       ├── _LoginPartial.cshtml
    │       ├── _ValidationScriptsPartial.cshtml
    │       └── Error.cshtml
    │
    ├── wwwroot/
    │   ├── css/
    │   ├── js/
    │   └── lib/
    │
    ├── Program.cs
    ├── appsettings.json
    ├── appsettings.Development.json
    ├── CitasApp.csproj
    ├── CitasApp.slnx
    ├── README.md
    ├── .gitignore
    └── .gitattributes

## Imágenes y Capturas de Pantalla

* Inicio 
* Citas 
* Médicos 
* Pacientes 

## Modelos principales

### Paciente
Contiene información básica de los pacientes:
* Id
* Nombre
* Apellido
* Email
* Telefono

### Médico
Contiene información profesional de los médicos:
* Id
* Nombre
* Apellido
* Especialidad
* NumeroLicencia

### Cita
Representa las citas médicas programadas:
* Id
* PacienteId
* MedicoId
* Fecha (DateOnly)
* Hora (TimeOnly)
* Motivo
* Estado (Pendiente, Confirmada, Cancelada)

## Archivos principales

* **Program.cs** – Configuración principal y arranque de la aplicación.
* **Controllers/** – Controladores encargados de gestionar las solicitudes.
* **Models/** – Entidades principales del sistema.
* **Views/** – Interfaz visual para los usuarios.
* **Data/** – Configuración y acceso a datos.
* **wwwroot/** – Recursos estáticos como CSS, JavaScript e imágenes.
* **appsettings.json** – Configuración general del proyecto.

---

## Preguntas de reflexión

* **¿Qué proyecto cambiarías si mañana decides guardar los datos en una base de datos SQL en lugar de JSON?**
cambiaría el de infraestructura porque ahí es donde pusimos los repositorios de los datos, así que ahí pondría lo de sql

* **¿Qué proyecto cambiarías si quieres agregar una API REST para la app móvil?**
creo que cambiaría el web o haría uno nuevo para la api porque es la parte de afuera que se conecta con los usuarios

* **¿Por qué `Domain` no debe referenciar a `Infrastructure`?**
porque el dominio es lo principal de la app y no tiene que saber nada de las bases de datos o de internet para que no se rompa todo si cambiamos algo

* **Ahora que lo viviste — ¿por qué se hizo en una rama y no en `main`?**
se hizo en una rama para no echar a perder el código que ya funcionaba en el main por si me equivocaba moviendo las carpetas

---

## Cláusula de Uso de Inteligencia Artificial

Durante el desarrollo de este proyecto se utilizó apoyo de herramientas de Inteligencia Artificial (IA) únicamente como recurso complementario de aprendizaje y consulta.

## Objetivo de la práctica

Refactorizar la aplicación web MVC hacia una Arquitectura Hexagonal dividiendo la solución en múltiples proyectos físicos.