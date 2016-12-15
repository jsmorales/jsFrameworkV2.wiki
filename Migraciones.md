> De forma preliminar hay que crear un archivo .sql dentro de la carpeta **db** para que el script lo detecte y pueda afectar la base de datos. Para hacer una migración a la BD, hay que ejecutar por consola dentro del directorio de la aplicación:

```Shell
./jsFramework_migrate
```

Este script le pide los siguientes datos de **MySql**: El usuario, contraseña , nombre de la Base de datos además del nombre del archivo **.sql**. Al ejecutarlo afecta a la base de datos directamente como si se estuviera usando la consola de **mysql** fuera de la aplicación general. 