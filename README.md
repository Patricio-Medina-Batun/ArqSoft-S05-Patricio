# Arquitectura de Software - Actividad #18 - Práctica .NET: API y Arquitectura Hexagonal

## Información del Estudiante

* **Nombre:** Patricio Medina Batún
* **Grupo:** 1B
* **Cuatrimestre:** Tercer Cuatrimestre
* **Carrera:** Ingeniería en Desarrollo de Software y Negocios Digitales
* **Universidad:** Tecnológico de Software
* **Profesor:** Jorge Javier Pedrozo Romero

---

## Sistema de Gestión de Citas Médicas

Este proyecto es una aplicación desarrollada en .NET que permite administrar información relacionada con pacientes, médicos y citas médicas, siendo este un proyecto académico para el curso de estructura de software.

En esta etapa, el sistema evolucionó de un patrón MVC tradicional a una Arquitectura Hexagonal (Puertos y Adaptadores). Esto permitió separar completamente las reglas del negocio de la tecnología de internet, creando una API REST independiente que consume archivos JSON locales sin afectar el núcleo de la aplicación.

## Características

* Registro y gestión de pacientes, médicos y citas.
* Separación física en capas: Domain, Application, Infrastructure, Web y Api.
* Interfaz web original mantenida intacta (MVC).
* Nueva API REST implementada para el consumo de datos multiplataforma.
* Inyección de dependencias para intercambiar fuentes de datos (memoria o JSON).
* Implementación de la capa de Aplicación mediante Servicios.

## Estructura de la Solución (Arquitectura Hexagonal)

    CitasApp.sln
    ├── CitasApp.Domain/
    │   ├── Models/
    │   └── Interfaces/
    │
    ├── CitasApp.Application/
    │   └── Services/
    │       ├── PacienteService.cs
    │       ├── MedicoService.cs
    │       └── CitaService.cs
    │
    ├── CitasApp.Infrastructure/
    │   └── Repositories/
    │       ├── JsonPacienteRepository.cs
    │       ├── JsonMedicoRepository.cs
    │       └── JsonCitaRepository.cs
    │
    ├── CitasApp.Web/ (Proyecto MVC original)
    │
    └── CitasApp.Api/ (Nueva API REST)
        ├── Controllers/
        │   ├── PacientesController.cs
        │   ├── MedicosController.cs
        │   └── CitasController.cs
        │
        ├── data/
        │   ├── pacientes.json
        │   ├── medicos.json
        │   └── citas.json
        │
        └── Program.cs

## Modelos principales

### Paciente
Contiene información básica de los pacientes: Id, Nombre, Apellido, Email, Telefono.

### Médico
Contiene información profesional de los médicos: Id, Nombre, Apellido, Especialidad, NumeroLicencia.

### Cita
Representa las citas médicas programadas: Id, PacienteId, MedicoId, Fecha, Hora, Motivo, Estado.

## Imágenes y Capturas de Pantalla

![](<Imagenes/Captura de pantalla 2026-06-19 231315.png>)
![](<Imagenes/Captura de pantalla 2026-06-19 231326.png>)
![](<Imagenes/Captura de pantalla 2026-06-19 231401.png>)
![](<Imagenes/Captura de pantalla 2026-06-19 231519.png>)

---

## Preguntas de reflexión

* **¿Por qué los controllers de la API heredan de `ControllerBase` y no de `Controller`?**
heredan de controllerbase porque es una api, y las apis solo mandan datos y no muestran páginas web, así que no necesitamos las vistas html que trae el controller normal

* **¿Por qué `CitasApp.Api` necesita referenciar `CitasApp.Infrastructure` si los controllers nunca la usan directamente?**
la necesita referenciar porque en el archivo program le tenemos que configurar qué repositorios reales vamos a usar, para que todo se inyecte y se conecte aunque los controladores no los toquen directamente

* **Si la clínica quisiera agregar autenticación, ¿en qué capa la implementarías?**
yo la pondría en la capa de la api o en la de aplicación, para que revise las contraseñas y quién entra antes de llegar a la lógica importante del negocio

* **Consume tu API desde el navegador — ¿qué diferencia hay con consumirla desde PowerShell o Terminal?**
en el navegador solo veo todo el texto amontonado en la pantalla blanca, y en la terminal de powershell se ve en formato de código y te da más información de la conexión del servidor

---

## Cláusula de Uso de Inteligencia Artificial

Durante el desarrollo de este proyecto se utilizó apoyo de herramientas de Inteligencia Artificial (IA) únicamente como recurso complementario de aprendizaje y consulta.

## Objetivo de la práctica

Refactorizar la aplicación web MVC hacia una Arquitectura Hexagonal dividiendo la solución en múltiples proyectos físicos, e implementar una API REST funcional que exponga los casos de uso del sistema comunicándose con la infraestructura a través de puertos y adaptadores.