**Nombre:** `obtenerChatsUsuario`

**Descripción:** Recibe la lista de chats en los que el usuario ha participado. Se invoca tan pronto se carga la página de Mensajería

**Entrada:** Nombre de usuario
```
"tempor.sapien"
```

**Salida:** Lista de chats
```json
[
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
        "foto": "http://bicitools.com/imagenes/D734NVKHGO49GNE93Q.jpg",
        "fechaUltimoMensaje": 1444537023,
        "ultimoMensaje": "Ut pellentesque",
        "recibido": true
    }
]
```

**Observaciones:**
* EL formato de fecha puede ser diferente al que se muestra en el Json (En el ejemplo es formato UNIX)
* El atributo `recibido` es boolean:
  * `false` si el mensaje fue enviado por el usuario.
  * `true` si es recibido por otro contacto. 