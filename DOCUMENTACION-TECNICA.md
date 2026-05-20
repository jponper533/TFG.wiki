# Note-Book || Gestoria de notas de IES Juan de la Cierva
## Tematica
 - Gestoria de notas 
## Objetivo
 - Una aplicación que sirve para gestionar notas, el profesor se encargara de crearlo y el alumno de revisar su calificación
## Funcionalidades
- Roles
  - Admin: Podra hacer todo lo relacionado a los dos roles siguientes, borrar o poner asignaturas y poner noticias en el tablon de anuncios
  - Profesor: Podra crear y ver las notas relacionadas a sus asignaturas, ademas de comentarlos
  - Alumno: Podra ver sus notas y noticias.
- Vistas:
  - Home
  - Login
  - Recuperar contraseña
  - Sobre nosotros
  - Contacto
  - CRUD de Usuario
  - CRUD notas
  - CRUD Admin
  - CRUD asignaturas
  - CRUD noticias
  - Vista Perfil
  - Trimestres

## Centralización de los endpoints
Todos los endpoints de la aplicación se encuentran centralizados en un único módulo para facilitar el mantenimiento y la escalabilidad del proyecto.

## Niveles de persistencia
Se define el uso de mecanismos de persistencia según la funcionalidad:

- Login:
  - Uso de localStorage para almacenar el token de sesión
  - Uso de una función en la API con la ayuda de Sanctum para la gestión del estado global del usuario autenticado
## Fetching de datos
La obtención de datos se divide en dos tipos de vistas:

- Vistas dinámicas:

  - Datos obtenidos mediante peticiones a la API
  - Contenido que cambia según la interacción del usuario 

- Vistas estáticas:

  - Contenido fijo o precargado
  - No requiere llamadas constantes al backend
## Autenticación
El sistema de autenticación se basa en:

- JWT (JSON Web Token) para la gestión de sesiones seguras y la validación de usuarios

## Stack tecnológico
  - Backend: Laravel 12 (PHP 8.4)
  - Frontend: ReactJS+ CSS
  - Base de datos: MySQL
  - Entorno: Docker

## Despliegue
  - AWS:
    - RDS: Servicio utilizado para crear y guardar la base de datos de la aplicación
    - EC2: Servicio utilizado para el despliegue del backend con la ayuda de nginx y duckdns
  - Vercel: Utilizado para el despliegue del frontend enlazándolo con el backend gracias al fichero vercel.json y las variables de entorno que puedes poner en vercel