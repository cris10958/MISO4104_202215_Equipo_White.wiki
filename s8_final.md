# Estrategia de pruebas Semana 8

A continuación, enunciaremos las actividades comprendidas para la ultima estrategia de pruebas contemplada para este proyecto

###  ![image](https://user-images.githubusercontent.com/111475768/205499466-35e25f54-784f-4af9-8cde-84ad05828022.png) Video Explicativo
[Video Final](https://uniandes-my.sharepoint.com/:v:/g/personal/a_benitezm_uniandes_edu_co/EVzGju-lWc9EnbuidGWTW5MBNDjPE-MVlIrnvhZjX0zrzg?e=R8M2Rd)


###  ![image](https://user-images.githubusercontent.com/111475768/205499640-3957b02e-b9d7-4c8a-9fd6-e4ee5bf24bd8.png) Documento de la estrategia Final
[Documento Final](https://uniandes-my.sharepoint.com/:b:/r/personal/a_benitezm_uniandes_edu_co/Documents/PruebasAutomatizadas/Semana8/estrategia-pruebas.pdf?csf=1&web=1&e=w8gacb)

###  ![image](https://user-images.githubusercontent.com/111475768/205499576-524f997e-26c8-425e-9c53-fa344001e695.png) Pruebas Exploratorias
[Listado de Pruebas Manuales Exploratorias](https://uniandes-my.sharepoint.com/:x:/r/personal/a_benitezm_uniandes_edu_co/Documents/PruebasAutomatizadas/Semana8/inventario-pruebas-exploratorias.xlsx?d=w14a2bc972e6f41e1a5fc0e2705ad6bec&csf=1&web=1&e=FU1n4o)

### ![image](https://user-images.githubusercontent.com/111475768/205505019-c3679c35-7c90-4330-8113-690dc00ea366.png) Pros y Contras Pruebas Manuales Exploratorias
|Pros | Contras|
|-----|--------|
|Permiten realizar un análisis y sugerencias en base a la experiencia de la persona que realiza la prueba. | Se debe invertir un tiempo alto  |
|Habilita una realización de pruebas a elementos que no permiten automatización. | El humano por naturaleza tiene un patrón sesgado a la hora de interactuar con el sistema. |
|Ayuda en la creación de documentación inicial y conocimiento de la aplicación. | No es sencillo replicar escenarios con diferentes tipos de datos.  |
|Los escenarios de prueba se crean bajo el criterio del tester por lo que puede tener mucha mas profundidad para realizar la prueba | Se genera un cuello de botella a la hora de recopilar los datos encontrados. El humano le toma mucho tiempo almacenar la información. |


### ![image](https://user-images.githubusercontent.com/111475768/205505019-c3679c35-7c90-4330-8113-690dc00ea366.png) Pros y Contras Pruebas de Reconocimiento
|Pros | Contras|
|-----|--------|
|Permite validar una cantidad de eventos y entradas con múltiple propósito dentro de la aplicación. | Requieren de mucho tiempo.|
|Permite una cobertura mayor de codigo ya que hace un escaneo de los elementos DCOM | Por el mismo escaneo realizado, para sitios muy grandes implicaria un nivel de profundidad mayor y el consumo de recursos seria altisimo. |
|Si estamos ante una aplicación nueva, permite conocer los detalles de la aplicación y complementar la documentación entregada. |  |

### ![image](https://user-images.githubusercontent.com/111475768/205505019-c3679c35-7c90-4330-8113-690dc00ea366.png) Pros y Contras Pruebas de Extremo a Extremo
|Pros | Contras|
|-----|--------|
|Las pruebas E2E logran verificar el escenario como un todo, y esto agiliza el tiempo de construccion de las pruebas.|El tiempo de ejecución de las pruebas puede ser alto, dependiendo de las pruebas de unidad que estemos vinculando en el proceso. |
|La correcta utilización de patrones como PageObject facilita la sostenibilidad de las pruebas en el tiempo y su correcta reutilización.| Al ser un reflejo del proceso de navegacion de un cliente en el sitio, se debe ser muy cuidadoso en que el diseño de los pasos cumpla con esos pasos para evitar inconsistencias en la prueba.|
|Dependiendo de la herramienta utilizada, permite recopilar las imagenes o videos que respaldan la ejecución de la prueba.| Para la construcción de las pruebas se debe conocer a nivel basico de HTML, CSS, JS y de lenguajes de programación.|
|Es muy util para validar impactos en los cambios de versiones ya que se puede reutilizar muy facil el script generado.| Dependiendo de la forma en que se construyeron las pruebasm pueden ser frágiles porque dependen de componentes visuales de la interfaz.|
|Despues de la curva de aprendizaje se puede incorporar a los usuarios finales para que apoyen la ejecución de las pruebas y verifiquen la funcionalidad desde la necesidad de usuario.| |

### ![image](https://user-images.githubusercontent.com/111475768/205505019-c3679c35-7c90-4330-8113-690dc00ea366.png) Pros y Contras Pruebas de Regresión Visual
|Pros | Contras|
|-----|--------|
|Herramientas como ResembleJS utilizadas para la comparación de imágenes cuentan con buena documentación y ejemplos que hacen mas fácil la tarea de realizar este tipo de pruebas.|Se deben crear o ajustar scripts para obtener los resultados de las comparaciones de imágenes y definir si la prueba es exitosa o fallida de acuerdo a un umbral que varia según la aplicación o muchas veces la funcionalidad o pantallas.|
|Se puede reutilizar los escenarios existentes de pruebas E2E para ajustar la captura de imágenes que serán usadas como insumo para las pruebas de regresión visual.|Cualquier cambio así sea mínimo en la interfaz gráfica de la aplicación bajo pruebas puede resultar en pruebas fallidas sin necesariamente ser bugs, todo depende del umbral establecido para la comparación.|
|Las herramientas utilizadas son de fácil instalación y la ejecución de las pruebas es rápida.|Si se utilizan datos aleatorios en las pruebas también puede afectar el comportamiento.|


### ![image](https://user-images.githubusercontent.com/111475768/205505019-c3679c35-7c90-4330-8113-690dc00ea366.png) Pros y Contras Pruebas con Escenarios de validación de datos.
|Pros | Contras|
|-----|--------|
|Permite abarcar muchos escenarios de prueba al tiempo que se pone a prueba la validación de tipos de datos en un sistema|obliga a construir escenarios especificos para poder validar cada input por separado|
|Son excelentes para validar los casos frontera de un input, ya sea por exceso o por defecto de información|Se entra a validar la probabilidad de que en un flujo real exista este comportamiento|
|Los datos que se generan con longitud muy grande ayudan a validar el comportamiento visual de un campo en la página web en la que se encuentre|Los ajustes a realizar en la parte visual pueden llegar a ser complejos|


###  ![image](https://user-images.githubusercontent.com/111475768/205499684-895585a7-efaf-4e60-87a2-4b36b6cd9ad3.png) Listado Global de Issues detectados realizadas con las diferentes tecnicas.

|Identificador   de la prueba | Funcionalidad | Tecnica | Issue   Encontrado|
|-----------------------------|---------------|---------|-------------------|
PE001 | Editar   miembro | Exploración Manual | [Issue #1](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/37)
PE002 | Cambiar   ajuste de Usuario | Exploración Manual | [Issue #2](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/38)
PE003 | Ajustar   descripcion del sitio | Exploración Manual | [Issue #3](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/39)
PE004 | Configurar   nombre del sitio | Exploración Manual | [Issue #4](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/40)
PE005 | Sign   in - Realiza el inicio de sesión de los usuarios subscritos | Exploración Manual | [Issue #5](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/42)
PE006 | Publish   - Realiza la creación de nueva publicación. | Exploración Manual | [Issue #6](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/43)
PE007 | Forgot   - Realiza el envio de token para cambio de contraseña. | Exploración Manual | [Issue #7](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/44)
PE008 | Import   members - Permite realizar el registro de subscriptores de forma masiva por   medio de un cargue de un archivo CSV. | Exploración Manual | [Issue #8](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/45)
PE009 | Preview   - Cargar la previsualización de un post no vacio antes de su publicación. | Exploración Manual | [Issue #9](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/46)
PE010 | Admon   - Crear Pagina Nueva | Exploración Manual | [Issue #10](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/47)
PE011 | Admon   - Ordenar Post por fecha de Creacion | Exploración Manual | [Issue #11](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/48)
PE012 | Admon   - Configurar el sitio en modo privado | Exploración Manual | [Issue #12](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/49)
PE013 | Admon   - Personalizar Boton Suscripcion | Exploración Manual | [Issue #13](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/50)
PE014 | Admon   - Crear Miembro | Exploración Manual |  
PE015 | Admon   - Crear Tags | Exploración Manual |  
PE016 | Editar   un post Previamente creado | Exploración Manual |  
PE017 | Eliminar   un post | Exploración Manual |  
PE018 | Crear   una pagina | Exploración Manual |  
PE019 | Editar   una pagina | Exploración Manual |  
PE020 | Eliminar   una pagina | Exploración Manual |  
PE021 | Eliminar   un tag | Exploración Manual |  
PE022 | Login | Exploración Manual |  
PE023 | Configurar   nombre del sitio | Exploración Manual |  
PE024 | Ajustar   descripcion del sitio | Exploración Manual |  
PE025 | Crear   miembros | Exploración Manual |  
PE026 | Editar   miembro | Exploración Manual |  
PE027 | Navegación   por Ghost | Exploración   Sistematica | [Issue #14](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/15)
PE028 | Navegación   por Ghost | Exploración   Sistematica | [Issue #15](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/14)
PE029 | Navegación   por Ghost | Exploración   Sistematica | [Issue #16](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/13)
PE030 | Navegación   por Ghost | Exploración   Sistematica | [Issue #17](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/12)
PE031 | Navegación   por Ghost | Exploración   Sistematica | [Issue #18](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/11)
PE032 | Menu   General cambia entre las 2 versiones de Ghost | VRT | [Issue #19](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/17)
PE033 | Listado   de "Members" y estadisticas de usuarios nuevos por dia | VRT | [Issue #20](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/18)
PE034 | General   Settings | VRT | [Issue #21](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/19)
PE035 | Navegación   Home Sitio Principal | VRT | [Issue #22](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/20)
PE036 | Fuentes   en "Crear Pagina" | VRT | [Issue #23](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/21)
PE037 | Estilos   en "Crear Pagina" | VRT | [Issue #24](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/22)
PE038 | Función   de Publicación de Post y Paginas | VRT | [Issue #25](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/23)
PE039 | Navegación   por Sitio - Post Creados | VRT | [Issue #26](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/24)
PE040 | Error   filtros members | E2E  con Validación de Datos | [Issue #27](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/29)
PE041 | Error   crear member campo label | E2E  con Validación de Datos | [Issue #28](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/30)
PE042 | Error   editar member campo label | E2E  con Validación de Datos | [Issue #29](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/31)
PE043 | Error   newsletter campo nombre | E2E  con Validación de Datos | [Issue #32](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/32)
PE044 | Campo   fullname en profile | E2E  con Validación de Datos | [Issue #33](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/34)
PE045 | Error   de Validación de Titulo en la creación y edición de un POST | E2E  con Validación de Datos | [Issue #34](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/35)
PE046 | Error   de Validación de Titulo en la creación y edición de una Pagina | E2E  con Validación de Datos | [Issue #35](https://github.com/cris10958/MISO4104_202215_Equipo_White/issues/36)


###  ![image](https://user-images.githubusercontent.com/111475768/205520997-a01dd2ee-42ac-40f6-9911-c73e0d605c24.png) Retrospectiva
[Retrospectiva DAKI ](s8_retrospectiva)