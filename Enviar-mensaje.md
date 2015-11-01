**Nombre:** `enviarMensaje`

**Descripción:** Envía un mensaje a los usuarios asociados al chat

**Entrada:** Chat, usuarioUsuario, Mensaje
```json
{
    "mensaje": "Morbi placerat nibh arcu, in sodales turpis dignissim nec",
    "idChat": 6,
    "usuario": "usuario1"
}
```

**Salida:** Confirmación de envío
```json
{
    "code": 0,
    "value": "ok",
    "description": "ok"
}
```

**Observaciones:**
* El atributo `usuarioChatId` es el id de la relación entre el chat y el usuario. Debe haberlo recibido previamente de [[Obtener chat por id]]