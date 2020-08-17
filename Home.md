En esta página se dan las instrucciones de como fue desarrollado la aplicación

**Versión de Angular usada:**
10.0.9

Componentes Usados:
* [PRIMENG](https://www.primefaces.org/primeng/showcase/#/setup)
* * Utilicé todas estas librerías para hacer uso de los panel, button, toas y entre otras cosas.
* [ngx-ui-loader](https://www.npmjs.com/package/ngx-ui-loader)
* * Es un componente que se utiliza para realizar un loading que ocupa toda la pantalla, es muy fácil de usar.
* [ngx-infinite-scroll](https://www.npmjs.com/package/ngx-infinite-scroll)
* * Como su nombre lo indica me permite cargar los datos paginadamente y mostrar los siguientes registros una vez se cargue.
* [ngx-spinner](https://www.npmjs.com/package/ngx-spinner)
* * Es un loading muy bonito, lo utilicé para indicar que el ngx-infinite-scroll está cargando.

**Componentes creados:**
* ### **login**
* * Componente que me permite iniciar sesión en la aplicación a sí como también registrarme.
* Servicios usados para el Login
* * **auth.service.ts**
* * * Sólo se encarga de hacer la petición para la ejecución del Login. Este servicio en su constructor inicializa un BehaviorSubject que es el encargado de validar si un usuario ya inicio sesión o no. el servicio también cuenta con otro método que es para cerrar la sesión terminando el BehaviorSubject y borrando la sesión del usuario del LocalStorage.
* * **users.service.ts**
* * * Este servicio sólo me permite hacer el registro del usuario en https://gorest.co.in/public-api y en la base de datos del servicio propio la administración de usuarios y contraseñas.





* * En este componente como su nombre lo indica, se creó para que el usuario pueda iniciar sesión en el sistema además de que pueda registrarse.


Componentes que se desarrollaron en esta aplicación fueron los siguientes:
