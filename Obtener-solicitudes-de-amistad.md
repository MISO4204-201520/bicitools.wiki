**Nombre:** `obtenerSolicitudesAmistad`

**Descripción:** Obtiene las solicitudes de amistad asociadas al usuario

**Entrada:** Nombre de usuario
```
"nombre.usuario1"
```

**Salida:** Solicitudes de amistad
```json
{
    "code": 0,
    "value": "ok",
    "description": "ok",
    "data": [
        {
            "amistadId": 1,
            "nombre": "Etiam Lorem Massa",
            "nickname": "nombre.usuario4",
            "foto": "http://bicitools.com/imagenes/DJKANQLBVAMLGY.jpg"
        },
        {
            "amistadId": 2,
            "nombre": "BlanditFinibus",
            "nickname": "lorem.usuario2",
            "foto": ""
        }
    ]
}
```

**Observaciones:**
* `amistadId` es el registro que previamente se ingresó cuando el otro usuario envió la solicitud