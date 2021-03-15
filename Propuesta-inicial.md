# Propuesta Inicial Reli

En el sistema de Reli estamos considerando tener los siguientes módulos

**Secciones principales:**
* Inventario por cada librería
* Punto de Venta
* Administración

## Inventario

* Gestión de inventario de librerías
* Local por cada librería / usuario
* Entradas y salidas de libros. (Cuando llegan de un proveedor/editorial y cuando son devueltos al mismo proveedor/editorial después de un tiempo de no venderse).

## Punto de Venta

* Cada librería tendrá un usuario propio para manejar su punto de venta, este punto de venta funcionará por turnos.
* El usuario librería podrá abrir turno al iniciar su horario. En el transcurso de este turno habrá dos procesos que se pueden realizar:
  * Entrada de libros (Ingresa un libro al inventario).
  * Salidas de libros (Venta o devolución a editoriales, descuenta un libro del inventario).
* Al cierre del turno se generará un reporte con las entradas y salidas del turno correspondiente con descripción de qué libros entran y qué libros salieron.
* Reportes de entradas (consignas, etc.) y salidas (ventas), estos reportes se podrán visualizar en la plataforma web y en Excel.

## Inventario Global

* Consulta de inventario global de toda la red de la RELI por medio de un buscador. 

## Administración

* Crear usuarios
  * Superusuario (Reli)
  * Administradores (RELI)
  * Usuario (Librerías)

* Reportes 
* Modificaciones al catálogo
  * Registro de libros
    * Contiene todos los datos de los libros
    * Metadatos
    * Estándares de información
  * Poblar el catálogo con bases de datos existentes (google, meta books, isbn db)
  * Actualización de libros

## Reportes

* Generación de salida de libros.
* Generación de ventas de libros.
* Visualización de entrada y salidas por usuarios.

