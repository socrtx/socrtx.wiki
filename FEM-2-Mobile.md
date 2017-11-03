## [Máster en Ingeniería Web por la Universidad Politécnica de Madrid (miw-upm)](http://miw.etsisi.upm.es)
### *Front-end para Móviles* - Práctica FEM2 - **Carlos Blanco Vaquerizo**
#### FEM. 2 Persistencia y conexión con servicios remotos 
#### Android Apps Contacts Content Provider on cloud (developed API)

### **Demo**
[https://www.youtube.com/watch?v=GNXijLe9WCc&feature=youtu.be](https://www.youtube.com/watch?v=GNXijLe9WCc&feature=youtu.be)

--|--|--
![agenda1](/images/agenda1.png)|![agenda1](/images/agenda1.png)|![agenda1](/images/agenda1.png)
![agenda1](/images/agenda1.png)|![agenda1](/images/agenda1.png)|![agenda1](/images/agenda1.png)
![agenda1](/images/agenda1.png)|![agenda1](/images/agenda1.png)|![agenda1](/images/agenda1.png)

***

### App 1: Content Provider Server and API Server**
- Proporciona Contactos Telefónicos.
- Verifica que dichos contactos están en la nube, a través de una API. Descargando los que le faltan y añadiendo los que tiene de más. 

***

### App 2: Content Provider Client - Agenda Telefónica - CRUD Contactos, con persistencia de datos CSV, ListView Contactos, Permite realizar llamadas.

***

### API Rest - contacts
**contacts**|**Llamada**|**Acción**
--|--|--
**Relación**|GET /contacts|Recuperará todos las contactos(contacts) y lo devolverá en formato JSON. <br><br> [{"id": "1", "first_name": "Adela Antonia", "middle_name": "Aguirre", "address": "Calle Vázquez de Coronado, 5 01 B", "email": "m.aguirrea@gmail.com", "phone": "607609590"},<br> {"id": "2", "first_name": "Santiago", "middle_name": "Ahuese", "address": "Calle Francisco Pizarro, 1 Bajo B", "email": "m.ahueses@gmail.com", "phone": "685208925" }]  
**Detalle**|GET /contacts/{**id**}|Recuperará la contacto con el id indicado en la URL y lo devolverá en formato JSON.<br> <br>{ "id": "1", "first_name": "Adela Antonia", "middle_name": "Aguirre", "address": "Calle Vázquez de Coronado, 5 01 B", "email": "m.aguirrea@gmail.com", "phone": "607609590" }
**Alta**|POST /contacts/ <br> <br>  { "id": "3",<br> "first_name": "Daiana",<br> "middle_name": "Altean",<br> "address": "Calle Vázquez de Coronado, 5 01 B",<br> "email": "a.alteand@gmail.com",<br> "phone": "620519407"<br>}|Insertará una nueva contacto con los datos aportados en la petición en formato JSON.
**Modificación**|PUT /contacts/{**id**}<br> { "id": "1", "first_name": "María Antonia", "phone": "607609595" }|Actualizará la contacto con el id indicado en la URL con los datos aportados en la petición en formato JSON
**Baja**|DELETE /contacts/{**id**} |Eliminará la contacto con el id indicado en la URL.

***