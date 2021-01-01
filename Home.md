# Coffaine - Microservicio de ventas

## El nivel de acabado al que se presentan

Nivel hasta 10 puntos

## Justificación de cómo han ido consiguiendo cada uno de los requisitos del microservicio

Requisitos del microservicio básico:

1. **El backend debe ser una API REST tal como se ha visto en clase implementando al menos los métodos GET, POST, PUT y DELETE y devolviendo un conjunto de códigos de estado adecuado.**

2. **Debe tener un frontend que permita hacer todas las operaciones de la API (este frontend puede ser individual o estar integrado con el resto de frontends).**

3. **Debe estar desplegado en la nube y ser accesible en una URL.**

Este microservicio puede accederse mediante la siguiente URL: http://coffaine-sales.herokuapp.com/

4. **La API que gestione el recurso también debe ser accesible en una dirección bien versionada.**

Para acceder a la API debe añadirse lo siguiente a la URL anterior: /api/v1/[nombre del recurso].

Por ejemplo: http://coffaine-sales.herokuapp.com/api/v1/history devuelve el historial de compras de un usuario dado.

5. **Se debe tener una documentación de todas las operaciones de la API incluyendo las posibles peticiones y las respuestas recibidas.**

6. **Debe tener persistencia utilizando MongoDB**

7. **Utilizar gestión del código fuente y mecanismos de integración continua: El código debe estar subido a un repositorio de Github siguiendo Github flow; el código debe compilarse y probarse automáticamente usando Travis.ci en cada commit**

8. **Debe haber definida una imagen Docker del proyecto**

9. **Debe haber pruebas unitarias implementadas en Javascript para el código del backend utilizando Jest (el usado en los ejercicios) o Mocha  y  Chai  o  similar. Como norma general debe haber tests para todas las funciones no triviales de la aplicación. Probando tanto escenarios positivos como negativos.**

10. **Debe haber pruebas de integración con la base de datos.**

11. **Debe tener un mecanismo de autenticación en la API**

Requisitos del microservicio avanzado (para los 10 puntos son necesarias 8 características)

1. **Implementar un frontend con rutas y navegación**

2. **Implementación de pruebas en la interfaz de usuario**

3. **Consumo de algún API externa (distinta de las de los grupos de práctica).**

4. **Uso de redux como forma de gestionar el estado de los componentes de React en el frontend.**

5. **Añadir validación no trivial a los formularios del frontend.**

6. **Uso de mongoose para validar los objetos antes de almacenarlos en la base de datos.**

7. **Tener el API REST documentado con swagger.*

8. **Implementación de un mecanismo de autenticación más completo.**

Requisitos de la aplicación basada en microservicios básica (solo hay 1 requisito)

1. **Interacción completa entre todos los microservicios de la aplicación integrando información.**

Requisitos de la aplicación basada en microservicios avanzada (para los 10 puntos son necesarias 6 características)

Para este caso se especificarán las tareas realizadas por esta pareja para lograr los objetivos comunes de la aplicación.

1. **Implementación del patrón "circuit breaker" en las comunicaciones con otros servicios.**

2. **Tener un front end común que integre los frontends de cada uno de los microservicios.**

3. **Realizar pruebas de integración automatizadas con los otros microservicios utilizando el sistema de integración continua.**

4. **Uso de Kubernetes para el despliegue completo de todos los microservicios.**

5. **Hacer uso de un API Gateway.**

6. **Implementación de un mecanismo de autenticación homogéneo para todos los microservicios.**

## Análisis de los esfuerzos (en horas) dedicadas por cada uno

### Andrés Martínez García

### Antonio Martínez Rojas
