## [Máster en Ingeniería Web por la Universidad Politécnica de Madrid (miw-upm)](http://miw.etsisi.upm.es)
### *Front-end para Móviles* - Práctica FEM2 - **Carlos Blanco Vaquerizo**
#### FEM. 2 Persistencia y conexión con servicios remotos 
#### Android Apps Contacts Content Provider on cloud (developed API)

**App 1: Content Provider Server and API Server**
- Proporciona Contactos Telefónicos.
- Verifica que dichos contactos están en la nube, a través de una API. Descargando los que le faltan y añadiendo los que tiene de más. 

POST https://api.contactos.es 
GET  https://api.contactos.es/{phoneNumber}
DELET https://api.contactos.es/{phoneNumber}

App 2: Content Provider Client - Agenda Telefónica - CRUD Contactos, con persistencia de datos CSV, ListView Contactos, Permite realizar llamadas.

***

# contacts- API Rest 
**contacts**|**Llamada**|**Acción**
--|--|--
**Relación**|GET /contacts|Recuperará todos las contactos(contacts) y lo devolverá en formato JSON. <br><br>[{ id: 1, description: ”Electricistas”, cost: 65000, expert: true },<br> {
  {
    "id": "1",
    "first_name": "Adela Antonia",
    "middle_name": "Aguirre",
    "address": "Calle Vázquez de Coronado, 5 01 B",
    "email": "m.aguirrea@gmail.com",
    "phone": "607609590"
  },
  {
    "id": "2",
    "first_name": "Santiago",
    "middle_name": "Ahuese",
    "address": "Calle Francisco Pizarro, 1 Bajo B",
    "email": "m.ahueses@gmail.com",
    "phone": "685208925"
  } }
**Detalle**|GET /contacts/{**id**}|Recuperará la contactocon el id indicado en la URL y lo devolverá en formato JSON.<br> <br>{ id: 1, description: ”Fontanero”, cost: 55000, expert: true }
**Alta**|POST /contacts/ <br> <br>{ id: 1,<br> description: ”Fontanero”,<br> cost: 55000,<br> expert: true }|Insertará una nueva contactocon los datos aportados en la petición en formato JSON.
**Modificación**|PUT /contacts/{**id**}<br> { id: 1,<br> description: ”Electricistas” }|Actualizará la contactocon el id indicado en la URL con los datos aportados en la petición en formato JSON
**Baja**|DELETE /contacts/{**id**} |Eliminará la contactocon el id indicado en la URL.
**Profesionales de una Profesión**|GET /contacts/{**id**}/professionals|Recuperá todos los profesionales (professionals) en formato JSON, para la contactocon Id igual al **id**<br><br>[{ id: 10, phone: 686573341, city: ”Madrid”, type: “Calderas” },<br>{ id: 11, phone: 999888333, city: ”Toledo”, type: “Desagües” }]
***
La presente tarea pretende abarcar los diferentes conceptos y técnicas estudiados en la asignatura. Para conseguir este objetivo se propone al alumno el desarrollo de dos aplicaciones Android que cumplan los siguientes requerimientos:

* La primera aplicación (gestor de información) se deberá conectar a servicios externos para la obtención/gestión de información. 
Por ejemplo, se puede desarrollar una aplicación para realizar el seguimiento de las novedades sobre un grupo musical, sobre una película, información sobre tráfico, emisiones, etc. Como origen de la información se pueden emplear APIs de sitios como Gracenote, TMDb, Spotify, etc. (p.e. en Mashape es sencillo encontrar APIs libres sobre casi cualquier temática). Para realizar la conexión a servicios externos se recomienda el empleo de bibliotecas como Retrofit o Volley.
* Dicho gestor de información además empleará una base de datos en el dispositivo y un proporcionará un proveedor de contenidos
En la base de datos se pueden guardar las películas favoritas del usuario, o sus artistas preferidos, etc. Adicionalmente también se sugiere el empleo de preferencias en caso de que la aplicación así lo requiera. El proveedor de contenidos proporcionará la interfaz de acceso a la información a la segunda aplicación.
* La segunda aplicación (cliente) accederá a la información proporcionada por el gestor de contenidos. Se propone, por ejemplo, desarrollar un sistema de notas o calificaciones propio del usuario sobre la información gestionada en el gestor de contenidos.
Para evaluar la tarea se tendrá en cuenta el tipo de servicio externo empleado, valorándose muy positivamente el almacenamiento de información en dicho servicio (es decir, el empleo del servicio externo tanto para obtener información, como para su almacenamiento).

NOTA: El fichero enviado deberá permitir abrir el proyecto con Android Studio para su reconstrucción. Al igual que en la tarea anterior, se deberá incluir un documento describiendo el trabajo realizado (y también se deberán eliminar todos aquellos ficheros o directorios innecesarios para la reconstrucción del proyecto).