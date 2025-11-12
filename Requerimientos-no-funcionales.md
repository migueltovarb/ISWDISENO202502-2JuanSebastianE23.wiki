##  Rendimiento ##   
## RNF 001 ## 
El sistema debe responder a cada solicitud en un tiempo máximo de 2 segundos bajo carga normal.
## RNF 002 ## 
El tiempo de generación de reportes no debe superar los 5 segundos.
## RNF 003 ## 
El sistema debe soportar al menos 100 usuarios concurrentes sin degradar el rendimiento.
## RNF 004 ## 
Las consultas frecuentes deben estar optimizadas mediante índices en MongoDB.
## Seguridad ##
## RNF 005 ## 
El sistema debe implementar autenticación basada en JWT para el acceso de usuarios autenticados.
## RNF 006 ## 
Las contraseñas deben almacenarse mediante hashing seguro (bcrypt o similar).
## RNF 007 ## 
Toda la comunicación cliente-servidor debe realizarse sobre HTTPS.
## RNF 008 ## 
Las acciones sensibles como eliminaciones, cambios de estado, gestión de usuarios deben requerir confirmación y registro.
## Disponibilidad y Fiabilidad ## 
## RNF 009 ## 
El sistema debe mantener una disponibilidad del 99% durante horarios laborales.
## RNF 010 ## 
El sistema debe mantener una disponibilidad del 99% durante horarios laborales.
## RNF 011 ## 
Debe existir un mecanismo de respaldo automático de la base de datos al menos una vez al día.
## RNF 012 ## 
En caso de fallo del sistema, los datos no deben perderse gracias a la persistencia en MongoDB.