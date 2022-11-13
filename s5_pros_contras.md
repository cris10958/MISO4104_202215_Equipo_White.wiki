# Analisis Pros y Contras de las herramientas utilizadas (Cypress y Kraken)

## Cypress:
> **PROS**
* La configuración para su ejecución inicial es sencilla por lo que no se debe invertir mucho tiempo en esta actividad.
* Generación de soportes en formato video por que permite tener todo el paso a paso de lo que sucedio en la pruebas, basarse solo en los screenshot podria implicar la perdida de una evidencia requerida sino se manejan los timers correctamente.
* Tiene un amplio abanico de opciones y metodos que podrian utilizar ante cualquier situación que se presentara en la pagina que se esta evaluando.
* La ejecución de los diferentes escenarios creados es rapida incluso permite aumentar la velocidad integrantes maquinas adicionales y se controlan desde la misma interfaz del cypres.
* Aunque las pruebas se ejecutan de manera loca, se pueden vincular las ejecuciones al dashboard de cypress para revisar de manera generarl las ejecuciones historicas de una pieza de software.


> **CONTRAS**
* Aunque la sintaxis no es compleja, requiere conocimientos de desarrollo de software, especificamente en CSS y HTML para determinar la especificidad de un elemento al momento de definir acciones a realizar.
* Las pruebas en Cypress fueron bastante minuciosas, lo que implica tiempo, se debe conocer muy bien la herramienta para poder saber coómo utilizar las diferentes funcionalidades que ofrece.


> **Conclusión Cypress**

Las pruebas por si solas no son complejas pero sí toman mucho tiempo y depende de qué tan bien esté construida la página. En esta prueba en específico de nada servia apoyarse en los id's de los elementos ya que cambiaban de forma aleatoria y existían elementos que no tenían ningún tipo de atributo, así que en este punto se hace necesario saber sobre selectores y jerarquía.

El factor predominante fue el tiempo y está directamente relacionado con tres parámetros, conocimiento sobre la herramienta, experticia del tester y calidad en el desarrollo del sitio web.

Claramente solo una persona haciendo pruebas, por lo menos con la herramienta Cypress, le va a tomar mucho tiempo, entre más testers puedan hacer pruebas más rápido se tendrán las evidencias del estado de la aplicación bajo pruebas.

Una vez creado el ejercicio de pruebas, es muy util para incorporarlo en las tareas de testing ya que prueba toda la funcionalidad indicada.

## Kraken:
> **PROS**
* La forma de expresar las pruebas en lenguaje natural permite un mejor entendimiento de lo que se debe probar, incluso para que otra persona realice el mantenimiento del script de prueba.
* El informe final que se genera despues de la ejecución es muy completa para presentar como documentación de todo el ciclo de pruebas.
* La curva de aprendizaje es relativamente corta ya que tiene una navegación intuitiva.
* Permite la reutilización de codigo de manera muy eficiente. 

> **CONTRAS**
* La configuración inicial no es sencilla, se requiren realizar varios ajustes e instalar librerias externas para que funcione.
* Para realizar el testing de un proyecto Web se requiere instalar los SDK de Android Studio que son netamente para aplicaciones moviles.
* La funcionalidad en el sistema operativo Windows no es totalmente funcional. por ejemplo, solo permite tener un archivo con extensión .feature en la carpeta del proyecto.
* Existe muy poca documentación del producto, se debe complementar con documentación de Selenium para entender mejor.
* Solo permite la validación de flujos mas no de contenido de los elementos lo que dificulta la comparación de componentes en algunas situaciones de pruebas.

> **Conclusión Kraken**

Dado que es una herramienta bastante completa y de facil aprendizaje puede ser util incorporarla en equipos de trabajo con personal reducido o que no tengan tanta experiencia en el tema de pruebas, esto dado que la herramienta es muy intuitiva y el periodo de adaptación es rapido, lo cual ayuda tambien en aquellos casos cuando el tiempo para hacer testing esta comprometido.


> **Conclusiones Finales **

Finalmente, despues de haber trabajado las 2 herramientas, se han contemplado cambios las 2 estrategias de pruebas que se han evolucionado desde el inicio del curso, estos cambios se han actualizado en cada uno de los siguientes documentos:

[Estrategia de Pruebas - Presupuesto 1](https://uniandes-my.sharepoint.com/:w:/g/personal/a_benitezm_uniandes_edu_co/Eembh--PCfJPtmTI8D_xuVcB6jQ9WI1lofenSLLTnowWQA?e=vC0bYD)

[Estrategia de Pruebas - Presupuesto 2](https://uniandes-my.sharepoint.com/:w:/g/personal/a_benitezm_uniandes_edu_co/ET6hU7LlpzxGg73Ehxys7XoBwlz3r1xw4K3Qmuc5fuFzuA?e=izhU48)


