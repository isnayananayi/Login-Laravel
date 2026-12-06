# Laboratorio: Implementación de Login y Registro en Laravel

|  | |
|:---|:---|
| Estudiante | Isnayana Hernandez |
| Cédula | 8-1044-359 |
| Grupo | 1S3122 |
| Docente | Irina Fong |
| Fecha | 23-10-2026 |

---

## 1. Introducción y objetivos

En este laboratorio se desarrolló una aplicación web utilizando el framework Laravel, enfocada en la implementación de un sistema de autenticación mediante las funcionalidades de registro e inicio de sesión. El propósito principal fue comprender cómo Laravel permite gestionar el acceso de los usuarios, validar sus datos y almacenar la información de manera segura en una base de datos.

Durante el desarrollo se trabajó con las rutas, controladores, vistas Blade y migraciones proporcionadas por Laravel UI. También se configuró la conexión con MySQL y se realizaron pruebas para comprobar el funcionamiento del registro de usuarios, la validación de credenciales y el acceso al panel principal de la aplicación.

**Objetivos:**
- Implementar formularios de registro e inicio de sesión utilizando Laravel.
- Configurar la conexión entre Laravel y una base de datos MySQL.
- Comprender la función de las rutas, controladores y vistas dentro del sistema de autenticación.
- Aplicar validaciones a los datos ingresados por los usuarios.
- Verificar el almacenamiento de los usuarios y el funcionamiento del acceso a la aplicación.

## 2. Tecnologías utilizadas

- **PHP:** Lenguaje de programación utilizado para desarrollar la lógica del sistema.
- **Laravel 13:** Framework PHP utilizado para construir la aplicación web.
- **Laravel UI:** Paquete utilizado para generar la estructura de autenticación.
- **MySQL:** Sistema de gestión de bases de datos utilizado para almacenar los usuarios registrados.
- **HTML5:** Estructura de los formularios y páginas web.
- **CSS3 y Sass:** Herramientas utilizadas para los estilos de la aplicación.
- **Bootstrap 5:** Framework CSS utilizado para el diseño de la interfaz.
- **JavaScript:** Utilizado como parte de los recursos del frontend.
- **Vite:** Herramienta para compilar y administrar los recursos del frontend.
- **Composer:** Administrador de dependencias de PHP.
- **Node.js y npm:** Herramientas utilizadas para gestionar las dependencias del frontend.

## 3. Estructura del proyecto

El proyecto utiliza la estructura MVC de Laravel, que permite organizar la aplicación separando las rutas, la lógica de procesamiento y la presentación.

```text
mi-proyecto-laravel/
│
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       ├── Auth/
│   │       │   ├── LoginController.php
│   │       │   ├── RegisterController.php
│   │       │   ├── ForgotPasswordController.php
│   │       │   ├── ResetPasswordController.php
│   │       │   ├── ConfirmPasswordController.php
│   │       │   └── VerificationController.php
│   │       └── HomeController.php
│   │
│   ├── Models/
│   │   └── User.php
│   │
│   └── Providers/
│       └── AppServiceProvider.php
│
├── database/
│   └── migrations/
│       └── create_users_table.php
│
├── resources/
│   ├── views/
│   │   ├── auth/
│   │   │   ├── login.blade.php
│   │   │   └── register.blade.php
│   │   ├── layouts/
│   │   │   └── app.blade.php
│   │   ├── home.blade.php
│   │   └── welcome.blade.php
│   │
│   ├── sass/
│   └── js/
│
├── routes/
│   └── web.php
│
├── public/
├── .env
├── composer.json
└── package.json
```

## 4. Configuración del entorno

Para comenzar se preparó el entorno de desarrollo y se verificaron las versiones de las herramientas necesarias para ejecutar el proyecto.

Posteriormente, se configuró el archivo `.env`, donde se establecen los parámetros de conexión con la base de datos MySQL.

La configuración utilizada para la conexión fue:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=bdlaravel
DB_USERNAME=root
```

El archivo `.env` permite establecer los datos de conexión sin tener que escribirlos directamente dentro del código de la aplicación.

## 5. Configuración de la base de datos y migraciones

Se creó la base de datos `bdlaravel` en MySQL y se configuró Laravel para utilizarla.

Luego se utilizaron las migraciones para generar las tablas necesarias para el funcionamiento del sistema. Entre ellas se encuentra la tabla `users`, que almacena los datos de los usuarios registrados.

La tabla contiene campos como:

- `id`: identificador único del usuario.
- `name`: nombre del usuario.
- `email`: correo electrónico.
- `password`: contraseña almacenada de forma protegida.
- `remember_token`: token utilizado para la funcionalidad de recordar sesión.
- `created_at` y `updated_at`: fechas de creación y actualización del registro.

## 6. Implementación del sistema de autenticación

Para implementar las funcionalidades de autenticación se utilizó Laravel UI, que proporciona una estructura inicial para el registro y el inicio de sesión.

### 6.1. Rutas de autenticación

En el archivo `routes/web.php` se incorporó:

```php
Auth::routes();
```

Esta instrucción registra las rutas necesarias para las funciones de autenticación, como el inicio de sesión, registro y recuperación de contraseña.

También se configuró la ruta `/home`, que permite acceder al panel principal después de iniciar sesión.

### 6.2. Controlador de inicio de sesión

El archivo `LoginController.php` utiliza el trait `AuthenticatesUsers`, encargado de gestionar el proceso de autenticación.

Cuando el usuario introduce su correo electrónico y contraseña, Laravel verifica las credenciales y permite el acceso si son correctas. Después de iniciar sesión, el sistema redirige al usuario hacia `/home`.

### 6.3. Controlador de registro

El archivo `RegisterController.php` utiliza el trait `RegistersUsers`, encargado de gestionar el registro de nuevas cuentas.

Se establecieron validaciones para los datos ingresados:

- El nombre es obligatorio y debe ser una cadena de texto.
- El correo electrónico es obligatorio, debe tener un formato válido y no puede estar registrado previamente.
- La contraseña es obligatoria y debe tener al menos ocho caracteres.
- La confirmación de contraseña debe coincidir con la contraseña ingresada.

Una vez que los datos cumplen con las validaciones, se crea el usuario y se almacena su información en la tabla `users`.

Además, se utiliza `Hash::make()` para proteger la contraseña antes de guardarla en la base de datos.

### 6.4. Modelo User

El archivo `User.php` representa a los usuarios dentro de la aplicación y permite interactuar con sus registros en la base de datos.

En este modelo se establecen los campos que pueden asignarse durante la creación del usuario y los atributos que deben mantenerse ocultos, como la contraseña y el token de sesión.

También se configura el manejo de contraseñas mediante el mecanismo de hash de Laravel.

## 7. Desarrollo de las interfaces

### 7.1. Formulario de inicio de sesión

La vista `login.blade.php` contiene el formulario donde el usuario introduce su correo electrónico y contraseña para acceder al sistema.

El formulario utiliza el método POST y la directiva `@csrf`, que incorpora un token de protección contra solicitudes falsificadas.

También incluye la opción para recordar la sesión y el enlace de recuperación de contraseña.

<img width="732" height="361" alt="image" src="https://github.com/user-attachments/assets/594416e7-5740-413b-b9ac-9a5c1d364e07" />


### 7.2. Formulario de registro

La vista `register.blade.php` permite crear una nueva cuenta dentro de la aplicación.

Contiene los campos de nombre, correo electrónico, contraseña y confirmación de contraseña. Los datos se envían mediante POST a la ruta correspondiente al registro.

<img width="688" height="353" alt="Captura de pantalla 2026-11-05 204713" src="https://github.com/user-attachments/assets/a5684919-054f-4895-8018-85f414182d7d" />


### 7.3. Diseño y navegación

El archivo `layouts/app.blade.php` funciona como plantilla principal de la aplicación. Contiene la barra de navegación y permite mostrar opciones diferentes dependiendo de si el usuario ha iniciado sesión.

Cuando no existe una sesión activa, se muestran las opciones de Login y Register. Cuando el usuario está autenticado, aparece su nombre y la opción para cerrar sesión.

### 7.4. Panel principal

La vista `home.blade.php` corresponde al panel principal al que se dirige el usuario después de iniciar sesión.

El acceso está protegido mediante el middleware `auth`, por lo que es necesario estar autenticado para visualizar esta página.

<img width="737" height="340" alt="Captura de pantalla 2026-11-05 213647" src="https://github.com/user-attachments/assets/424a737c-7b5e-46f7-90f1-e28940af244c" />

<img width="724" height="333" alt="Captura de pantalla 2026-11-05 213657" src="https://github.com/user-attachments/assets/9a8bdd42-0d7c-49bd-b1dd-a692d04428d6" />


## 8. Pruebas de funcionamiento

Una vez configurado el sistema, se realizaron pruebas para comprobar que las funcionalidades de autenticación trabajaran correctamente.

**Pruebas realizadas:**

1. Se accedió al formulario de registro y se ingresaron los datos de un nuevo usuario.
2. Se verificó que el usuario se almacenara correctamente en la base de datos MySQL, dentro de la tabla `users`.
3. Se comprobó que la contraseña se almacenara de forma protegida y no como texto plano.
4. Se utilizó el correo electrónico y la contraseña registrados para iniciar sesión.
5. Se verificó que, después de autenticarse, el sistema redirigiera al usuario hacia el panel principal.
6. Se comprobó la navegación de la aplicación y la opción para cerrar sesión.

**Resultado:** Las pruebas realizadas permitieron comprobar que el registro de usuarios, el almacenamiento en MySQL y el inicio de sesión funcionan correctamente.

<img width="940" height="479" alt="Captura de pantalla 2026-11-05 210325" src="https://github.com/user-attachments/assets/f05c5f83-aeb1-4886-ab59-333e39649bf2" />

<img width="678" height="164" alt="Captura de pantalla 2026-11-05 204757" src="https://github.com/user-attachments/assets/68c47ab2-6784-4f2d-82ba-d4f2c1841c7e" />


## 9. Conclusiones

El desarrollo de este laboratorio permitió comprender cómo Laravel facilita la implementación de un sistema de autenticación mediante herramientas y componentes que ya forman parte de su ecosistema. La utilización de Laravel UI permitió trabajar con una estructura organizada para el registro y el inicio de sesión, mientras que las rutas, controladores y vistas facilitaron la comprensión de cómo se comunican las diferentes partes de la aplicación.

Uno de los aspectos más importantes fue comprobar que los usuarios registrados se almacenan correctamente en MySQL y que las contraseñas se protegen mediante mecanismos de hash. También se pudo observar la importancia de las validaciones y del middleware de autenticación para controlar el acceso a las páginas internas del sistema.

En general, la práctica permitió reforzar los conocimientos sobre Laravel, bases de datos y autenticación web, además de comprender la importancia de implementar controles que protejan el acceso a una aplicación.

## 10. Referencias

- Laravel. (s. f.). *Laravel Documentation*. https://laravel.com/docs
- Laravel. (s. f.). *Laravel UI*. GitHub. https://github.com/laravel/ui
- Bootstrap. (s. f.). *Bootstrap Documentation*. https://getbootstrap.com/docs/5.3/getting-started/introduction/
- MySQL. (s. f.). *MySQL Documentation*. https://dev.mysql.com/doc/

<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

In addition, [Laracasts](https://laracasts.com) contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

You can also watch bite-sized lessons with real-world projects on [Laravel Learn](https://laravel.com/learn), where you will be guided through building a Laravel application from scratch while learning PHP fundamentals.

## Agentic Development

Laravel's predictable structure and conventions make it ideal for AI coding agents like Claude Code, Cursor, and GitHub Copilot. Install [Laravel Boost](https://laravel.com/docs/ai) to supercharge your AI workflow:

```bash
composer require laravel/boost --dev

php artisan boost:install
```

Boost provides your agent 15+ tools and skills that help agents build Laravel applications while following best practices.

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
