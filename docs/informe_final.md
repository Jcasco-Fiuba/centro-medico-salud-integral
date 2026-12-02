# Proyecto Integrador: Centro Médico Salud Integral

## Carátula
- **Materia:** Introducción al Desarrollo de Software (Cátedra Lanzillotta)
- **Cuatrimestre:** 2do Cuatrimestre 2026
- **Grupo:** 18 - Seguidores del Loro Matteoli & larp

## Integrantes
- Jorge David Casco Coronel (116199)
- Josefina Abril Najar Gacek (113354)
- Alan Nieves Villagra (113133)
- Jorge Bencomo Navas (116303)
- Federico Nahuel Gioda (116480)
- Nicolás Galizio (116617)
- Cristopher Silva (116121)
- Lorenzo Decillo (116418)

## Resumen
Plataforma web para la gestión de agendas médicas, reserva de turnos online y control de asistencia mediante códigos QR, orientada a optimizar el flujo de pacientes y reducir el ausentismo en el Centro Médico Salud Integral.

## Introducción
El Centro Médico Salud Integral necesita una herramienta que centralice la gestión de agendas, turnos y llegada de pacientes. La solución propuesta permite consultar disponibilidad, reservar y cancelar turnos, confirmar la llegada mediante un código QR y ofrecer a recepción una sala de espera ordenada. Además, el personal administrativo puede mantener los catálogos del centro y consultar indicadores de ocupación y ausentismo.

El alcance inicial se limita a la gestión de turnos y atención ambulatoria. No incluye historia clínica, facturación, pagos, recetas ni videconsultas. La planificación detallada del Hito 1, con requisitos, reglas de negocio, casos de uso, riesgos y decisiones pendientes, se encuentra en `docs/hito1_plan.md`.

## Solución propuesta
Sistema compuesto por un Frontend de acceso a pacientes y un Backoffice de acceso administrativo, interconectados mediante una API RESTful desarrollada en Python con Flask. Se implementa un modelo de check-in automatizado escaneando un código QR generado al momento de reservar el turno dentro de una ventana horaria permitida.

## Tecnología utilizada
- **Backend:** Python, Flask, PyJWT y python-dotenv, librerías estándar (sin utilización de ORMs).
- **Frontend:** Flask, HTML, CSS, Jinja, librería `requests` para comunicación con la API.
- **Base de Datos:** MySQL.
- **Infraestructura:** Docker, GitHub Projects (Scrum/Kanban).
- **Códigos QR:** qrcode y Pillow.
- **Correo eletrónico:** Flask-Mail y SMTP, utilizando HTML y Jinja para hacer los correos. 

## Decisiones de diseño
Se decidió separar el frontend y el backend como aplicaciones Flask independientes. El backend se encarga de procesar las solicitudes, validar los datos, aplicar las reglas de negocio y comunicarse con la base de datos, mientras que el frontend permite la interacción de los usuarios con el sistema y realiza las solicitudes correspondientes a la API.

Esto se hizo con el fin de organizar mejor las responsabilidades de cada componente, facilitando el mantenimiento del código, la identificación de errores y el desarrollo de funcionalidades.

## Dificultades encontradas

- Division del trabajo entre integrantes

- Manejo de Git y Github

- Autenticación y permisos

## Uso de la inteligencia artificial
Durante el desarrollo del proyecto se utilizó inteligencia artificial, principalmente para comprender el código, resolver conflictos y agilizar algunas tareas.

- Se utilizó principalmente para comprender la generación del código QR y su funcionamiento, complementandolo con los repositorios Gradebook proporcionados por la cátedra.

- Se empleó para agilizar el desarrollo del frontend, principalmente en la elaboración de las plantillas HTML. 

- Comprobar si las implementaciones realizadas eran correctas e identificar posibles errores o conflictos.

- Resultó muy útil para comprender rápidamente el código desarrollado por otros integrantes del grupo.

## Funcionalidades o mejoras pendientes

- Boton de cancelación del turno en el correo de reservación de un turno  

- Dockerización del proyecto

- Mantener la API levantada de manera continua e independiente

- Que el administrador pueda crear los turnos por franjas horarias

## Conclusión final
El desarrollo del proyecto nos ayudo a mejorar y consolidar nuestros conocimientos tecnicos, mejorar nuestra comprensión sobre lo que puede causar inconvenientes a lo largo codigo, y a comprender como es el trabajo en equipo en manejo de github y general