# Handbook de Arquitectura

## Contenido

* [Introducción](#Introducción)
* [Backend](#Backend)
  * [Estructura de alto nivel](#estructura-de-alto-nivel---backend)
  * [Estructura de carpetas](#estructura-de-carpetas---backend)
* [Frontend](#Frontend)
  * [Estructura de alto nivel](#estructura-de-alto-nivel---frontend)
* [Infraestructura](#Infraestructura)

## Introducción.

Ya que nuestros socios formadores, la Red de Librerías Independientes (RELI), no cuentan con una solución actual a su problema, optamos por construir una desde cero. En esta página se describe la estrategia técnica con la que se encuentra construido el proyecto. 

El proyecto se encuentra estructurado en 2 servicios principales:

* Backend
* Frontend

Si queremos ver todos estos servicios y la dependencia entre estos a un alto nivel, el siguiente gráfico nos puede ayudar:

![SnorlaxGeneralView](https://user-images.githubusercontent.com/11434828/117086971-c241ad00-ad13-11eb-9bf7-58bfdb46decf.png)

A continuación describiremos a detalle la arquitectura de cada uno de estos servicios, pero por ahora, podemos comparar la arquitectura general con un Modelo Vista Controlador (MVC), con la única diferencia que `backend` no depende de `database`, si no que completamente lo contrario. En este caso, se hizo una inversión de dependencias, para considerar a la base de datos como un detalle, y así abstraer el "datastore" del proyecto a uno genérico. 

## Backend

Este servicio podría considerarse el corazón del proyecto. Contiene toda la lógica del sistema, desde registrar nuevos libros en el inventario de librerías, hasta administrar los roles de los usuarios. Se decidió escribir este servicio con el lenguaje TypeScript (un super set tipado de JavaScript) en NodeJS. Como servidor HTTP, usamos Express JS, por su simplicidad y flexibilidad a la hora de construir aplicaciones.

### Estructura de alto nivel - Backend

A grandes rasgos, el servicio `backend` es un gran monolito compuesto de múltiples servicios (books, catalogue, libraries, users, etc), con una lógica modular, que está dividida en componentes aún más pequeños. Si analizamos la manera en que están escritos los diferentes componentes del sistema, notaremos que se usa el paradigma de Programación Orientada a Objetos (POO o OOP, por sus siglas en inglés). Decidimos incorporar este paradigma en el proyecto para facilitar la modularización e inversión de dependencias.

Con Programación Orientada a Objetos, Modularización e Inversión de dependencias en el proyecto, la definición de nuestra arquitectura se concretó al implementar Clean Architecture de Robert C. Martin (Uncle Bob). Mostramos un diagrama para ilustrar la arquitectura de alto nivel del servicio `backend`:

![Clean architecture diagram](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

Podríamos dar una explicación a detalle sobre `Clean architecture`, pero creemos que nadie lo puede hacer mejor que su autor original, así que dejamos un [enlace a una publicación][1] al artículo por Robert Martin (Uncle Bob).

### Estructura de Carpetas - Backend

* **src** - Contiene el 100% del código fuente de los componentes del servicio. 
  * **@types** - Dentro de esta carpeta se encuentran las definiciones de tipos usados en todo el servicio. Las definiciones son meramente de utilidad. 
  * **domain** - Es la capa más céntrica de la arquitectura, su núcleo. La lógica y definición de entidades principales y cruciales del sistema. Toda la lógica correspondiente al dominio del proyecto se encuentra aquí dentro. 
    * **model** - Contiene todos los modelos de datos usados en el backend.
  * **infrastructure** - Todo el código de la capa más externa de la arquitectura. Dentro de esta carpeta, encontrarás código relacionado al datastore, servidores HTTP, interacciones y demás.
    * **datastore** - Las implementaciones y adaptadores de todas las maneras en que se pueden persistir los datos de la aplicación. La implementación actual esta pensada para una base de datos relacional PostgreSQL. 
    * **factories** - Contenidas en esta carpeta se encuentran funciones de utilidad para generar datos aleatorios (aunque lo mas parecidos a la realidad) de nuestros modelos. 
    * **integrations** - Dentro de este directorio hay código y clientes de diferentes integraciones (como GoogleBooks, MetaBooks, Firebase) que son consumidas por capas más internas de la arquitectura. 
    * **router** - Aquí se define nuestro servidor HTTP y todos los endpoints disponibles en la API. 
  * **interface** - Equivalente a la capa __Interface Adapters__.
    * **controller** - Los controladores de la aplicación, encargados de pasar los datos de la API en uso a un formato entendible por la aplicación. 
    * **repository** - Aquí dentro se define un repositorio por cada módulo (books, libraries, catalogue, etc) existente en el backend. Los repositorios heredan de un repositorio general que tiene acceso a la implementación actual del datastore. 
* **tests** - Se encuentran todas las pruebas unitarias y de integración de los componentes. 
  * **registry** - En este nivel sucede toda la magia del backend, la inyección de dependencias. Se instancían los objetos de todas las clases existentes en la aplicación y se cumplen las dependencias de sus constructores. 
  * **usecases** - Toda la lógica de los casos de uso se encuentran en archivos llamados "interactuadores" o "interactors", almacenados en este nivel. 
    * **errors** - Todos los errores manejados y controlados de la aplicación están definidos en esta carpeta. 
    * **interactor** - Como mencionamos arriba, la lógica de los casos de uso se encuentra en este directorio. Los interactuadores consumen integraciones, repositorios y otros interactuadores para realizar las tareas requeridas por la aplicación y los usuarios. 
    * **interfaces** - Como realizamos una inversión de dependencias, debemos definir interfaces que las clases de las dependencias implementarán. Todo este código se encuentra escrito en este nivel.
    * **repository** - Las interfaces de los repositorios se encuentran escritas y almacenadas en esta carpeta. 
  * **utils** - Código de utilidad usado por todos los niveles se encuentra dentro de esta carpeta. No pertenece a ninguna capa de la arquitectura. 

## Frontend

Este servicio, construido con React y TypeScript, es el "cliente" con el que el usuario final interactúa. Ya que React funciona como un SPA (Single Page Application, Aplicación de un Sola Página), la primer carga del sistema es relativamente mas lenta que otros sitios en internet, pero las cargas posteriores dentro del sitio son considerablemente mas rápidas que el promedio. 

### Estructura de alto nivel - Frontend

En el lado del `frontend`, decidimos igualmente llevar una arquitectura por capas, en este caso el patron `Compound`. 

![Frontend layer architecture](https://raw.githubusercontent.com/Solify-IT/snorlax/main/docs/Frontend%20Architecture.png)

Como puedes ver, la aplicación se divide en 6 capas, cada una con un solo objetivo específico. Se explicarán desde la capa más céntrica:

  * **Component**: es la unidad mínima del proyecto, con la función de mostrar información al usuario. Se construyen con el propósito de reutilizarse la mayor cantidad de veces posibles;
  * **Compound**: encargado de inyectar datos, funciones y lógica a los componentes. Esta capa es añadida a la arquitectura con el propósito de hacer los componentes lo más _testeables_ posibles, sin hacer mock de librerías o clientes de terceros. 
  * **View**: su función principal es armar y sincronizar diferentes componentes (con sus respectivos `compounds`) y mostrarlos a los usuarios en forma de una página de la aplicación;
  * **Router**: ya que nuestra solución es una SPA, necesitamos una capa para manejar las diferentes rutas y mostrar sus respectivas `views`. Actualmente, [react-router-dom][2] nos ayuda a manejar esta capa de abstracción;
  * **Backend Client**: esta capa es la encargada de comunicar toda nuestra interacción (Queries y Mutations) con la API del servicio `backend`; y 
  * **App**: capa encargada de inyectar cualquier dependencia de contexto y manejo de estados a las capas interiores. 

## Infraestructura

La aplicación en producción se encuentra hospedada en Heroku, un servicio de Web Hosting que nos pareció adecuado para las necesidades y limitaciones del socio formador RELI. Para realizar nuestros deploys, creamos un CI/CD Pipeline que nos automatiza demasiados procesos:

![CICD Pipeline](https://user-images.githubusercontent.com/11434828/117089496-4ea39e00-ad1b-11eb-81d5-6112948c75aa.png)

[1]: https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html
[2]: https://reactrouter.com/
[3]: https://www.postgresql.org/
[4]: https://expressjs.com/
[5]: https://reactjs.org/
[6]: https://nodejs.org/
[7]: https://www.python.org/
[8]: https://www.djangoproject.com/
[9]: https://flask.palletsprojects.com/
[10]: https://www.typescriptlang.org/