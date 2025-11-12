## Gestión de Usuarios y Autenticación ## 
## RF 001 ## 
El sistema debe permitir registrar un nuevo usuario proporcionando nombre completo, correo electrónico, contraseña y rol (cliente, empleado o administrador).
## RF 002 ## 
El sistema debe validar que el correo electrónico ingresado no esté previamente registrado antes de crear la cuenta.
## RF 003 ## 
El sistema debe validar el formato del correo y la complejidad mínima de la contraseña mínimo 8 caracteres, combinación de letras y números.
## RF 004 ## 
El sistema debe enviar un mensaje de confirmación al usuario cuando el registro sea exitoso.
## RF 005 ## 
El sistema debe permitir a los usuarios registrados iniciar sesión ingresando correo y contraseña.
## RF 006 ## 
Si las credenciales son incorrectas, el sistema debe mostrar un mensaje de error.
## RF 007 ## 
El sistema debe generar y validar tokens JWT para mantener sesiones seguras y controladas.
## RF 008 ## 
El sistema debe permitir la recuperación de contraseña enviando un enlace temporal vigente por 15 minutos al correo registrado.
## RF 009 ## 
El sistema debe permitir a los administradores gestionar usuarios activar, desactivar o eliminar cuentas.
## RF 010 ## 
El sistema debe registrar todas las acciones administrativas realizadas sobre las cuentas de usuario.
## Gestión de Reclamos ##
## RF 011 ## 
El sistema debe permitir a los clientes registrar un reclamo especificando descripción, tipo o categoría y archivos adjuntos opcionales.
## RF 012 ## 
El sistema debe asignar automáticamente la fecha, hora y estado inicial “Pendiente” al crear un reclamo. 
## RF 013 ## 
El sistema debe almacenar todos los reclamos en la base de datos MongoDB.
## RF 014 ## 
El sistema debe permitir a los clientes consultar únicamente sus propios reclamos.
## RF 015 ## 
El sistema debe permitir a los administradores y empleados consultar todos los reclamos existentes.
## RF 016 ## 
El sistema debe permitir filtrar reclamos por estado (“Pendiente”, “En proceso”, “Resuelto”, “Rechazado”).
## RF 017 ## 
El sistema debe permitir buscar reclamos por palabra clave o número de reclamo.
## RF 018 ## 
El sistema debe permitir a los administradores actualizar el estado de un reclamo y registrar la fecha, hora y usuario responsable del cambio.
## RF 019 ## 
El sistema debe notificar automáticamente al cliente cuando el estado de su reclamo cambie.
## RF 020 ## 
El sistema debe permitir a los administradores asignar reclamos a empleados disponibles.
## RF 021 ## 
El sistema debe notificar al empleado asignado sobre el nuevo reclamo.
## RF 022 ## 
El sistema debe permitir a los empleados actualizar el estado del reclamo asignado (por ejemplo, “En proceso” o “Resuelto”).
## RF 023 ## 
El sistema debe permitir registrar comentarios internos en los reclamos por parte de empleados y administradores.
## RF 024 ## 
Los comentarios deben incluir fecha, hora y autor.
## RF 025 ## 
Los comentarios internos no deben ser visibles para los clientes.
## Reportes, Estadísticas y Descargas ## 
## RF 026 ## 
El sistema debe permitir generar reportes de reclamos por fecha, estado o usuario.
## RF 027 ## 
Los reportes deben poder descargarse en formato PDF o Excel.
## RF 028 ## 
El sistema debe mostrar estadísticas gráficas (barras o pastel) de reclamos por estado, mes y usuario.
## RF 029 ## 
El sistema debe mostrar el total de reclamos registrados, resueltos y pendientes.
## RF 030 ## 
El tiempo de generación de reportes no debe superar los 5 segundos.
## Notificaciones ## 
## RF 031 ## 
El sistema debe enviar notificaciones automáticas por correo o en la interfaz cuando se cree, asigne o actualice el estado de un reclamo.
## RF 032 ## 
El usuario debe poder consultar un historial de notificaciones en su panel personal.
## Control de Acceso y Seguridad ## 
## RF 033 ## 
El sistema debe aplicar control de acceso basado en roles (Cliente, Empleado, Administrador).
## RF 034 ## 
Cada rol debe tener permisos específicos sobre las funcionalidades disponibles.
## RF 035 ## 
Los datos sensibles (contraseñas, tokens) deben almacenarse cifrados.
## RF 036 ## 
El sistema debe invalidar automáticamente las sesiones inactivas después de un periodo configurable.
