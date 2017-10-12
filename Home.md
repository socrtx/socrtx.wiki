# Introducción
> Sistema de gestión de Profesiones y Profesionales.
>
> Esta aplicación permitirá crear un Sistema de gestión de Profesiones y profesionales para cada uno de ellos.

## ENTIDADES
A continuación presentamos el diagrama de clases del paquete de entidades:  

![api-architecture-profesional-entities](https://github.com/socrtx/APAW-ECP2-Karlos/blob/develop/docs/ejercicio.png)

# professions - API Rest 
## 
**professions**|**Llamada**|**Acción**
--|--|--
**Relación**|GET /professions|Recuperará todos las profesiones (professions) y lo devolverá en formato JSON. <br><br>[{ id: 1, description: ”Electricistas”, cost: 65000, expert: true },<br> { id: 2, description: ”Fontaneros”, cost: 55000, expert: false}]
**Detalle**|GET /professions/{**id**}|Recuperará la profesión con el id indicado en la URL y lo devolverá en formato JSON.<br> <br>{ id: 1, description: ”Fontanero”, cost: 55000, expert: true }
**Alta**|POST /professions/ <br> <br>{ id: 1,<br> description: ”Fontanero”,<br> cost: 55000,<br> expert: true }|Insertará una nueva profesión con los datos aportados en la petición en formato JSON.
**Modificación**|PUT /professions/{**id**}<br> { id: 1,<br> description: ”Electricistas” }|Actualizará la profesión con el id indicado en la URL con los datos aportados en la petición en formato JSON
**Baja**|DELETE /professions/{**id**} |Eliminará la profesión con el id indicado en la URL.
**Profesionales de una Profesión**|GET /professions/{**id**}/professionals|Recuperá todos los profesionales (professionals) en formato JSON, para la profesión con Id igual al **id**<br><br>[{ id: 10, phone: 686573341, city: ”Madrid”, type: “Calderas” },<br>{ id: 11, phone: 999888333, city: ”Toledo”, type: “Desagües” }]

# professionals- API Rest 
## 
**professions**|**Llamada**|**Acción**
--|--|--
**Relación**|GET /professionals|Recuperará todos los profesionales (professionals) y lo devolverá en formato JSON. <br><br> [{ id: 31, phone: 686573341, city: ”Madrid”, type: “Calderas” }, { id: 32, phone: 666333444, city: ”Toledo”, type: “Bajadas” }]
**Detalle**|GET /professionals/{**id**} |Recuperará un profesional con el id indicado en la URL y lo devolverá en formato JSON. <br><br> { id: 123, <br>phone: 686573341,<br> city: ”Madrid”, <br>type: “Calderas” }
**Alta**|POST /professionals/|Insertará un profesional con los datos aportados en la petición en formato JSON.
**Modificación**|PUT /professionals/{**id**} <br><br> { phone: 333444555,<br> city: ”Toledo”}|Actualizará un profesional con el id indicado en la URL con los datos aportados en la petición en formato JSON 
**Baja**|DELETE /professionals/{**id**}|Eliminará un profesional con el **id**indicado en la URL.

Parámetros | Respuesta | Respuesta si<br>_id_ no existe<br>_id_ no entero
--|--|--
-- | `OK (200) {{"id":2,"name":"Informática"},[3,5,7]}}` | `BAD_REQUEST(400)`<br> `{"error":"ThemeIdNotFoundException"}`<br>`{"error":"RequestInvalidException"}`


## ALTA profesión `POST /professions` 
> Admite varias veces una misma descripción de la profesión, No admite peticiones sin la descripción de la profesión o con la profesión vacía

Ejemplo: `POST /professions  {Informática}`

 Entrada | Respuesta | Respuesta sin profesión
--|--|--
`themeName: String`<br>Nombre del profesión | `CREATED (201)` | `BAD_REQUEST(400) {"error":"ThemeFieldInvalidException"}`

## DETALLE profesión `GET /professions/{id}`  
Ejemplo: `GET /professions/2`

Parámetros | Respuesta | Respuesta si<br>_id_ no existe<br>_id_ no entero
--|--|--
-- | `OK (200) {"id":2,"name":"Informática"}` | `BAD_REQUEST(400)`<br> `{"error":"ThemeIdNotFoundException"}`<br>`{"error":"RequestInvalidException"}`




