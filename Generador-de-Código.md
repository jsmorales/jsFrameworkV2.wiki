> El generador de código queda instalado en el directorio **/usr/bin/** para que pueda ser accedido por consola desde cualquier parte escribiendo **jsFramework** y los parámetros según lo que se necesite.

> Antes de generar cualquier código hay que verificar que el módulo se halla creado en la interfáz de roles, ya que el id del modulo será necesario.

## Generar DAO

Para generar un **DAO** se debe escribir por consola: 

```Shell
jsFramework DAO nombremodulo
```

Se creará un archivo en la carpeta DAO ya listo para añadir las funciones necesarias para hacer consultas en nuestra aplicación.

## Generar controller

Para generar un **controller** se debe escribir por consola: 
```Shell
jsFramework controller nombremodulo id_modulo
```
El id del modulo lo podemos consultar a través de la interfaz de roles en la lista de los módulos.

Se creará un archivo en la carpeta controller ya listo para añadir las funciones necesarias para poder procesar los datos que llegan del DAO.

## Generar module

Para generar un **module** se debe escribir por consola: 
```Shell
jsFramework module nombremodulo id_modulo
```
El id del modulo lo podemos consultar a través de la interfaz de roles en la lista de los módulos.

Se creará un archivo en la carpeta vistas ya listo para poder llamar el contenido y segun los permisos que se hallan creado.

## Generar module_cont

Para generar un **module_cont** se debe escribir por consola: 
```Shell
jsFramework module_cont nombremodulo
```
Se creará un archivo en la carpeta vistas ya listo con la instancia del controlador para añadir el contenido que verá el usuario.

## Generar cont_js

Para generar un **cont_js** se debe escribir por consola: 
```Shell
jsFramework cont_js nombremodulo
```
Se creará un archivo en la carpeta js/scripts_cont con un ejemplo del uso del controlador [jqueryControllerV2](https://github.com/jsmorales/jquery_controllerV2)