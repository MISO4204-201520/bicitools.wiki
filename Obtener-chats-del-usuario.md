**Nombre:** `obtenerChatsUsuario`

**Descripción:** Recibe la lista de chats en los que el usuario ha participado. Se invoca tan pronto se carga la página de Mensajería

**Entrada:** Nombre de usuario
```
"tempor.sapien"
```

**Salida:** Lista de chats
```json
{
    "code": 0,
    "value": "ok",
    "description": "ok",
    "data": {
        "nombreChat": "Nam Convallis",
        "usuarios": [
            {
                "nombre": "Etiam Augue Massa",
                "nickname": "nombre.usuario4",
                "foto": "http: //bicitools.com/imagenes/DJK#*ANQL$XBVAMLGY.jpg",
                "estado": ""
            },
            {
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
* Se debe retornar la lista organizada por el atributo `fechaUltimoMensaje`de forma descendente (Desde el más reciente hasta el más antiguo).
* El formato de fecha puede ser diferente al que se muestra en el Json (En el ejemplo es formato UNIX)
* El atributo `usuarios` trae los detalles de los usuarios que pertenecen al chat
  * El atributo `estado` hace referencia a una frase como se coloca en WhatsApp (*Hi there, im using WhatsApp!*)
* El atributo `recibido` es un boolean se usa para identificar si el último mensaje fue recibido o enviado por el usuario:
  * `false` si fue enviado por el usuario.
  * `true` si fue recibido de otro usuario. 