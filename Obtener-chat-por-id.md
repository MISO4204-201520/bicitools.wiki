**Nombre:** `obtenerChatPorId`

**Descripción:** Recibe todos los mensajes asociados al chat. Se invoca cuando se hace click en un chat de la lista de chats.

**Entrada:** Id del chat
```
1
```

**Salida:** Detalles del chat
```json
{
    "code": 0,
    "value": "ok",
    "description": "ok",
    "data": {
        "nombreChat": "Nam Convallis",
        "totalUsuarios": 2,
        "mensajes": [
            {
                "texto": "Nam convallis augue fringilla magna hendrerit tempor...",
                "fecha": 1444538449,
                "nombreUsuario": "Maecenas Tincidunt",
                "recibido": true
            },
            {
                "texto": "sapien?",
                "fecha": 1444538076,
                "nombreUsuario": "Maecenas Tincidunt",
                "recibido": true
            },
            {
                "texto": "Morbi lacinia justo sit amet est fermentum",
                "fecha": 1444538076,
                "nombreUsuario": "Lorem Ipsum",
                "recibido": false
            }
        ]
    }
}
```

**Observaciones:**
* Se deben retornar los mensajes organizados por el atributo `fecha` de forma ascendente (Desde el más antiguo hasta el más reciente).
* El formato de fecha puede ser diferente al que se muestra en el Json (En el ejemplo es formato UNIX)
* El atributo `recibido` es un boolean se usa para identificar si el mensaje fue recibido o enviado por el usuario:
  * `false` si fue enviado por el usuario.
  * `true` si fue recibido de otro usuario. 