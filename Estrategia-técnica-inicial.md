# Handbook de Arquitectura

Ya que nuestros socios formadores, la Red de Librerías Independientes (RELI), no cuentan con una solución actual a su problema, optamos por construir una desde cero. En esta página se describe la estrategia técnica inicial con la que se construirá dicha solución. 

## Estructura de alto nivel

La solución técnica se planea dividir en 3 grandes secciones: `frontend`, `backend` y `base de datos`. El `frontend` tendrá como propósito proveer una interfaz gráfica y amigable para que el usuario final interactúe con el sistema. Dicho sistema se encontrará en el `backend`, y se encargará de procesar todas las peticiones que el usuario mande desde el `frontend` y proveer una respuesta con los datos correspondientes a las peticiones. En la `base de datos` se almacenarán todos los datos de las entidades que se administren en el sistema. La base de datos tendrá interacción directa con el `backend`, pero nunca con el `frontend` ni otra aplicación, para disminuir riesgos y asegurar la integridad de los datos. 

## Estrategia y modelo de Arquitectura

Debido a los problemas actuales de RELI y la cantidad de supuestos sobre diferentes detalles que pueden irse resolviendo durante la construcción y desarrollo del proyecto, del lado del `backend` optamos por llevar una arquitectura por capas, `Clean Architecture` en específico. La capacidad de abstracción que nos permite este patrón arquitectural, nos será util para manejar los supuestos de una manera correcta, sin tener que reescribir ningún componente técnico de la solución. 

![Clean architecture diagram](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

Si tienes dudas, no conoces o quieres aprender a detalle `Clean architecture`, por favor lee [éste][1] artículo por Robert Martin (Uncle Bob).

En el lado del `frontend`, decidimos igualmente llevar una arquitectura por capas, en este caso el patron `Compound`. 

![Frontend layer architecture](https://raw.githubusercontent.com/Solify-IT/snorlax/main/docs/Frontend%20Architecture.png)

Como puedes ver, la aplicación se dividirá en 6 capas, cada una con un solo objetivo específico. Se explicarán desde la capa más céntrica:

  * **Component**: será la unidad mínima del proyecto, con la función de mostrar información al usuario. Se construirán con el propósito de reutilizarse la mayor cantidad de veces posibles;
  * **Compound**: encargado de inyectar datos, funciones y lógica a los componentes. Esta capa es añadida a la arquitectura con el propósito de hacer los componentes lo más _testeables_ posibles, sin hacer mock de librerías o clientes de terceros. 
  * **View**: su función principal es armar y juntar diferentes componentes (con sus respectivos `compounds`) y mostrarlos a los usuarios en forma de una página de la aplicación;
  * **Router**: ya que nuestra solución será una SPA (Single Page Application), necesitamos una capa para manejar las diferentes rutas y mostrar sus respectivas `views`. Según lo planeado, [react-router-dom][2] nos ayudaría demasiado para manejar esta capa de abstracción;
  * **Backend Client**: esta capa será la encargada de comunicar toda nuestra interacción (Queries y Mutations) con la API del servicio `backend`; y 
  * **App**: capa encargada de inyectar cualquier dependencia de contexto y manejo de estados a las capas interiores. 

## Stack de tecnologías

Se propusieron los siguientes stacks de tecnologías para construir la solución:

  * PERN ([PostgreSQL][3], [Express][4], [React][5], [Node][6]);
  * [Django][8], [Python][7], [PostgreSQL][3], [React][5]; y
  * [Flask][9], [Python][7], [PostgreSQL][3], [React][5].

Debido a que tenemos poco tiempo para aprender a usar tecnologías y adaptarse a su forma de trabajo, se propone PERN, ya que tendremos un mismo lenguaje de programación tanto en el backend como en el frontend ([TypeScript][10]).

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