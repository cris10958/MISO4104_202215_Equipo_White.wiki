# Pros y Contras Herramientas de Regresión Visual

Se realizo la evaluación de las 2 herramientas de regresión visual, aunque ambos son muy buenas, se encuentran algunos aspectos a considerar para cada caso:

## ResembleJS:
### Ventajas:
* La herramienta cuenta con un diversa documentacion.
* Facil de instalar y configurar
* El reporte final se puede personalizar para conservar alguna identidad corporativo o mostrar de una mejor manera los datos.
* La ejecucion realmente es  rapida, solo se debe garantizar que los archivos a comparar esten ubicados correctamente.
* Se puede embeber en muchos proyectos porque su entrada de lectura de imagenes aplica para muchos escenarios.
### Desventajas:
* La comparación le falta algo de inteligencia, ya que si un componente lo desplace mas a arriba o abajo lo reporta como una diferencia.
* A la final lo que hace es superponer ambas imagenes y lo que no coincida lo marca como diferencia, lo cual para cambios menores como reubicar algun elemento en pantalla no es tan practico.
* Podria ser mas util, si compara cambios en colores, botones, menues, no tanto la superposicion de una imagen.

## BackStopJS:
### Ventajas:
* Facil de instalar y configurar
* El reporte final es muy intuitivo para marcar los diferentes cambios.
* Curva de aprendizaje es corta.
* Los parametros de configuración son muy intuitivos.
### Desventajas:
* Nos da la impresión que es una herramienta bastante inestable, ya que el analisis vario de una ejecucion a otro sin haber modificado las imagenes.
* Toda la configuración principal se realiza en el archivo .json lo que lo vuelve estatico, construimos un build.js que nos ayudo a regenerar el archivo cada vez que teniamos nuevos imagenes.
* La lectura de imagenes la realiza de una URL. Cuando estoy evaluando el sitio directo super bueno, pero si trato de hacer regresión visual de imagenes previamente capturadas en el ciclo de pruebas, debemos subir esas evidencias a un repositorio y actualizar las URL.


Para más claridad del tema, hicimos el siguiente video explicando lo realizado esta semana y el uso de estas herramientas de regresion visual
[Video semana 6](https://uniandes-my.sharepoint.com/:v:/g/personal/a_benitezm_uniandes_edu_co/EZDTeVNnSd1Ki8oH2k3OCyoBX2P-8U_Da74FIsALz9S3jw?e=d4fSlW)