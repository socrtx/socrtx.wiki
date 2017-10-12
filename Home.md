# Introducción
> Sistema de gestión de Profesiones y Profesionales.
>
> Esta aplicación permitirá crear un Sistema de gestión de Profesiones y profesionales para cada uno de ellos.

## ENTIDADES
A continuación presentamos el diagrama de clases del paquete de entidades:  

![api-architecture-profesional-entities](https://github.com/socrtx/APAW-ECP2-Karlos/blob/develop/docs/ejercicio.png)

# professions - API Rest 
## 
professions| Llamada | Acción 
--|--|--
**Relación**|GET /professions|Recuperará todos las profesiones (professions) y lo devolverá en formato JSON.
**Detalle**|GET /professions/7|Recuperará la profesión con el id indicado en la URL y lo devolverá en formato JSON.
**Alta **|POST /professions/|Insertará una nueva profesión con los datos aportados en la petición en formato JSON.
**Modificación**|PUT /professions/{/77|Actualizará la profesión con el id indicado en la URL con los datos aportados en la petición en formato JSON
**Baja**|DELETE /professions/57|Eliminará la profesión con el id indicado en la URL.
**Profesionales de una Profesión**|GET /professions/2/professionals|Recuperá todos los profesionales (professionals) en formato JSON, para la profesión con Id igual a 2

# professionals- API Rest 
## 
professions| Llamada | Acción 
--|--|--
**Relación**|GET /professionals|Recuperará todos los profesionales (professionals) y lo devolverá en formato JSON.
**Detalle**|GET /professionals/7|Recuperará un profesional con el id indicado en la URL y lo devolverá en formato JSON.
**Alta **|POST /professionals/|Insertará un profesional con los datos aportados en la petición en formato JSON.
**Modificación**|PUT /professionals/{/77|Actualizará un profesional con el id indicado en la URL con los datos aportados en la petición en formato JSON
**Baja**|DELETE /professionals/57|Eliminará un profesional con el id indicado en la URL.
**Profesionales de una**|GET /professions/2/professionals|Recuperá todos los profesionales (professionals) en formato JSON, para la profesión con Id igual a 2




ALTA | POST /professions | Insertará una nueva profesión con los datos aportados en la petición en formato JSON. | | Recuperará todos las profesiones (professions) y lo devolverá en formato JSON.| .
--|--|--|--|--|--
## POST /professions Add a new profession
## PUT /professions Update an exiting profession
## GET /professions/{Id} Find profession by Id
## POST /professions/{Id} Update a profession with with data
## DELETE /professions/{Id} Delete a profession

## LISTADO Profesionales para una Profesión
 `GET /professions/{id}/professionals`  
Ejemplo: `GET /professions/2/professionals`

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




