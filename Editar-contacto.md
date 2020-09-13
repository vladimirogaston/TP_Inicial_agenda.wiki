## User story   
**Decripción:** Como adminitrador de la agenda puedo editar los datos de un contacto para poder tener sus datos actualizados.

Tipo de user story: feature  
Esfuerzo estimado: 4hrs  
Tamaño: S   
Prioridad: Alta

***

## Criterio de aceptación   
Se considerará como aceptada la historia de usuario si se comprueba que los datos modificados fueron actualizados exitosamente.      

### Pruebas de aceptación de usuario:   

> Test id: 01  
descripción: El administrador selecciona un contacto de la tabla de contactos y presenta un form. con los dato del contacto. Posteriormente modifica los datos y solicita salvar.  
input: Juego de datos de la columna input de la tabla *.
output: El sistema retorna feedback notificando el status de la operación.   

campo | input | updt
-- | -- | --
Nombre | un001 | un002
Apelido | uap001 | uap002
Telefono | 11-1111-1111 | 22-2222-2222
Email | uap@mail.com | uap2@mail.com.xx
Fecha de cumple años | 30-05 | 20-10
Tipo de contacto | Trabajo | Amigo
Calle | str001 | str002
altura | 1010 | 2020
Piso | 1 | 2
Departamento | a | b
Localidad | loc001 | loc002  
