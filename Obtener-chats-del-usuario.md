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
    "data": [
        {
            "chatId": 1,
            "nombre": "Nam Convallis",
            "foto": "http://bicitools.com/imagenes/DJK#*ANQL$XBVAMLGY.jpg",
            "fechaUltimoMensaje": 1444538449,
            "ultimoMensaje": "Morbi placerat nibh arcu, in sodales turpis dignissim nec",
            "recibido": false
        },
        {
            "chatId": 2,
            "nombre": "Viverra Eget",
            "foto": "",
            "fechaUltimoMensaje": 1444537023,
            "ultimoMensaje": "Ut pellentesque",
            "recibido": true
        }
    ]
}
```

**Observaciones:**
* Se debe retornar la lista organizada por el atributo `fechaUltimoMensaje`de forma descendente (Desde el más reciente hasta el más antiguo).
* El formato de fecha puede ser diferente al que se muestra en el Json (En el ejemplo es formato UNIX)
* El atributo `recibido` es un boolean se usa para identificar si el último mensaje fue recibido o enviado por el usuario:
  * `false` si fue enviado por el usuario.
  * `true` si fue recibido de otro usuario. 