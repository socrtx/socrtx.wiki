# Introducción
> Sisprofesión de Gestión de Profesiones y Profesionales.
>
> Esta aplicación permitirá crear un sisprofesión de gestión de Profesiones y realizar la gestión de profesionales para cada una de las profesiones.

## ENTIDADES
A continuación presentamos el diagrama de clases del paquete de entidades:  
![api-architecture-simulation-theme-entities](https://github.com/socrtx/APAW-ECP2-Karlos/blob/develop/docs/ejercicio.png)


# API Rest professions

## 
professions | Llamada | Acción
--|--|--

ALTA - Insertará una nueva profesión con los datos aportados en la petición en formato JSON.
POST /professions Add a new profession
Parámetros | Respuesta | Respuesta si<br>_id_ no existe<br>_id_ no entero
--|--|--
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




