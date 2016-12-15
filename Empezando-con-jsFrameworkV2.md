## Acceder a la Aplicación
Ingresamos por **http://localhost/nombreApp/**, el usuario: **root** y contraseña: **12345** por defecto.

## Registrar un Módulo

###### Modo Gráfico
Para registrar un módulo hay que entrar a la sección de **roles**, el link esta ubicado en la barra superior en el menú de Usuario/Configuración/Roles.

Al dar click en el botón "nuevo rol", al lado de  la lista de módulos hay un botón + para añadir uno nuevo, al desplegar esta lista se ve el **id** del modulo y el **nombre** respectivamente, necesarios para poder generar el resto del código.

###### Por consola
Los modulos se pueden crear, consultar y eliminar por consola de la siguiente manera:
## Crear
Recibe como parámetro -c y el nombre del modulo que queremos crear.

``
./jsFramework_modulos -c nombreModulo
``

## Consultar Todos
Recibe como parámetro -l.

``
./jsFramework_modulos -l
``

## Eliminar
Recibe como parámetro -r y el id del módulo en este caso 10.

``
./jsFramework_modulos -r 10
``

## Creación de permisos
Luego de crear el módulo se deben crear los permisos para el tipo de usuario según sea requerido, los permisos para cada módulo de forma general son Crear, Editar, Eliminar y Consultar. 

En el menú Usuario/Configuración/Roles, se hace click en nuevo rol, se debe seleccionar el tipo de usuario y el módulo, mas los permisos que se le desean dar para ese tipo de usuario y se da click en guardar.

El compendio de estos permisos son los roles que se asignan a cada usuario y controlar cada una de las acciones de los mismos.

## Crear Módulo
Un módulo como tal es la unión de las 3 capas PHP (DAO, controller, vistas module) y la capa de JavaScript (jquerycontrollerV2).

###### Crear DAO
Se usa el generador de código, para [DAO](https://github.com/jsmorales/jsFramework/wiki/Generador-de-C%C3%B3digo#generar-dao), quedando un archivo de la siguiente forma:

> pruebaDAO.php

```PHP
<?php
/**/
	include_once 'genericoDAO.php';
		
	class pruebaDAO {
		
    use  GenericoDAO;

		public $q_general;
		
		
		//Funciones------------------------------------------
		//Espacio para las funciones en general de esta clase.
		
	}
?>
``` 
Para añadir una función se hace dentro de la clase de la siguiente forma:

```PHP
<?php
/**/
	include_once 'genericoDAO.php';
		
	class pruebaDAO {

    use GenericoDAO;
		
		public $q_general;
		
		
		//Funciones------------------------------------------
		//Espacio para las funciones en general de esta clase.

		public function getPruebaAll(){

			$this->q_general = "select * FROM `prueba`";		
			
			return $this->EjecutarConsulta($this->q_general);
		}
		
	}
?>
``` 

Esta función se declara public para poderla acceder desde el controlador, en esta se carga un array con la consulta en la variable de clase "q_general".

###### Crear controller

Se usa el generador de código, para [controller](https://github.com/jsmorales/jsFrameworkV2/wiki/Generador-de-C%C3%B3digo), quedando un archivo de la siguiente forma:

> pruebaController.php

```PHP
<?php
/**/
	include_once '../DAO/pruebaDAO.php';
        
		
	class pruebaController extends pruebaDAO{
		
		public $NameCookieApp;
		public $id_modulo;
		
		
		public function __construct() {
			
			include('../conexion/datos.php');
			
			$this->id_modulo = 15; //id de la tabla modulos
			$this->NameCookieApp = $NomCookiesApp;
			
		}
		
		
		//Funciones-------------------------------------------
		//Espacio para las funciones de esta clase.
		
		//permisos---------------------------------------------------------------------
		//$arrPermisos = $this->getPermisosModulo_Tipo($this->id_modulo,$_COOKIE[$this->NameCookieApp."_IDtipo"]);
		//$edita = $arrPermisos[0]["editar"];
		//$elimina = $arrPermisos[0]["eliminar"];
		//$consulta = $arrPermisos[0]["consultar"];
		//-----------------------------------------------------------------------------
		
	}
?>
```

Un ejemplo de procesamiento de datos del DAO para mostrar en la vista sería mostrarlos en una tabla con unas opciones que nos permitan un CRUD, para esto el framework cuenta con una clase que renderiza una tabla segun los datos cargados en el array que se defina llamada [renderTable](https://github.com/jsmorales/renderTable):

```PHP
<?php
/**/
	include_once '../DAO/pruebaDAO.php';
    include_once 'helper_controller/render_table.php';

	class pruebaController extends pruebaDAO{
		
		public $NameCookieApp;
		public $id_modulo;
		
		
		public function __construct() {
			
			include('../conexion/datos.php');
			
			$this->id_modulo = 15; //id de la tabla modulos
			$this->NameCookieApp = $NomCookiesApp;
			
		}
		
		
		//Funciones-------------------------------------------
		//---------------------------------------------------------------------------------
	    public function getTablaPrueba(){    	

	    	//permisos-------------------------------------------------------------------------
			$arrPermisos = $this->getPermisosModulo_Tipo($this->id_modulo,$_COOKIE[$this->NameCookieApp."_IDtipo"]);
			$edita = $arrPermisos[0]["editar"];
			$elimina = $arrPermisos[0]["eliminar"];
			$consulta = $arrPermisos[0]["consultar"];
			//---------------------------------------------------------------------------------

			//Define las variables de la tabla a renderizar

	    		//Los campos que se van a ver
	    		$prueba_campos = [
	    			["nombre"=>"pkID"],
	    			["nombre"=>"alias"],
	    			["nombre"=>"nombre"],
	    			["nombre"=>"apellido"],
	    			["nombre"=>"nom_tipo"]
	    		];
	    		//la configuracion de los botones de opciones
	    		$prueba_btn =[

		    		 [
		    			"tipo"=>"editar",
		    			"nombre"=>"usuario",
		    			"permiso"=>$edita,
		    		 ],
		    		 [
		    			"tipo"=>"eliminar",
		    			"nombre"=>"usuario",
		    			"permiso"=>$elimina,
		    		 ]

		    	];
		    //---------------------------------------------------------------------------------
		    //carga el array desde el DAO
		    $prueba = $this->getPruebaAll();
	    	

	    	//Instancia el render
	    	$this->table_inst = new RenderTable($prueba,$prueba_campos,$prueba_btn);
			//---------------------------------------------------------------------------------     

	    	//valida si hay usuarios y permiso de consulta
	    	if( ($prueba) && ($consulta==1) ){
	    		
	    		//ejecuta el render de la tabla
	    		$this->table_inst->render();	    		

	    	}elseif(($prueba) && ($consulta==0)){

	    	 $this->table_inst->render_blank();

	         echo "<h3>En este momento no tiene permiso de consulta.</h3>";

	        }else{

	         $this->table_inst->render_blank();

	         echo "<h3>En este momento no hay registros.</h3>";
	        };
	        //---------------------------------------------------------------------------------
	    	    	
	    }
		
	}
?>

```

###### Crear module y module_cont

Se genera un [module](https://github.com/jsmorales/jsFrameworkV2/wiki/Generador-de-C%C3%B3digo#generar-module) y un [module_cont](https://github.com/jsmorales/jsFrameworkV2/wiki/Generador-de-C%C3%B3digo#generar-module_cont).

> prueba.php

```PHP
<?php
	
	/**/
	include('../controller/muestra_pagina.php');
	
	$muestra_prueba = new mostrar();
	
	//---------------------------------------------------------
	$pagina = 'cont_prueba.php';
	$scripts = array('cont_prueba.js');
	$id_modulo = 15;
	//---------------------------------------------------------
	
	$muestra_prueba->mostrar_pagina_scripts($pagina,$scripts,$id_modulo);
?>
```

A este archivo no hay que hacerle nada a menos que se quiera añadir otro JavaScript, se añade el nombre en el array **$scripts**.

> cont_prueba.php

```PHP
<?php
	
	/**/
	
	include('../controller/pruebaController.php');
	
	include('../conexion/datos.php');
	
	$pruebaInst = new pruebaController();
	
	$arrPermisos = $pruebaInst->getPermisosModulo_Tipo($id_modulo,$_COOKIE[$NomCookiesApp.'_IDtipo']);
	
	$crea = $arrPermisos[0]['crear'];
	
?>
```

Este archivo contiene todas las instancias y las inclusiones para los permisos y el controlador del mismo. Debajo de las etiquetas PHP podemos empezar a añadir el codigo HTML necesario.

Allí podemos hacer las intancias al controlador de la siguiente manera:

```HTML+PHP
          <div class="dataTable_wrapper">
              <table class="table table-striped table-bordered table-hover" id="tbl_prueba">
                  <thead>
                      <tr>
                          <th>ID usuario</th>
                          <th>Alias</th>
                          <th>Nombres</th>
                          <th>Apellidos</th>                                                            
                          <th>Tipo</th>
                          <th>Opciones</th>                                               
                      </tr>
                  </thead>

                  <tbody>
                      <?php
                          $pruebaInst->getTablaPrueba();                           
                       ?>
                  </tbody>
              </table>
          </div>
```

###### Crear cont_js
Se genera un [cont_js](https://github.com/jsmorales/jsFrameworkV2/wiki/Generador-de-C%C3%B3digo#generar-cont_js), quedando un archivo de la siguiente manera:

> cont_prueba.js

```JavaScript
$(function(){
	 
	 //https://github.com/jsmorales/jquery_controllerV2
	 
	 $("#btn_nuevo_").jquery_controllerV2({});
	 
	 $("#btn_action_").jquery_controllerV2({});
	 
	 $("[name*='edita__']").jquery_controllerV2({});
	 
	 $("[name*='elimina__']").jquery_controllerV2({});
	 
	//---------------------------------------------------------
});
```

Para el uso de [jquerycontrollerV2](https://github.com/jsmorales/jquery_controllerV2).

###### helpers JavaScript

Estos helpers son archivos que almacenan funciones para que puedan ser accedidas desde cualquier parte del modulo cont_js.
