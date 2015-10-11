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
        "usuarios": [
            {
                "chatId": 1,
                "nombre": "Etiam Augue Massa",
                "nickname": "nombre.usuario4",
                "foto": "http: //bicitools.com/imagenes/DJK#*ANQL$XBVAMLGY.jpg",
                "estado": ""
            },
            {
                "chatId": 2,
                "nombre": "Vestibulum neque",
                "nickname": "nombre.usuario5",
                "foto": "",
                "estado": "Egestas lorem eleifend non nulla facilisi nam non maximus nisl"
            }
        ],
        "mensajes": [
            {
                "texto": "Namconvallisauguefringillamagnahendrerit...",
                "fecha": 1444538449,
                "nombreUsuario": "MaecenasTincidunt",
                "recibido": true
            },
            {
                "texto": "sapien?",
                "fecha": 1444538076,
                "nombreUsuario": "MaecenasTincidunt",
                "recibido": true
            },
            {
                "texto": "Morbilaciniajustositametestfermentum",
                "fecha": 1444538076,
                "nombreUsuario": "LoremIpsum",
                "recibido": false
            }
        ]
    }
}
```

**Observaciones:**
* Se deben retornar los mensajes organizados por el atributo `fecha` de forma ascendente (Desde el más antiguo hasta el más reciente).
* El formato de fecha puede ser diferente al que se muestra en el Json (En el ejemplo es formato UNIX)
* El atributo `usuarios` trae los detalles de los usuarios que pertenecen al chat
  * El atributo `chatId` es el id de la relación entre el chat y el usuario
  * El atributo `estado` hace referencia a una frase como se coloca en WhatsApp (*Hi there, im using WhatsApp!*)
* El atributo `recibido` es un boolean se usa para identificar si el mensaje fue recibido o enviado por el usuario:
  * `false` si fue enviado por el usuario.
  * `true` si fue recibido de otro usuario. 