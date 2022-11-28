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
|95 | Post | Create Post with empty fields | Crear Post -> Titulo y descrpcion vacios -> creacion fallida. -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/35 |
|103 | Page | Create Page with Datapool Apriori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa.|
|104 | Page | Edit Page Tittle with Datapool Apriori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit Page -> edit Titulo |
|105 | Page | Un-publish Page published with Datapool Apriori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> view Page ->  unpublish options. |
|106 | Page | Edit Page with Tittle  greater than 255 character with Datapool Apriori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit Page -> edit Titulo with more 255 character -> error |
|107 | Page | Create Page with empty fields | Crear Page -> Titulo y descrpcion vacios -> creacion fallida. -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/36 |

Adicional a ello se construyeron algunos escenarios con valores predefinidos directamente en los pasos de la prueba, estos son los listados a continuación:

|ID|Sección|Nombre Prueba|Pasos de la Prueba|
|---|-------|-------------|------------------|
|62|tag create|a-priori|campo name vacio-> clic new tag (Error de campo: You must specify a name for the tag)|
|73|tag edit|a-priori|Crear tag->Editar tag->campo name ingresando solamente un espacio " "-> clic new tag (Error de campo: You must specify a name for the tag)|

### Pool de datos (pseudo) aleatorio dinámico
Para la generacion de datos pseudo aleatorios, se utilizó principalmente la herramienta Mockaroo y su respectiva libreria para usar en node.js

Similar como la herramienta anterior y tal como se menciona en los pre-requisitos de ejecución de la semana 7, se debe ejecutar el script generateScenarios-pseudo.js

 ```
node generateScenarios-pseudo.js
 ```
Esto creara dinamicamente los scripts de ejecución de los escenarios para Kraken, y en los campos de parametros mezclara los datos obtenidos de la funcionalidad de Mockaroo.

Tener en cuenta que se hace un llamado al schema previamente creado, y luego se hacen un llamado a cada uno de los tipos de datos que se requieren en la ejecución.

![image](https://user-images.githubusercontent.com/111475768/204163144-1ece8d83-a26b-4495-9577-aee15ad785f1.png)

Esto nos permite la construccion dinamica de los scripts teniendo en cuenta que desde el script de kraken no podria llamar de forma directa a la generación de datos de Mockaroo.

![image](https://user-images.githubusercontent.com/111475768/204163277-8f57d3b7-eecd-4b0c-8804-2982f570bcae.png)

Con esta tecnica se construyeron los escenarios:

|ID|Sección|Nombre Prueba|Pasos de la Prueba|
|---|-------|-------------|------------------|
|59 | Members | Crear member exitoso with Datapool Pseudo | Login -> Opción members -> Crear member con nombre, con correo y sin notas -> Verificar member creado|
|60 | Members | Editar member exitoso with Datapool Pseudo | Login -> Opción members -> Buscar member creado -> Editar correo -> Verificar member editadov
|61 | tag create | Crear Tag exitoso  with Datapool Pseudo | Login -> Opción Tags ->New Tag -> Diligencia Campos Aleatorios -> Verificar Tag editado|
|96 | Post | Create Post with Datapool Pseudo | Crear Post -> Titulo y descrpcion del datapool pseudo aleatorio-> creacion exitosa.|
|97 | Post | Edit Post Tittle with Datapool Pseudo | Crear Post -> Titulo y descrpcion del datapool pseudo aleatorio -> creacion exitosa. -> edit post -> edit Titulo|
|98 | Post | Un-publish Post published with Datapool Pseudo | Crear Post -> Titulo y descrpcion del datapool pseudo aleatorio -> creacion exitosa. -> view post ->  unpublish options.|
|99 | Post | Edit Post with Tittle  greater than 255 character with Datapool Pseudo | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit post -> edit Titulo with more 255 character -> error|
|114 | Page | Create Page with Datapool Pseudo | Crear Page -> Titulo y descrpcion del datapool pseudo aleatorio-> creacion exitosa.|
|115 | Page | Edit Page Tittle with Datapool Pseudo | Crear Page -> Titulo y descrpcion del datapool pseudo aleatorio -> creacion exitosa. -> edit Page -> edit Titulo|
|116 | Page | Un-publish Page published with Datapool Pseudo | Crear Page -> Titulo y descrpcion del datapool pseudo aleatorio -> creacion exitosa. -> view Page ->  unpublish options.|
|117 | Page | Edit Page with Tittle  greater than 255 character with Datapool Pseudo | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit Page  -> edit Titulo with more 255 character -> error|

### Pool de datos aleatorio
Para la generacion de datos aleatorios, se utilizaron 2 tecnicas, la utilidad de kraken para estos datos faker y las provistas propiamente por faker.js

La generación de datos para las pruebas puede depender mucho del proceso y de la herramienta que se esté utilizando, algunos escenarios pueden regresar errores pero no siempre en la misma ubicación, ya sea porque se evalúe un campo en especifico o un flujo como un todo, esto hace que por lo menos en kraken realizar pruebas con escenarios outline sea un poco restrictivo, cada escenario puede necesitar datos en distinta forma, por ejemplo un string aleatorio, un string aleatorio de cierta longitud, un campo previamente creado, etc...

No fue posible integrar este tipo de datos en los Examples de las pruebas en kraken por lo que fue necesario crear por cada escenario una prueba única, caso contrario el desarrollo hubiese sido mas rápido con pruebas más extensas.

En el caso de pruebas que involucran flujos concretos se usaron datos a priori con algúnos aleatorios, los datos a priori daban inicio a un flujo (como hacer un logín con un usuario previamente registrado) y los datos aleatorios permitian realizar la prueba esperada.

Con esta tecnica se construyeron los escenarios:

|ID|Sección|Nombre Prueba|Pasos de la Prueba|
|---|-------|-------------|------------------|
| 1   | Members | Crear member exitoso  | Login -> Opción members -> Crear member sin nombre, sin notas y con correo -> Verificar member creado                            |
| 2   | Members | Crear member exitoso  | Login -> Opción members -> Crear member con nombre, con correo y sin notas -> Verificar member creado                            |
| 3   | Members | Crear member exitoso  | Login -> Opción members -> Crear member con nombre, con correo y notas de menos de 500 caracteres -> Verificar member creado     |
| 4   | Members | Crear member fallido  | Login -> Opción members -> Crear member con nombre, con correo y notas de mas de 500 caracteres -> Verificar error longitud      |
| 5   | Members | Crear member fallido  | Login -> Opción members -> Crear member con un correo invalido -> Verificar error correo                                         |
| 6   | Members | Crear member fallido  | Login -> Opción members -> Crear member con correo de un member existente -> Verificar error member existente                    |
| 7   | Members | Crear member fallido  | Login -> Opción members -> Crear member con correo y label de 10 caracteres -> Verificar member creado                           |
| 8   | Members | Crear member fallido  | Login -> Opción members -> Crear member con correo y label mayor a 1000 caracteres -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/30 |
| 9   | Members | Editar member exitoso | Login -> Opción members -> Buscar member creado -> Editar nombre -> Verificar member editado                                     |
| 10  | Members | Editar member exitoso | Login -> Opción members -> Buscar member creado -> Editar correo -> Verificar member editado                                     |
| 11  | Members | Editar member exitoso | Login -> Opción members -> Buscar member creado -> Editar nota -> Verificar member editado                                       |
| 12  | Members | Editar member fallido | Login -> Opción members -> Buscar member creado -> Editar con correo invalido -> Verificar error correo                          |
| 13  | Members | Editar member fallido | Login -> Opción members -> Buscar member creado -> Editar correo vacio -> Verificar error correo                                 |
| 14  | Members | Editar member fallido | Login -> Opción members -> Buscar member creado -> Editar con correo existente -> Verificar error correo                         |
| 15  | Members | Editar member fallido | Login -> Opción members -> Buscar member creado -> Editar con nota mayor a 500 caracteres invalido -> Verificar error correo     |
| 16  | Members | Editar member fallido | Login -> Opción members -> Buscar member creado -> Editar label mayor a 1000 caracteres -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/31 |
| 17  | Members | Buscar filtro exitoso | Login -> Opción members -> Buscar member no existente -> verificar lista en ceros                                                |
| 18  | Members | Buscar filtro exitoso | Login -> Opción members -> Buscar member existente -> verificar lista con un member                                              |
| 19  | Members | Buscar filtro fallido | Login -> Opción members -> Buscar member filtro "name is" con texto superior a 16000 caracteres -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/29 |
| 20  | Members | Buscar filtro fallido | Login -> Opción members -> Buscar member filtro "name contains" con texto superior a 16000 caracteres -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/29 |
| 21  | Members | Buscar filtro fallido | Login -> Opción members -> Buscar member filtro "does not contain" con texto superior a 16000 caracteres -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/29 |
| 22  | Members | Buscar filtro fallido | Login -> Opción members -> Buscar member filtro "starts with" con texto superior a 16000 caracteres -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/29 |
| 23  | Members | Buscar filtro fallido | Login -> Opción members -> Buscar member filtro "ends with" con texto superior a 16000 caracteres -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/29 |
| 24  | Members | Buscar filtro fallido | Login -> Opción members -> Buscar member filtro "starts with" y "ends with" con texto cada uno superior a 8000 caracteres -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/29 |
|25	|Login|	intento login fallido|dar click a botón login sin usuario y sin contraseña -> error: Please fill out the form to sign in. |
|26 |Login|	intento login fallido|		llenar campo con email no registrado y sin contraseña -> error: Please fill out the form to sign in. |
|27 |Login|	intento login fallido|		llenar campo con contraseña invalida y sin correo ->error: Please fill out the form to sign in.|
|28 |Login|	intento login fallido|		llenar campo con email registrado y sin contraseña -> error: Please fill out the form to sign in.|
|29 |Login|	intento login fallido|		llenar campo con contraseña valida y sin correo -> error: Please fill out the form to sign in.|
|30 |Login|	intento login fallido|		llenar campo con email en formato inválido y contraseña invalida -> error: Please fill out the form to sign in. |
|31 |Login|	intento login fallido|		llenar campo con email en formado inválido y contraseña valida -> error: Please fill out the form to sign in. |
|32 |Login|	intento login fallido|		llenar campo con email con longitud mayor a 255 caractéres y contraseña valida -> error: Please fill out the form to sign in. |
|33 |Login|	intento login fallido|		llenar campo con email valido y contraseña con longitud mayor a 255 caractéres -> error: Your password is incorrect.|
|34 |Login|	intento login fallido|		llenar campo con email que supere validación de email lo mas corto posible y contraseña valida -> error: There is no user with that email address. |
|35 |Login|	Login exitoso		llenar| campo con email y contraseña validos -> login exitoso|
|36	|Profile update|actualizar slug luego visitar sitio|	Login -> settings -> your profile -> slug con string de mas de 255 caracteres -> guardar cambios (no da error) -> visitar sitio web -> la página del autor carga con normalidad pero muestra un mensaje 404|
|37	|Profile update| actualizar slug luego visitar sitio|	Login -> settings -> your profile -> slug con string con caracteres especiales -> guardar cambios (no da error, los caracteres especiales son eliminados) -> visitar sitio web -> la página del autor carga con normalidad pero muestra un mensaje 404|
|38	|Profile update| actualizar slug luego visitar sitio|	Login -> settings -> your profile -> slug con solo un punto (.) -> guardar cambios (no da error) -> visitar sitio web -> la página carga pero muestra un mensjae 404 not found|
|39	|Profile update	|actualizar slug luego visitar sitio|	Login -> settings -> your profile -> slug con solo un backslash (/) -> guardar cambios (no da error el sistema elimina el caracter y coloca la palabra user) -> visitar sitio web -> la página carga con normalidad pero muestra un mensaje 404|
|40	|Profile update| actualizar slug luego visitar sitio	|Login -> settings -> your profile -> slug vacio -> guardar cambios (no da error el sistema reemplaza el slug vacio con la palabra user) -> visitar sitio web -> la página carga con normalidad pero muestra un mensaje 404|
|41|Profile update|	actualizar nombre	|	Login -> settings -> your profile -> nombre vacio -> save -> error: Please enter a name.|
|42	|Profile update|	actualizar nombre	|	Login -> settings -> your profile -> nombre aleatorio con longitud mayor a 192 caracteres -> bug: el texto desplaza al botón guardar y no es posible hacer el update.|
|43 |	Profile update |	actualizar nombre |		Login -> settings -> your profile -> nombre aleatorio con longitud menor a 191 caracteres  -> save -> guardado exitoso|
|44 |	Profile update |	actualizar email |		Login -> settings -> your profile -> email vacio -> save -> error: Please supply a valid email address|
|45 |	Profile update |	actualizar email |		Login -> settings -> your profile -> email que pase validacion pero muy corto (6 caracteres ) -> save -> guardado exitoso|
|46 |	Profile update |	actualizar email |		Login -> settings -> your profile -> email con caracteres especiales en el dominio -> save -> error: Please supply a valid email address|
|47 |	Profile update |	actualizar email |		Login -> settings -> your profile -> email con caracteres especiales en el nombre -> save -> error: Please supply a valid email address|
|48 |	Profile update |	actualizar contrasena |	sin datos	no llenar campos y dar click al boton change password -> error:  en campo old password  Your current password is required to set a new one |
|49 |	Profile update |	actualizar contrasena |		llenar solo campo new password -> click al boton change password -> error: Your current password is required to set a new one |
|50 |	Profile update |	actualizar contrasena |		llenar solo el campo new password pero con números repetidos de longitud 11 -> click al boton change password -> error:  Sorry, you cannot use an insecure password. |
|51 |	Profile update |	actualizar contrasena |		llenar ambos campos pero con contrasenas diferentes -> click al botón change password -> error:  Your new passwords do not match |
|52 |	Profile update |	actualizar contrasena |		llenar solo el campo verify password -> click al boton change password -> error:  Your new passwords do not match |
|53 |	Profile update |	actualizar contrasena |		llenar ambos campos con contraseñas iguales pero de longitud menor a 10 -> click al boton change password -> error:  Password must be at least 10 characters long. |
|54 |	Profile update |	actualizar contrasena |		llenar ambos campos con contraseñas iguales pero de longitud igual a 10 -> click al boton change password -> error:  Your current password is required to set a new one |
|55 |	Profile update |	actualizar contrasena |		llenar solo el campo Old password con contrasena falsa -> click al boton change password -> error:  Sorry, passwords can't be blank |
|56 |	Profile update |	actualizar contrasena |		llenar campo Old password con la contraseña real y los demas campos vacios -> click al boton change password -> error: Sorry, passwords can't be blank|
|57 |	Profile update |	actualizar contrasena |		llenar campo Old password con la contraseña real y los demas campos con numeros repetidos -> click al boton change password -> error:  Sorry, you cannot use an insecure password. |
|58 |	Profile update |	actualizar contrasena |		llenar campo Old password con la contraseña real y los demas campos con contrasena alfanumerica -> click al boton change password -> success:   Password updated  |
|63|tag create|a-priori + aleatorio online|campo name con más de 191 carateres-> clic new tag (Error de campo: Tag names cannot be longer than 191 characters.)|
|64|tag create|a-priori + aleatorio online|campo sin formato de color -> clic new tag (Error de campo: The colour should be in valid hex format)|
|65|tag create|a-priori + aleatorio online|campo slug con más de 191 carateres-> clic new tag (Error de campo: URL cannot be longer than 191 characters..)|
|66|tag create|a-priori + aleatorio online|campo description con más de 500 caracteres -> clic new tag (Error de campo: Description cannot be longer than 500 characters.)|
|67|tag create|a-priori + aleatorio online|campo Meta description con más de 500 caracteres -> clic new tag (Error de campo: Meta Description cannot be longer than 500 characters.)|
|68|tag create|a-priori + aleatorio online|campo Meta title con más de 300 caracteres -> clic new tag (Error de campo: Meta Title cannot be longer than 300 characters..)|
|69|tag create|a-priori + aleatorio online|campo Twitter title con más de 300 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for twitter_title.)|
|70|tag create|a-priori + aleatorio online|campo Twitter description con más de 500 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for twitter_description..)|
|71|tag create|a-priori + aleatorio online|campo Facebook title con más de 300 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for og_title.)|
|72|tag create|a-priori + aleatorio online|campo Facebook description con más de 500 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for og_description.)|
|74|tag edit|a-priori + aleatorio online|Crear tag->Editar tag->campo name con más de 191 carateres-> clic new tag (Error de campo: Tag names cannot be longer than 191 characters.)|
|75|tag edit|a-priori + aleatorio online|Crear tag->Editar tag->campo sin formato de color -> clic new tag (Error de campo: The colour should be in valid hex format)|
|76|tag edit|a-priori + aleatorio online|Crear tag->Editar tag->campo slug con más de 191 carateres-> clic new tag (Error de campo: URL cannot be longer than 191 characters..)|
|77|tag edit|a-priori + aleatorio online|Crear tag->Editar tag->campo Meta description con más de 500 caracteres -> clic new tag (Error de campo: Meta Description cannot be longer than 500 characters.)|
|78|tag edit|a-priori + aleatorio online|Crear tag->Editar tag->campo Meta title con más de 300 caracteres -> clic new tag (Error de campo: Meta Title cannot be longer than 300 characters..)|
|79|tag edit|a-priori + aleatorio online|Crear tag->Editar tag->campo Twitter title con más de 300 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for twitter_title.)|
|80|tag edit|a-priori + aleatorio online|Crear tag->Editar tag->campo Twitter description con más de 500 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for twitter_description..)|
|81|tag edit|a-priori + aleatorio online|Crear tag->Editar tag->campo Facebook title con más de 300 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for og_title.)|
|82|tag edit|a-priori + aleatorio online|Crear tag->Editar tag->campo Facebook description con más de 500 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for og_description.)|
|83|settings General|a-priori + aleatorio online|Editar Title con más de 150 caracteres -> clic save (Error de campo: Title is too long)|
|84|settings General|a-priori + aleatorio online|Editar description con más de 200 caracteres -> clic save (Error de campo: Description is too long)|
|85|settings General|a-priori + aleatorio online|Settings->General->campo Meta title con más de 300 caracteres -> clic save (Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.meta_title] exceeds maximum length of 300 characters..)|
|86|settings General|a-priori + aleatorio online|Settings->General->campo Meta description con más de 500 caracteres -> clic save (Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.meta_description] exceeds maximum length of 500 characters.)|
|87|settings General|a-priori + aleatorio online|Settings->General->campo Twitter title con más de 300 caracteres -> clic save (Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.twitter_title] exceeds maximum length of 300 characters.)|
|88|settings General|a-priori + aleatorio online|Settings->General->campo Facebook title con más de 300 caracteres -> clic save (Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.twitter_description] exceeds maximum length of 300 characters.)|
|89|settings General|a-priori + aleatorio online|Settings->General->campo Twitter description con más de 300 caracteres -> clic save (Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.twitter_description] exceeds maximum length of 300 characters.)|
|90|settings General|a-priori + aleatorio online|Settings->General->campo Facebook descriptioncon más de 300 caracteres -> clic save (Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.twitter_description] exceeds maximum length of 300 characters.)|
| 108 | Settings newsletters | Agregar newsletter fallido | Login -> Settings -> Email newsletter -> agregar newsletter sin nombre ni descripción -> verificar error            |
| 109 | Settings newsletters | Agregar newsletter fallido | Login -> Settings -> Email newsletter -> agregar newsletter de 192 caracteres -> verificar error                    |
| 110 | Settings newsletters | Agregar newsletter fallido | Login -> Settings -> Email newsletter -> agregar newsletter 4000 caracteres descripción -> verificar error -> BUG https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/32 |
| 111 | Settings newsletters | Agregar newsletter fallido | Login -> Settings -> Email newsletter -> agregar newsletter con nombre y descripción -> verificar newsletter creado |
| 112 | Settings newsletters | Agregar newsletter fallido | Login -> Settings -> Email newsletter -> agregar newsletter con nombre repetido -> verificar error                  |
| 113 | Settings newsletters | Editar newsletter fallido  | Login -> Settings -> Email newsletter -> editar newsletter de 192 caracteres -> verificar error                     |



### Para el ver el detalle de los 120 escenarios ejecutados de manera consolidada, puede hacerlo [Aca](Listado-120-escenarios-de-prueba)
















































