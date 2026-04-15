# Laboratorio - Documentación

## Información General
Este repositorio contiene el desarrollo del laboratorio asignado, cumpliendo con los requerimientos establecidos en clase.  
La documentación ha sido estructurada de manera clara, limpia y organizada para facilitar su comprensión.

---

##  Fecha de Ejecución del Laboratorio
**Fecha:** 15 de abril de 2026

---

##  Entrega en el Repositorio
Este repositorio incluye:

- Código fuente del laboratorio.
- Archivo README.md con toda la documentación solicitada.
- Organización clara mediante títulos y subtítulos.
- Presentación limpia, ordenada y fácil de leer.

---


##  Información del Estudiante (Footer)

---
Este laboratorio ha sido desarrollado por el estudiante de la Universidad Tecnológica de Panamá:

- **Nombre:** Pablo Pimentel  
- **Correo:** pablo.pimentel@utp.ac.pa  
- **Curso:** Desarrollo de Software  
- **Instructor del Laboratorio:** Irina Fong  

---
## Introducción

Este laboratorio tiene como objetivo aplicar la arquitectura MVC (Modelo - Vista - Controlador) utilizando Laravel, permitiendo una correcta organización del código y separación de responsabilidades.

En esta arquitectura:

- **Modelos (Models):** Se encargan de la interacción con la base de datos, representando las tablas y gestionando la lógica de negocio.
- **Vistas (Views):** Son la parte visual del sistema, donde se muestra la información al usuario utilizando Blade.
- **Controladores (Controllers):** Manejan la lógica de la aplicación, procesan las solicitudes del usuario y conectan los modelos con las vistas.
- **Rutas (Routes):** Definen las URLs de la aplicación y dirigen las peticiones hacia los controladores correspondientes.

Durante el desarrollo del laboratorio, se utilizaron los siguientes comandos de Laravel para la gestión de migraciones:

php artisan make:model NombreModelo -m
php artisan migrate
php artisan migrate:rollback
php artisan migrate:fresh

Durante el desarrollo del laboratorio se presentaron algunas dificultades, entre ellas:

Errores en migraciones:
En algunos casos las tablas no se creaban correctamente debido a conflictos en las migraciones.
Solución: Se utilizó el comando php artisan migrate:fresh para reiniciar las migraciones.
Configuración del archivo .env:
Problemas de conexión con la base de datos por credenciales incorrectas.
Solución: Se revisaron y corrigieron los datos de conexión (DB_DATABASE, DB_USERNAME, DB_PASSWORD).
Instalación de dependencias:
Algunos paquetes no estaban correctamente instalados.
Solución: Se ejecutó el comando composer install para instalar todas las dependencias necesarias.
Problemas con rutas o controladores:
Algunas rutas no funcionaban correctamente.
Solución: Se verificó la correcta definición en el archivo web.php y la relación con los controladores.


***imagenes 
<img width="1255" height="516" alt="Captura de pantalla 2026-04-15 100310" src="https://github.com/user-attachments/assets/e69f092d-75d0-4468-b3f8-545eabefedef" />
<img width="1276" height="515" alt="Captura de pantalla 2026-04-15 100328" src="https://github.com/user-attachments/assets/46ed9cb5-0925-4575-9733-533432e9c82d" />
<img width="834" height="484" alt="Captura de pantalla 2026-04-15 092541" src="https://github.com/user-attachments/assets/f719cf51-f590-464e-b48d-b1391559e457" />
<img width="1044" height="483" alt="Captura de pantalla 2026-04-15 092522" src="https://github.com/user-attachments/assets/d7cf904b-439a-4efe-9816-499e9cfc1415" />
<img width="931" height="461" alt="Captura de pantalla 2026-04-15 092509" src="https://github.com/user-attachments/assets/bbb6d213-b9fa-4f88-b740-955370d3c71a" />
<img width="898" height="490" alt="Captura de pantalla 2026-04-15 092452" src="https://github.com/user-attachments/assets/007e6303-a109-43c8-959c-7be79135332f" />


**referencias 
https://youtu.be/GZMGyYNq3hE?si=ryxPVvJ_gMBnZnIY
https://youtu.be/2qgS_MCvDfk?si=gtPbUfb_YdU_wjN9
https://youtu.be/-uERuBkURfM?si=8UAdKy17WD6tQ9cH
 Nota: Esta asignación corresponde a la columna de Proyectos / Charlas.
