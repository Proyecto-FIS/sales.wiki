# Coffaine - Microservicio de ventas

## El nivel de acabado al que se presentan

Nivel hasta 10 puntos

## Justificación de cómo han ido consiguiendo cada uno de los requisitos del microservicio

<ins>Requisitos del microservicio básico:</ins>

1. **El backend debe ser una API REST tal como se ha visto en clase implementando al menos los métodos GET, POST, PUT y DELETE y devolviendo un conjunto de códigos de estado adecuado.**

Al entrar en http://coffaine-sales.herokuapp.com/api-docs, se puede observar la definición del API REST con los métodos GET, POST, PUT y DELETE implementados en los recursos en los que tiene sentido implemntarlos. Se pueden observar también los códigos de estado devueltos por estos métodos y las razones por las que se devuelven.

2. **Debe tener un frontend que permita hacer todas las operaciones de la API (este frontend puede ser individual o estar integrado con el resto de frontends).**

Hemos creado un frontend común para el proyecto, disponible en http://coffaine.herokuapp.com/. El repositorio de dicho frontend está en https://github.com/Proyecto-FIS/frontend. En la carpeta src/components, existe una carpeta por microservicio con los componentes desarrollados por cada pareja para su microservicio, así como una carpeta Common con los componentes compartidos por el resto de la aplicación.

3. **Debe estar desplegado en la nube y ser accesible en una URL.**

Este microservicio puede accederse mediante la siguiente URL: http://coffaine-sales.herokuapp.com/. Para el despliegue se ha utilizado Heroku usando una imagen Docker del microservicio.

4. **La API que gestione el recurso también debe ser accesible en una dirección bien versionada.**

Para acceder a la API debe añadirse lo siguiente a la URL anterior: /api/v1/[nombre del recurso].

Por ejemplo: http://coffaine-sales.herokuapp.com/api/v1/history devuelve el historial de compras de un usuario dado.

5. **Se debe tener una documentación de todas las operaciones de la API incluyendo las posibles peticiones y las respuestas recibidas.**

Se ha documentado el API del microservicio usando Swagger. Puede consultarse aquí: http://coffaine-sales.herokuapp.com/api-docs

6. **Debe tener persistencia utilizando MongoDB**

El microservicio usa MongoDB para la persistencia de datos. Usamos el ORM Mongoose para acceder a la misma. Los detalles de conexión a la misma están en variables de entorno. Para producción, estamos usando MongoDB Atlas para montar un pequeño cluster para la persistencia de los datos y aumentar la disponibilidad de los mismos. Incluso en la integración continua, instalamos antes de ejecutar los test MongoDB para hacer pruebas de integración. Esto último se puede observar en https://github.com/Proyecto-FIS/sales/blob/main/.github/workflows/test.yml

7. **Utilizar gestión del código fuente y mecanismos de integración continua: El código debe estar subido a un repositorio de Github siguiendo Github flow; el código debe compilarse y probarse automáticamente usando Travis.ci en cada commit**

Para gestionar el código fuente, usamos git y GitHub para el almacenamiento del código en la nube. La URL del repositorio es la siguiente: https://github.com/Proyecto-FIS/sales, y estamos usando GitHub Actions para montar el sistema de integración continua, donde ejecutamos los test previos a la aceptación de cualquier Pull Request, y además tenemos automatizado el despliegue en Heroku. Se puede observar esto en la siguiente carpeta: https://github.com/Proyecto-FIS/sales/tree/main/.github/workflows

Como prácticas de gestión de ramas, usamos GitHub flow. Tenemos habilitada protección a la rama main, siendo necesario realizar un Pull Request con la revisión positiva del código por algún miembro del equipo para hacer fusiones en la misma.

8. **Debe haber definida una imagen Docker del proyecto**

La imagen Docker del microservicio está disponible aquí: https://github.com/Proyecto-FIS/sales/blob/main/Dockerfile

9. **Debe haber pruebas unitarias implementadas en Javascript para el código del backend utilizando Jest (el usado en los ejercicios) o Mocha  y  Chai  o  similar. Como norma general debe haber tests para todas las funciones no triviales de la aplicación. Probando tanto escenarios positivos como negativos.**

Para los test, hemos utilizado Jest como test runner, y Supertest para los test de integración y end-to-end. Los test están disponibles aquí: https://github.com/Proyecto-FIS/sales/tree/main/test. Como se puede observar en estos test, se prueban tanto escenarios positivos como negativos, a fin de que los test aporten utilidad a largo plazo.

10. **Debe haber pruebas de integración con la base de datos.**

En este enlace (https://github.com/Proyecto-FIS/sales/tree/main/test/integration) se pueden ver los test de integración con la base de datos.

11. **Debe tener un mecanismo de autenticación en la API**

La autenticación en este microservicio es delegada al microservicio de usuarios. Todas las URL de este microservicio deben recibir un token del usuario que será validado por el microservicio de usuarios. Estamos usando JWT (JSON Web Tokens) como sistema de autenticación.

<ins>Requisitos del microservicio avanzado (para los 10 puntos son necesarias 8 características)</ins>

1. **Implementar un frontend con rutas y navegación**

Como se puede observan en https://github.com/Proyecto-FIS/frontend/blob/main/src/index.js, estamos usando react-router para implementar un sistema de rutas en el frontend.

2. **Implementación de pruebas en la interfaz de usuario**

Bajo la carpeta __tests__ de cada subcarpeta contenida en el código del frontend (https://github.com/Proyecto-FIS/frontend/tree/main/src) tenemos test unitarios de todos los componentes, servicios y utilidades realizados para el frontend correspondiente a este microservicio.

Las llamadas a la API, Redux y el LocalStorage son mockeadas. Además, no solo comprobamos el renderizado correcto de los componentes sino también su respuesta a eventos del usuario.

3. **Consumo de algún API externa (distinta de las de los grupos de práctica).**

Como este microservicio trata de realizar pagos en la aplicación, hemos consumido el API de Stripe mediante el uso de su SDK para realizar los pagos online, facilitando el cumplimiento de la legislación vigente en este aspecto. El consumo del API se puede observar en las rutas "payment" y "subscription" (https://github.com/Proyecto-FIS/sales/blob/payment/source/routes/)

4. **Uso de redux como forma de gestionar el estado de los componentes de React en el frontend.**

Como se puede observar en https://github.com/Proyecto-FIS/frontend/tree/main/src/redux, tenemos una store de redux definida, así como un conjunto de reducers y acciones para facilitar la gestión dinámica de los datos de la aplicación.

5. **Añadir validación no trivial a los formularios del frontend.**

Tenemos una serie de validadores definidos en la siguiente URL: https://github.com/Proyecto-FIS/frontend/blob/main/src/utils/Validators.js, donde un método de validación no trivial es usando expresiones regulares.

Un ejemplo de un componente correspondiente a este microservicio con un formulario que usa validación reactiva es el siguiente: https://github.com/Proyecto-FIS/frontend/blob/main/src/routes/BillingProfileForm.js

En el ejemplo anterior, se pueden observar los validadores usados en cada uno de los campos del formulario, así como el tratamiento de los errores y la prevención de enviar el formulario si hay errores de validación en el mismo.

6. **Uso de mongoose para validar los objetos antes de almacenarlos en la base de datos.**

Si miramos los ficheros de modelos del microservicio (https://github.com/Proyecto-FIS/sales/tree/main/source/models) los campos de cada modelo presentan validación de datos en su definición.

7. **Tener el API REST documentado con swagger.**

Puede consultarse aquí: http://coffaine-sales.herokuapp.com/api-docs

8. **Implementación de un mecanismo de autenticación más completo.**

Como se dijo antes, la autenticación de este microservicio se ha delegado en el microservicio de usuarios. De todas formas, les hemos proporcionado documentación a dicha pareja para facilitar la implementación de JWT en JavaScript: https://www.youtube.com/playlist?list=PLYQSCk-qyTW2ewJ05f_GKHtTIzjynDgjK

<ins>Requisitos de la aplicación basada en microservicios básica (solo hay 1 requisito)</ins>

1. **Interacción completa entre todos los microservicios de la aplicación integrando información.**

Este microservicio hace uso del microservicio de usuarios para la autenticación, el microservicio de deliveries para enviar entregas de productos que hayan sido comprados y con el microservicio de productos para computar el precio final de los artículos comprados. De forma que este microservicio tiene una interacción completa entre todos ellos.

<ins>Requisitos de la aplicación basada en microservicios avanzada (para los 10 puntos son necesarias 6 características)</ins>

Para este caso se especificarán las tareas realizadas por esta pareja para lograr los objetivos comunes de la aplicación.

1. **Implementación del patrón "circuit breaker" en las comunicaciones con otros servicios.**

Hemos usado HystrixJS para implementar el patrón Circuit Breaker, usado en las comunicaciones con otros microservicios y con la API de Stripe. Además, hemos implementado el Dashboard de Hystrix para monitorizar los flujos de paquetes entre nuestro microservicio y el resto de servicios: http://coffaine-sales.herokuapp.com/hystrix/

2. **Tener un front end común que integre los frontends de cada uno de los microservicios.**

Hemos creado un frontend común para el proyecto, disponible en http://coffaine.herokuapp.com/. El repositorio de dicho frontend está en https://github.com/Proyecto-FIS/frontend. En la carpeta src/components, existe una carpeta por microservicio con los componentes desarrollados por cada pareja para su microservicio, así como una carpeta Common con los componentes compartidos por el resto de la aplicación.

3. **Realizar pruebas de integración automatizadas con los otros microservicios utilizando el sistema de integración continua.**

En las pruebas end-to-end (https://github.com/Proyecto-FIS/sales/tree/main/test/e2e) las rutas que hacen uso de otros microservicios necesitan que los microservicios pertinentes estén arrancados en producción y funcionen adecuadamente. En caso contrario, los test fallarán. Este tipo de test nos ha ayudado mucho para saber cuándo ha habido cambios en la API de algún microservicio que ha afectado a la funcionalidad del nuestro.

4. **Uso de Kubernetes para el despliegue completo de todos los microservicios.**

Hemos creado un repositorio (https://github.com/Proyecto-FIS/kubernetes) donde hemos almacenado los manifiestos para el despliegue en Kubernetes de la aplicación completa (microservicios, API Gateway y frontend). Hemos logrado este despliegue en local haciendo uso de Minikube, aunque los manifiestos son completamente válidos para un despliegue en la nube (como AWS) o en un cluster de equipos que tengamos de forma física (usando kubeadm, por ejemplo).

5. **Hacer uso de un API Gateway.**

En el siguiente repositorio (https://github.com/Proyecto-FIS/api-gateway) hemos configurado un API Gateway para proporcionar un punto de entrada único a la aplicación basada en microservicios (backend). Este API Gateway se encuentra desplegado en la siguiente URL: http://coffaine-api-gateway.herokuapp.com/

Se puede probar usando esta URL para obtener el catálogo de productos de la aplicación: http://coffaine-api-gateway.herokuapp.com/products

6. **Implementación de un mecanismo de autenticación homogéneo para todos los microservicios.**

En una reunión de seguimiento comentamos este tema y nos indicó que con tener la autenticación delegada en el microservicio de usuarios usando JWT era suficiente para cumplir con este punto.

## Análisis de los esfuerzos (en horas) dedicadas por cada uno

Hemos usado la aplicación web de Clockify para tomar nota de las horas de esfuerzo dedicadas por cada uno.

### Andrés Martínez García

Se puede observar el reporte aquí: https://clockify.me/shared/5ff9ffe565e16a4b90d1ed40

Y un detalle de las actividades realizadas aquí: https://clockify.me/shared/5ffa00e9d0277a42967cb29a

### Antonio Martínez Rojas

Se puede observar el reporte aquí: https://clockify.me/shared/5ffa005ed0277a42967cb299

Y un detalle de las actividades realizadas aquí: https://clockify.me/shared/5ffa0167d0277a42967cb29b
