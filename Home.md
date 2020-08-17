En esta página se dan las instrucciones de como fue desarrollado la aplicación

**Versión de Angular usada:**
10.0.9

Nota: no olvidar ejecutar el comando 
``npm install``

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

* ### **createposts**
* * * En este componente se crean los posts del usuario permitiendo crear un título, un cuerpo y una imagen para ser publicados.
* Servicios usados para createposts
* * **posts.service.ts**
* * * Este servicio me permite crear los posts tanto en https://gorest.co.in/public-api  y mi base de datos, para a sí llevar más fácilmente los post publicados por el usuario. También me consulta la información en ambos servicios.

* ### **home**
* * * Este componente muestra la información de los posts que se han creado, en éste se encuentra el componente createposts.
* Servicios usados para home
* * **posts.service.ts**
* * * Como se puede observar este componente comparte el mismo servicio que el componente createposts.

**### Importante**

Las configuraciones a los accesos a las apis se encuentran en la carpeta environments que contiene lo siguiente:

**apiURLgorest: 'https://gorest.co.in/public-api'**: Es la url de la api de gorest para el registro y consulta de usuarios y posts.
**apiURL: 'http://localhost:53409/api'**: Es la api personal donde se encuentra la información del usuario como correo y clave, también es donde se registran los posts creados.
**imgURL: 'http://localhost:53409/StaticFiles/Images/'**: es la ruta de las imagenes cargadas por el usuario, solo aplican para los nuevos posts.
**token: '9964487d9d8e191eeb927af3f9f63658cd4cb8a4687c773213a2e595d32a7717'**: Es el token que habilita gorest.co.in

