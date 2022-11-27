# Estrategias usadas

Para el ejercicio de esta semana se plantearon 120 escenarios realizados con la herramienta de automatización Kraken con una distribución de técnicas de generación de datos, buscando utilizar las tecnicas A-priori y Online, a continuación se detalla la distribución de escenarios utilizados:

### Pool de datos a-priori
Para la generacion de datos a-priori, se utilizaron varias tecnicas, que a la final lo que buscaban era crear arreglos de datos previamente construidos para los diferentes escenerios de prueba que se iban a realizar con esta tecnica.

Tal como se menciona en los pre-requisitos de ejecución de la semana 7, se debe ejecutar el script generateScenarios-apriori.js

 ```
node generateScenarios-apriori.js
 ```
Esto basicamente lo que hara es crear dinamicamente los scripts de ejecución de los escenarios para Kraken, y en aquellas partes donde requiere una variable de datos lo reemplazara por el elemento aleatorio del arreglo de datos previamente construido.

![image](https://user-images.githubusercontent.com/111475768/204162277-37eb2a2e-2777-4e3b-a044-3f4906acfa50.png)

Esto nos permite la construccion dinamica de los scripts teniendo en cuenta que desde el script de kraken no podria llamar de forma directa al arreglo de datos.

![image](https://user-images.githubusercontent.com/111475768/204162505-65d8721a-cccd-4dec-80f9-5e97ca191213.png)

Con esta tecnica se construyeron los escenarios:


|ID|Sección|Nombre Prueba|Pasos de la Prueba|
|---|-------|-------------|------------------|
|91 | Post | Create Post with Datapool Apriori | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa.|
|92 | Post | Edit Post Tittle with Datapool Apriori | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit post -> edit Titulo |
|93 | Post | Un-publish Post published with Datapool Apriori | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> view post ->  unpublish options. |
|94 | Post | Edit Post with Tittle  greater than 255 character | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit post -> edit Titulo with more 255 character -> error |
|95 | Post | Create Post with empty fields | Crear Post -> Titulo y descrpcion vacios -> creacion fallida. -> BUG (Si lo dejo guardar) |
|96 | Post | Create Post with Datapool Pseudo | Crear Post -> Titulo y descrpcion del datapool pseudo aleatorio-> creacion exitosa. |
|103 | Page | Create Page with Datapool Apriori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa.|
|104 | Page | Edit Page Tittle with Datapool Apriori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit Page -> edit Titulo |
|105 | Page | Un-publish Page published with Datapool Apriori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> view Page ->  unpublish options. |
|106 | Page | Edit Page with Tittle  greater than 255 character with Datapool Apriori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit Page -> edit Titulo with more 255 character -> error |
|107 | Page | Create Page with empty fields | Crear Page -> Titulo y descrpcion vacios -> creacion fallida. -> BUG (Si lo dejo guardar) |
































































