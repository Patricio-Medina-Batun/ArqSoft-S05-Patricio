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

* **¿Qué principio SOLID aplica el Decorator al no modificar JsonPacienteRepository?**
aplica el de responsabilidad única porque ahora cada clase hace una sola cosa, el repositorio normal solo guarda los datos y el decorador solo se encarga de imprimir los mensajes en la consola, y también el de abierto y cerrado porque le agregamos cosas nuevas sin tocar el archivo original

* **¿Qué principio SOLID aplica el Factory al centralizar la decisión de creación?**
cumple el principio de abierto y cerrado ocp, porque está abierto para extenderse y si mañana queremos agregar otra base de datos solo agregamos un caso nuevo al switch y listo, no tenemos que cambiar todo el código del sistema

* **¿Podrías apilar dos Decorators? Por ejemplo: logging + caché. ¿Cómo lo harías?**
sí se puede, lo haría en el archivo program inyectando uno adentro del otro, primero meto el repositorio real adentro del decorador de caché y luego meto ese decorador adentro del decorador de logging, como si fueran capas de una cebolla porque al final todos usan la misma interfaz

* **¿Dónde agregarías el LoggingPacienteRepository en el diagrama C4 de tu proyecto?**
lo agregaría en el nivel 3 que es el diagrama de componentes, lo pondría adentro del contenedor de infraestructura justo al ladito de donde están los repositorios json y de memoria porque forma parte de esa misma capa de acceso a datos

---

## Cláusula de Uso de Inteligencia Artificial

Durante el desarrollo de este proyecto se utilizó apoyo de herramientas de Inteligencia Artificial (IA) únicamente como recurso complementario de aprendizaje y consulta.

## Objetivo de la práctica

Refactorizar la aplicación web MVC hacia una Arquitectura Hexagonal dividiendo la solución en múltiples proyectos físicos, e implementar una API REST funcional que exponga los casos de uso del sistema comunicándose con la infraestructura a través de puertos y adaptadores.