# Estructura

> Este framework esta constituido por 4 secciones generales las cuales vamos a ver en detalle.

## DAO
DAO es la que interactúa con la base de datos, el [trait](http://php.net/manual/es/language.oop5.traits.php) **GenericoDAO** contiene todas las funciones que ejecutan las peticiones a la base de datos y devuelve un objeto con el resultado de la ejecución.

Cada uno de estos métodos son llamados por el controlador que se defina en **controller** con el mismo nombre del módulo.

## controller
La capa controller es el controlador de la aplicación de lado de **PHP**, nos permite controlar todo lo que el usuario ve en la interfaz, también el procesamiento de los datos devueltos por **DAO**.

## vistas
Las vistas se dividen en 3 partes, la primera definida como **module** es en donde se hace la instancia de la clase que permite crear el ambiente general de nuestra aplicación, llamada de complementos, hojas de estilos y estructura general de la página. 

La segunda parte definida como **module_cont** es en donde se maneja el contenido del modulo, es donde se instancia el controlador para mostrar los datos procesados por el mismo.

La tercera parte son los **formularios** que se tratan como vistas parciales.

## js/scripts_cont
Este es el directorio en donde se almacenan los scripts en los cuales se usa el plugin [jqueryControllerV2](https://github.com/jsmorales/jquery_controllerV2), este plugin hace las veces de capa de controlador para los **CRUD** de lado de **JavaScript**.