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
            "esAmigo": false,
            "estaBloqueado": false
        },
        {
            "nombre": "BlanditFinibus",
            "nickname": "lorem.usuario2",
            "foto": "",
            "estado": "Egestasloremeleifendnonnullafacilisinamnonmaximusnisl",
            "esAmigo": true,
            "estaBloqueado": false
        }
    ]
}
```

**Observaciones:**
* Por rendimiento, no se recomienda invocar cada vez que se digite en un campo de texto: Solo se debe invocar cuando se hace clic en el botón buscar.