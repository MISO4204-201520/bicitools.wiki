**Nombre:** `filtrarUsuarios`

**Descripción:** Filtra todos los usuarios por nombre o nickname que contengann la cadena de texto ingresada.

**Entrada:** Cadena de texto
```
"lorem"
```

**Salida:** Lista de usuarios que coinciden con la cadena de texto
```json
{
    "code": 0,
    "value": "ok",
    "description": "ok",
    "data": [
        {
            "nombre": "Etiam Lorem Massa",
            "nickname": "nombre.usuario4",
            "foto": "http://bicitools.com/imagenes/DJKANQLBVAMLGY.jpg",
            "estado": "",
            "amistadId": 1,
            "bloqueadoId": 0
        },
        {
            "nombre": "BlanditFinibus",
            "nickname": "lorem.usuario2",
            "foto": "",
            "estado": "Egestasloremeleifendnonnullafacilisinamnonmaximusnisl",
            "amistadId": 0,
            "bloqueadoId": 0
        }
    ]
}
```

**Observaciones:**
* Por rendimiento, no se recomienda invocar cada vez que se digite en un campo de texto: Solo se debe invocar cuando se hace clic en el botón buscar.
* `amistadId` obtiene el id de la amistad con el usuario en la base de datos. Si no son amigos, el valor es 0
* `bloqueadoId` obtiene el id del bloqueo con el usuario en la base de datos. Si no lo tiene bloqueado, el valor es 0