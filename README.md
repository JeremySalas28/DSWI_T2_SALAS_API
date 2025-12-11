Instrucciones para ejecutar el proyecto Library API
Este proyecto es una API desarrollada en ASP.NET Core (.NET 8) con base de datos MySQL/MariaDB. A continuación se detallan los pasos necesarios para levantar el entorno y ejecutar la aplicación correctamente.

1. Verifica que tienes instalado .NET 8 SDK
Confirma que tu entorno tiene el SDK de .NET 8 disponible.

2. Asegúrate de tener acceso a una base de datos MySQL o MariaDB
Debes contar con las credenciales necesarias: host, puerto, nombre de base de datos, usuario y contraseña.

3. Instala la herramienta de línea de comandos de Entity Framework Core (opcional)
Esto facilita la ejecución de migraciones y comandos relacionados con la base de datos.

4. Configura el archivo de entorno .env
Copia el archivo de ejemplo .env.example, renómbralo como .env y actualiza las variables con tus credenciales de conexión a la base de datos.

5. Crea la base de datos en MySQL
Asegúrate de que la base de datos especificada en el archivo .env exista antes de aplicar las migraciones.

6. Aplica las migraciones de Entity Framework Core
Esto generará las tablas necesarias en la base de datos para que la API funcione correctamente.

7. Ejecuta el proyecto en modo desarrollo
Levanta la API utilizando el proyecto principal ubicado en la carpeta src/Library.API.

8. Accede a la interfaz Swagger
Una vez que la API esté corriendo, abre el navegador y accede a la URL que aparece en la consola. Por defecto suele ser http://localhost:5185/swagger.

9. Verifica que los endpoints funcionen correctamente
Puedes probar los endpoints principales desde Swagger, como listar libros, crear nuevos, registrar préstamos o dar de baja un libro.

10. Si necesitas depurar o revisar los comandos SQL
En modo desarrollo, la consola mostrará los comandos SQL ejecutados por Entity Framework Core.

11. Si tienes problemas con las migraciones
Puedes generar un script SQL con las migraciones y ejecutarlo manualmente en tu base de datos.