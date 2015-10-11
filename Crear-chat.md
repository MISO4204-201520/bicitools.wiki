**Nombre:** `crearChat`

**Descripción:** Crea un chat con los usuarios especificados

**Entrada:** Nombre de usuario
```json
{
    "nombre": "Suspendisse consequat",
    "usuarios": [
        "nombre.usuario1",
        "nombre.usuario2",
        "nombre.usuario3"
    ]
}
```

**Salida:** Lista de chats
```json
{
    "code": 0,
    "value": "ok",
    "description": "ok"
}
```

**Observaciones:**
* La cantidad de usuarios mínima es 1.
* El nombre del chat es no afecta cuando es solo un usuario. Aplica cuando son 2 o más contactos