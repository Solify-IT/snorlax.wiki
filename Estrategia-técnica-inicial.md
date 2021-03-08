## Estrategia de entrega

Ya que nuestros socios formadores, la Red de Librerías Independientes (RELI), no cuentan con una solución actual a su problema, optamos por construir una desde cero. En esta página se describe la estrategia técnica inicial con la que se construirá dicha solución. 

## Estrategia y modelo de Arquitectura

Debido a los problemas actuales de RELI y la cantidad de supuestos sobre diferentes detalles que pueden irse resolviendo durante la construcción y desarrollo del proyecto, optamos por llevar una arquitectura por capas, `Clean Architecture` en específico. La capacidad de abstracción que nos permite este patrón arquitectural, nos será util para manejar los supuestos de una manera correcta, sin tener que reescribir ningún componente técnico de la solución. 

### Stack de tecnologías

Se propusieron los siguientes stacks de tecnologías para construir la solución:

  * PERN (PostgreSQL, Express, React, Node);
  * Django, Python, PostgreSQL, React; y
  * Flask, Python, PostgreSQL, React.

Se usará PERN, ya que tendremos un mismo lenguaje de programación tanto en el backend como en el frontend (TypeScript). 
