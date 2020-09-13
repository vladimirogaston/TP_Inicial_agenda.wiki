## User story  
**Descripción:** Como administrador de la agenda puedo dar de alta un contacto para poder utilizar su información con posterioridad.   

Tipo de user story: cambio  
Esfuerzo estimado: 8hrs  
Tamaño: S   
Prioridad: Alta

***

### Requisitos asociados   
**REQ-INF:01** El sistema deberá con posterioridad de la ejecución de una solicitud de alta de usuario persistir en el repositorio los siguientes datos.

*Datos personales*
* Nombre
* Apellido
* Teléfono
* Email
* Fecha de cumpleaños
* Tipo de contacto

*Domicilio*  
* Calle
* Atura
* Piso
* Departamento
* Localidad  

**REQ-UI:01** El sistema permitirá al administrador escoger desde un listado desplegable el tipo de contacto.  
**REQ-UI:02** El sistema permitirá al administrador escoger desde un listado desplegable la localidad.

***

## Criterio de aceptación   
Se considerará como aceptada la historia de usuario si se cumplen con los requisitos REQ-INF:01, REQ-UI:01 y REQ-UI:02.   

### Pruebas de aceptación de usuario:   

> Test id: 01  
descripción: El admin completa los campos obligatorios del formulario y la operación se ejecuta con éxito.  
input: El usuario introduce el siguiente juego de datos (*)
output: El sistema retorna feedback notificando el status de la operación.   

(*) Input  
* Nombre: un001
* Apellido: uap001
* Teléfono: 11-1111-1111
* Email: uap@mail.com
* Fecha de cumpleaños: 30 - 05
* Tipo de contacto: 'Trabajo'
* Calle: str001
* Atura: 1010  
* Piso: 1  
* Departamento: a  
* Localidad: loc001  