**Nombre:** `obtenerAmigosUsuario`

**Descripción:** Obtiene los amigos asociados al usuario.

**Entrada:** Nombre de usuario
```
"nombre.usuario1"
```

**Salida:** Amigos del usuario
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
* `amistadId` obtiene el id de la amistad con el usuario en la base de datos.