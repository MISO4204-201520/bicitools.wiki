**Nombre:** `obtenerUsuariosBloqueados`

**Descripción:** Obtiene los usuarios bloqueados asociados al usuario.

**Entrada:** Nombre de usuario
```
"nombre.usuario1"
```

**Salida:** Usuarios bloqueados por el usuario
```json
{
    "code": 0,
    "value": "ok",
    "description": "ok",
    "data": [
        {
            "bloqueadoId": 1,
            "nombre": "Etiam Lorem Massa",
            "nickname": "nombre.usuario4",
            "foto": "http://bicitools.com/imagenes/DJKANQLBVAMLGY.jpg"
        },
        {
            "bloqueadoId": 2,
            "nombre": "BlanditFinibus",
            "nickname": "lorem.usuario2",
            "foto": ""
        }
    ]
}
```

**Observaciones:**
* `bloqueadoId` obtiene el id del bloqueo con el usuario en la base de datos.