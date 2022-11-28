A continuación se presenta un listado de los 120 escenarios de pruebas que se realizaron Kraken con las 3 tecnicas de generación de datos:

|ID |Sección|Nombre Prueba| Tecnica | Pasos de la Prueba|
|---|-------|-------------|---------| ------------------|
1 | Members | Crear member exitoso | Aleatorio Online | Login -> Opción members -> Crear member sin nombre, sin notas y con correo -> Verificar member creado
2 | Members | Crear member exitoso | Aleatorio Online | Login -> Opción members -> Crear member con nombre, con correo y sin notas -> Verificar member creado
3 | Members | Crear member exitoso | Aleatorio Online | Login -> Opción members -> Crear member con nombre, con correo y notas de menos de 500 caracteres -> Verificar member creado
4 | Members | Crear member fallido | Aleatorio Online | Login -> Opción members -> Crear member con nombre, con correo y notas de mas de 500 caracteres -> Verificar error longitud
5 | Members | Crear member fallido | Aleatorio Online | Login -> Opción members -> Crear member con un correo invalido -> Verificar error correo
6 | Members | Crear member fallido | Aleatorio Online | Login -> Opción members -> Crear member con correo de un member existente -> Verificar error member existente
7 | Members | Crear member fallido | Aleatorio Online | Login -> Opción members -> Crear member con correo y label de 10 caracteres -> Verificar member creado
8 | Members | Crear member fallido | Aleatorio Online | Login -> Opción members -> Crear member con correo y label mayor a 1000 caracteres -> BUG
9 | Members | Editar member exitoso | Aleatorio Online | Login -> Opción members -> Buscar member creado -> Editar nombre -> Verificar member editado
10 | Members | Editar member exitoso | Aleatorio Online | Login -> Opción members -> Buscar member creado -> Editar correo -> Verificar member editado
11 | Members | Editar member exitoso | Aleatorio Online | Login -> Opción members -> Buscar member creado -> Editar nota -> Verificar member editado
12 | Members | Editar member fallido | Aleatorio Online | Login -> Opción members -> Buscar member creado -> Editar con correo invalido -> Verificar error correo
13 | Members | Editar member fallido | Aleatorio Online | Login -> Opción members -> Buscar member creado -> Editar correo vacio -> Verificar error correo
14 | Members | Editar member fallido | Aleatorio Online | Login -> Opción members -> Buscar member creado -> Editar con correo existente -> Verificar error correo
15 | Members | Editar member fallido | Aleatorio Online | Login -> Opción members -> Buscar member creado -> Editar con nota mayor a 500 caracteres invalido -> Verificar error correo
16 | Members | Editar member fallido | Aleatorio Online | Login -> Opción members -> Buscar member creado -> Editar label mayor a 1000 caracteres -> BUG
17 | Members | Buscar filtro exitoso | Aleatorio Online | Login -> Opción members -> Buscar member no existente -> verificar lista en ceros
18 | Members | Buscar filtro exitoso | Aleatorio Online | Login -> Opción members -> Buscar member existente -> verificar lista con un member
19 | Members | Buscar filtro fallido | Aleatorio Online | Login -> Opción members -> Buscar member filtro "name is" con texto superior a 16000 caracteres -> BUG
20 | Members | Buscar filtro fallido | Aleatorio Online | Login -> Opción members -> Buscar member filtro "name contains" con texto superior a 16000 caracteres -> BUG
21 | Members | Buscar filtro fallido | Aleatorio Online | Login -> Opción members -> Buscar member filtro "does not contain" con texto superior a 16000 caracteres -> BUG
22 | Members | Buscar filtro fallido | Aleatorio Online | Login -> Opción members -> Buscar member filtro "starts with" con texto superior a 16000 caracteres -> BUG
23 | Members | Buscar filtro fallido | Aleatorio Online | Login -> Opción members -> Buscar member filtro "ends with" con texto superior a 16000 caracteres -> BUG
24 | Members | Buscar filtro fallido | Aleatorio Online | Login -> Opción members -> Buscar member filtro "starts with" y "ends with" con texto cada uno superior a 8000 caracteres -> BUG
25 | Login | intento login fallido | Sin Datos | dar click a botón login sin usuario y sin contraseña -> error: Please fill out the form to sign in.
26 | Login | intento login fallido | Aleatorio Online | llenar campo con email no registrado y sin contraseña -> error: Please fill out the form to sign in.
27 | Login | intento login fallido | Aleatorio Online | llenar campo con contraseña invalida y sin correo ->error: Please fill out the form to sign in.
28 | Login | intento login fallido | A-priori | llenar campo con email registrado y sin contraseña -> error: Please fill out the form to sign in.
29 | Login | intento login fallido | A-priori | llenar campo con contraseña valida y sin correo -> error: Please fill out the form to sign in.
30 | Login | intento login fallido | Aleatorio Online | llenar campo con email en formato inválido y contraseña invalida -> error: Please fill out the form to sign in.
31 | Login | intento login fallido | A-priori + Aleatorio Online | llenar campo con email en formado inválido y contraseña valida -> error: Please fill out the form to sign in.
32 | Login | intento login fallido | A-priori + Aleatorio Online | llenar campo con email con longitud mayor a 255 caractéres y contraseña valida -> error: Please fill out the form to sign in.
33 | Login | intento login fallido | A-priori + Aleatorio Online | llenar campo con email valido y contraseña con longitud mayor a 255 caractéres -> error: Your password is incorrect.
34 | Login | intento login fallido | A-priori | llenar campo con email que supere validación de email lo mas corto posible y contraseña valida -> error: There is no user with that email address.
35 | Login | Login exitoso | A-priori | llenar campo con email y contraseña validos -> login exitoso
36 | Profile update | actualizar slug luego  visitar sitio | A-priori + Aleatorio Online | Login -> settings -> your profile -> slug con string de mas de 255 caracteres -> guardar cambios (no da error) -> visitar sitio web -> la página del autor carga con normalidad pero muestra un mensaje 404
37 | Profile update | actualizar slug luego  visitar sitio | A-priori | Login -> settings -> your profile -> slug con string con caracteres especiales -> guardar cambios (no da error, los caracteres especiales son eliminados)  -> visitar sitio web -> la página del autor carga con normalidad pero muestra un mensaje 404
38 | Profile update | actualizar slug luego  visitar sitio | A-priori | Login -> settings -> your profile -> slug con solo un punto (.) -> guardar cambios (no da error) -> visitar sitio web -> la página carga pero muestra un mensjae 404 not found
39 | Profile update | actualizar slug luego  visitar sitio | A-priori | Login -> settings -> your profile -> slug con solo un backslash (/) -> guardar cambios (no da error el sistema elimina el caracter y coloca la palabra user) -> visitar sitio web -> la página carga con normalidad pero muestra un mensaje 404
40 | Profile update | actualizar slug luego  visitar sitio | A-priori | Login -> settings -> your profile -> slug vacio -> guardar cambios (no da error el sistema reemplaza el slug vacio con la palabra user) -> visitar sitio web -> la página carga con normalidad pero muestra un mensaje 404
41 | Profile update | actualizar nombre | A-priori | Login -> settings -> your profile -> nombre vacio -> save -> error: Please enter a name.
42 | Profile update | actualizar nombre | A-priori + Aleatorio Online | Login -> settings -> your profile -> nombre aleatorio con longitud mayor a 192 caracteres -> bug: el texto desplaza al botón guardar y no es posible hacer el update.
43 | Profile update | actualizar nombre | A-priori + Aleatorio Online | Login -> settings -> your profile -> nombre aleatorio con longitud menor a 191 caracteres  -> save -> guardado exitoso
44 | Profile update | actualizar email | A-priori | Login -> settings -> your profile -> email vacio -> save -> error: Please supply a valid email address
45 | Profile update | actualizar email | A-priori | Login -> settings -> your profile -> email que pase validacion pero muy corto (6 caracteres ) -> save -> guardado exitoso
46 | Profile update | actualizar email | A-priori | Login -> settings -> your profile -> email con caracteres especiales en el dominio -> save -> error: Please supply a valid email address
47 | Profile update | actualizar email | A-priori | Login -> settings -> your profile -> email con caracteres especiales en el nombre -> save -> error: Please supply a valid email address
48 | Profile update | actualizar contrasena | Sin Datos | no llenar campos y dar click al boton change password -> error:  en campo old password  Your current password is required to set a new one
49 | Profile update | actualizar contrasena | A-priori + Aleatorio Online | llenar solo campo new password -> click al boton change password -> error: Your current password is required to set a new one
50 | Profile update | actualizar contrasena | A-priori | llenar solo el campo new password pero con números repetidos de longitud 11 -> click al boton change password -> error:  Sorry, you cannot use an insecure password.
51 | Profile update | actualizar contrasena | A-priori + Aleatorio Online | llenar ambos campos pero con contrasenas diferentes -> click al botón change password -> error:  Your new passwords do not match
52 | Profile update | actualizar contrasena | A-priori + Aleatorio Online | llenar solo el campo verify password -> click al boton change password -> error:  Your new passwords do not match
53 | Profile update | actualizar contrasena | A-priori | llenar ambos campos con contraseñas iguales pero de longitud menor a 10 -> click al boton change password -> error:  Password must be at least 10 characters long.
54 | Profile update | actualizar contrasena | A-priori | llenar ambos campos con contraseñas iguales pero de longitud igual a 10 -> click al boton change password -> error:  Your current password is required to set a new one
55 | Profile update | actualizar contrasena | A-priori + Aleatorio Online | llenar solo el campo Old password con contrasena falsa -> click al boton change password -> error:  Sorry, passwords can't be blank
56 | Profile update | actualizar contrasena | A-priori | llenar campo Old password con la contraseña real y los demas campos vacios -> click al boton change password -> error: Sorry, passwords can't be blank
57 | Profile update | actualizar contrasena | A-priori | llenar campo Old password con la contraseña real y los demas campos con numeros repetidos -> click al boton change password -> error:  Sorry, you cannot use an insecure password.
58 | Profile update | actualizar contrasena | A-priori | llenar campo Old password con la contraseña real y los demas campos con contrasena alfanumerica -> click al boton change password -> success:   Password updated
59 | Members | Crear member exitoso with Datapool Pseudo | Pseudo-Aleatorio | Login -> Opción members -> Crear member con nombre, con correo y sin notas -> Verificar member creado
60 | Members | Editar member exitoso with Datapool Pseudo | Pseudo-Aleatorio | Login -> Opción members -> Buscar member creado -> Editar correo -> Verificar member editado
61 | tag create | Crear Tag exitoso  with Datapool Pseudo | Pseudo-Aleatorio | Login -> Opción Tags ->New Tag -> Diligencia Campos Aleatorios -> Verificar Tag editado
62 | tag create | Campo name solamente | A-priori | campo name vacio-> clic new tag (Error de campo: You must specify a name for the tag)
63 | tag create | Campo name solamente | A-priori + Aleatorio Online | campo name con más de 191 carateres-> clic new tag (Error de campo: Tag names cannot be longer than 191 characters.)
64 | tag create | Campo color | A-priori + Aleatorio Online | campo sin formato de color -> clic new tag (Error de campo: The colour should be in valid hex format)
65 | tag create | Campo Slug | A-priori + Aleatorio Online | campo slug con más de 191 carateres-> clic new tag (Error de campo: URL cannot be longer than 191 characters..)
66 | tag create | Campo Meta description | A-priori + Aleatorio Online | campo Meta description con más de 500 caracteres -> clic new tag (Error de campo: Meta Description cannot be longer than 500 characters.)
67 | tag create | Campo Meta title | A-priori + Aleatorio Online | campo Meta title con más de 300 caracteres -> clic new tag (Error de campo: Meta Title cannot be longer than 300 characters..)
68 | tag create | Campo Twitter title | A-priori + Aleatorio Online | campo Twitter title con más de 300 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for twitter_title.)
69 | tag create | Campo Twitter description | A-priori + Aleatorio Online | campo Twitter description con más de 500 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for twitter_description..)
70 | tag create | Campo Facebook title | A-priori + Aleatorio Online | campo Facebook title con más de 300 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for og_title.)
71 | tag create | Campo Facebook description | A-priori + Aleatorio Online | campo Facebook description con más de 500 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for og_description.)
72 | tag edit | Campo name solamente | A-priori | Crear tag->Editar tag->campo name vacio-> clic new tag (Error de campo: You must specify a name for the tag)
73 | tag edit | Campo name solamente | A-priori + Aleatorio Online | Crear tag->Editar tag->campo name con más de 191 carateres-> clic new tag (Error de campo: Tag names cannot be longer than 191 characters.)
74 | tag edit | Campo color | A-priori + Aleatorio Online | Crear tag->Editar tag->campo sin formato de color -> clic new tag (Error de campo: The colour should be in valid hex format)
75 | tag edit | Campo Slug | A-priori + Aleatorio Online | Crear tag->Editar tag->campo slug con más de 191 carateres-> clic new tag (Error de campo: URL cannot be longer than 191 characters..)
76 | tag edit | Campo Meta description | A-priori + Aleatorio Online | Crear tag->Editar tag->campo Meta description con más de 500 caracteres -> clic new tag (Error de campo: Meta Description cannot be longer than 500 characters.)
77 | tag edit | Campo Meta title | A-priori + Aleatorio Online | Crear tag->Editar tag->campo Meta title con más de 300 caracteres -> clic new tag (Error de campo: Meta Title cannot be longer than 300 characters..)
78 | tag edit | Campo Twitter title | A-priori + Aleatorio Online | Crear tag->Editar tag->campo Twitter title con más de 300 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for twitter_title.)
79 | tag edit | Campo Twitter description | A-priori + Aleatorio Online | Crear tag->Editar tag->campo Twitter description con más de 500 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for twitter_description..)
80 | tag edit | Campo Facebook title | A-priori + Aleatorio Online | Crear tag->Editar tag->campo Facebook title con más de 300 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for og_title.)
81 | tag edit | Campo Facebook description | A-priori + Aleatorio Online | Crear tag->Editar tag->campo Facebook description con más de 500 caracteres -> clic new tag (Error de formulario: Validation error, cannot edit tag. Validation failed for og_description.)
82 | settings General | Campo Title | A-priori + Aleatorio Online | Editar Title con más de 150 caracteres -> clic save(Error de campo: Title is too long)
83 | settings General | Campo descriptio | A-priori + Aleatorio Online | Editar description con más de 200 caracteres -> clic save(Error de campo: Description is too long)
84 | settings General | Campo Meta title | A-priori + Aleatorio Online | Settings->General->campo Meta title con más de 300 caracteres -> clic save(Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.meta_title] exceeds maximum length of 300 characters..)
85 | settings General | Campo Meta description | A-priori + Aleatorio Online | Settings->General->campo Meta description con más de 500 caracteres -> clic save(Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.meta_description] exceeds maximum length of 500 characters.)
86 | settings General | Campo Twitter title | A-priori + Aleatorio Online | Settings->General->campo Twitter title con más de 300 caracteres -> clic save(Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.twitter_title] exceeds maximum length of 300 characters.)
87 | settings General | Campo Twitter description | A-priori + Aleatorio Online | Settings->General->campo Facebook title con más de 300 caracteres -> clic save(Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.twitter_description] exceeds maximum length of 300 characters.)
88 | settings General | Campo Facebook title | A-priori + Aleatorio Online | Settings->General->campo Twitter description con más de 300 caracteres -> clic save(Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.twitter_description] exceeds maximum length of 300 characters.)
89 | settings General | Campo Facebook description | A-priori + Aleatorio Online | Settings->General->campo Facebook descriptioncon más de 300 caracteres -> clic save(Error de fromulario: Validation error, cannot edit setting. ValidationError: Value in [settings.twitter_description] exceeds maximum length of 300 characters.)
90 | settings General | Campo Publication Language | A-priori + Aleatorio Online | Settings->General->campo Publication Language con más de 32626 caracteres -> clic save(Error de fromulario: Internal server error, cannot edit setting. ENAMETOOLONG: name too long, open)
91 | Post | Create Post with Datapool Apriori | A-priori | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa.
92 | Post | Edit Post Tittle with Datapool Apriori | A-priori | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit post -> edit Titulo
93 | Post | Un-publish Post published with Datapool Apriori | A-priori | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> view post ->  unpublish options.
94 | Post | Edit Post with Tittle  greater than 255 character | A-priori | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit post -> edit Titulo with more 255 character -> error
95 | Post | Create Post with empty fields | A-priori | Crear Post -> Titulo y descrpcion vacios -> creacion fallida. -> BUG (Si lo dejo guardar)
96 | Post | Create Post with Datapool Pseudo | Pseudo-Aleatorio | Crear Post -> Titulo y descrpcion del datapool pseudo aleatorio-> creacion exitosa.
97 | Post | Edit Post Tittle with Datapool Pseudo | Pseudo-Aleatorio | Crear Post -> Titulo y descrpcion del datapool pseudo aleatorio -> creacion exitosa. -> edit post -> edit Titulo
98 | Post | Un-publish Post published with Datapool Pseudo | Pseudo-Aleatorio | Crear Post -> Titulo y descrpcion del datapool pseudo aleatorio -> creacion exitosa. -> view post ->  unpublish options.
99 | Post | Edit Post with Tittle  greater than 255 character with Datapool Pseudo | Pseudo-Aleatorio | Crear Post -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit post -> edit Titulo with more 255 character -> error
100 | Post | Create Post with Datapool Aletorio faker | Aleatorio Online | Crear Post -> Titulo y descrpcion del datapool aleatorio-> creacion exitosa.
101 | Post | Edit Post Tittle with Datapool Aletorio | Aleatorio Online | Crear Post -> Titulo y descrpcion del datapool aleatorio -> creacion exitosa. -> edit post -> edit Titulo
102 | Post | Un-publish Post published with Datapool Aletorio | Aleatorio Online | Crear Post -> Titulo y descrpcion del datapool aleatorio -> creacion exitosa. -> view post ->  unpublish options.
103 | Page | Create Page with Datapool Apriori | A-priori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa.
104 | Page | Edit Page Tittle with Datapool Apriori | A-priori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit Page -> edit Titulo
105 | Page | Un-publish Page published with Datapool Apriori | A-priori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> view Page ->  unpublish options.
106 | Page | Edit Page with Tittle  greater than 255 character with Datapool Apriori | A-priori | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit Page -> edit Titulo with more 255 character -> error
107 | Page | Create Page with empty fields | A-priori | Crear Page -> Titulo y descrpcion vacios -> creacion fallida. -> BUG (Si lo dejo guardar)
108 | Settings newsletters | Agregar newsletter fallido | Aleatorio Online | Login -> Settings -> Email newsletter -> agregar newsletter sin nombre ni descripción -> verificar error
109 | Settings newsletters | Agregar newsletter fallido | Aleatorio Online | Login -> Settings -> Email newsletter -> agregar newsletter de 192 caracteres -> verificar error
110 | Settings newsletters | Agregar newsletter fallido | Aleatorio Online | Login -> Settings -> Email newsletter -> agregar newsletter 4000 caracteres descripción -> verificar error -> BUG
111 | Settings newsletters | Agregar newsletter exitoso | Aleatorio Online | Login -> Settings -> Email newsletter -> agregar newsletter con nombre y descripción -> verificar newsletter creado
112 | Settings newsletters | Agregar newsletter fallido | Aleatorio Online | Login -> Settings -> Email newsletter -> agregar newsletter con nombre repetido -> verificar error
113 | Settings newsletters | Editar newsletter fallido | Aleatorio Online | Login -> Settings -> Email newsletter -> editar newsletter de 192 caracteres -> verificar error
114 | Page | Create Page with Datapool Pseudo | Pseudo-Aleatorio | Crear Page -> Titulo y descrpcion del datapool pseudo aleatorio-> creacion exitosa.
115 | Page | Edit Page Tittle with Datapool Pseudo | Pseudo-Aleatorio | Crear Page -> Titulo y descrpcion del datapool pseudo aleatorio -> creacion exitosa. -> edit Page -> edit Titulo
116 | Page | Un-publish Page published with Datapool Pseudo | Pseudo-Aleatorio | Crear Page -> Titulo y descrpcion del datapool pseudo aleatorio -> creacion exitosa. -> view Page ->  unpublish options.
117 | Page | Edit Page with Tittle  greater than 255 character with Datapool Pseudo | Pseudo-Aleatorio | Crear Page -> Titulo y descrpcion del datapool inicial -> creacion exitosa. -> edit Page  -> edit Titulo with more 255 character -> error
118 | Page | Create Page with Datapool Aletorio faker | Aleatorio Online | Crear Page -> Titulo y descrpcion del datapool aleatorio-> creacion exitosa.
119 | Page | Edit Page Tittle with Datapool Aletorio | Aleatorio Online | Crear Page -> Titulo y descrpcion del datapool aleatorio -> creacion exitosa. -> edit Page -> edit Titulo
120 | Page | Un-publish Page published with Datapool Aletorio | Aleatorio Online | Crear Page -> Titulo y descrpcion del datapool aleatorio -> creacion exitosa. -> view Page  ->  unpublish options.