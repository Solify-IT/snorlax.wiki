## Estrategia de entrega

Ya que nuestros socios formadores, la Red de Librerías Independientes (RELI), no cuentan con una solución actual a su problema, optamos por construir una desde cero. En esta página se describe la estrategia técnica inicial con la que se construirá dicha solución. 

## Estrategia y modelo de Arquitectura

Debido a los problemas actuales de RELI y la cantidad de supuestos sobre diferentes detalles que pueden irse resolviendo durante la construcción y desarrollo del proyecto, optamos por llevar una arquitectura por capas, `Clean Architecture` en específico. La capacidad de abstracción que nos permite este patrón arquitectural, nos será util para manejar los supuestos de una manera correcta, sin tener que reescribir ningún componente técnico de la solución. 

![Clean architecture diagram](https://blog.cleancoder.com/uncle-bob/images/2012-08-13-the-clean-architecture/CleanArchitecture.jpg)

Si tienes dudas o no conoces `Clean architecture`, por favor lee [éste](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) artículo por Robert Martin (Uncle Bob)

## Stack de tecnologías

Se propusieron los siguientes stacks de tecnologías para construir la solución:

  * PERN (PostgreSQL, Express, React, Node);
  * Django, Python, PostgreSQL, React; y
  * Flask, Python, PostgreSQL, React.

Debido a que tenemos poco tiempo para aprender a usar tecnologías y adaptarse a su forma de trabajo, se propone PERN, ya que tendremos un mismo lenguaje de programación tanto en el backend como en el frontend (TypeScript).

## Estructura de alto nivel

La solución técnica se planea dividir en 3 grandes secciones: `frontend`, `backend` y `base de datos`. El `frontend` tendrá como propósito proveer una interfaz gráfica y amigable para que el usuario final interactúe con el sistema. Dicho sistema se encontrará en el `backend`, y se encargará de procesar todas las peticiones que el usuario mande desde el `frontend` y proveer una respuesta con los datos correspondientes a las peticiones. En la `base de datos` se almacenarán todos los datos de las entidades que se administren en el sistema. La base de datos tendrá interacción directa con el `backend`, pero nunca con el `frontend` ni otra aplicación, para disminuir riesgos y asegurar la integridad de los datos. 
