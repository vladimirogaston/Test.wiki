## User story   
**Descripción:** Como *administrador* puedo *dar de alta un usuario* para poder mantener sus datos y utilizarlos con posterioridad.   
**Valoración:** Prioridad: alta | Riezgo: bajo | Esfuerzo: 24hrs | Tamaño: M | Volatilidad: baja   

**REQ-INF: 01** Durante el alta de contacto el administrador podrá ingresar los siguientes datos del contacto.

*Datos esenciales*  
* Nombre (Restricciones: el campo es obligatorio, máximo 50 caracteres, no puede tener caracteres que no sean letras, no puede tener espacios en blanco)  
* Fecha de cumpleaños (Restricciones: es opcional, un més y un día sin el año porque no es requerido.)  

*Contacto:*  

* Teléfono (Restricciones: el campo es obligatorio, debe ser un número entero positivo de 10 caracteres)
* Email(Restriciones: el campo es opcional, debe ser un email, máximo 30 caracteres)  
* Tipo de contacto (Restricción: debe referenciar a una entidad persistida)

*Domicilio:*  
 - calle (Restricciones: debe tener como máximo 30 caracteres)  
 - atura (debe ser un número de como máximo 5 digitos)  
 - piso (debe ser un número de como máximo dos digitos)  
 - departamento (debe ser de dos chars)  
 - localidad (Restricción: debe referenciar a una entidad persistida)

### Requisitos adicionales

**REQ-UI: 01** El formulario debe presentar un listado desplegable de tipos de contactos para que el administrador pueda escoger uno.  
**REQ-UI: 02** El formulario debe presentar un listado desplegable de localidades para que el administrador poueda escoger una.

***
## Pruebas de aceptación de usuario.
    Test nr: 001
    Test id: Alta de usuario exitosa.
    Input: El administrador completa el formulario respetando las restricciones de cada campo.
    Pre: No existe persistida una entidad que impida la ejecución de la operación por duplicidad de atributos que son clave primaria.
    Post: El sistema ejecuta la solicitud y retorna feedback del resultado de la operación.  

    Test nr: 002
    Test id: Alta de usuario fallida.
    Input: El administrador completa el formulario introduciendo datos que no cumplen con las restricciones indicadas.
    Pre: --
    Post-01: El sistema no ejecuta la soicitud y retorna feedback del resultado fallido de la operación.  

    Test nr: 003
    Test id: Alta de usuario fallida por violación de unicidad de clave primaria.
    Input: El administrador completa el formulario introduciendoi datos que no cumplen con las restricciones indicadas.
    Pre-01: Existe persistido un contacto que cumple con algunos campos que deben ser únicos.
    Post-01: El sistema no ejecuta la soicitud y retorna feedback del resultado fallido de la operación.  

### Criterios de aceptación   
La historia de usuario se considerará completa si y solo sí cumple con los requisitos REQ-INF:01, REQ-UI:01 y REQ-UI:02 así como también pase de forma exitosa y verificable las pruebas de aceptación de usuarios planificadas.