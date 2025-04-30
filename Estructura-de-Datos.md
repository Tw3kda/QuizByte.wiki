# 🧱 Estructura de Datos

Modelo de datos en Firestore:

## 👤 Usuarios

```json
{
  "userID": "abc123",
  "username": "Nico",
  "score": 210940,
  "gamesPlayed": 10,
  "rank": 135,
  "fandoms": ["Star Wars", "Harry Potter"],
  "friends": ["userX", "userY"]
}

## 🛋️ Lobbys

{
  "lobbyID": "xyz789",
  "host": "user123",
  "players": ["user123", "user456"],
  "status": "waiting", 
  "fandom": "Marvel"
}

## Notificaciones

{
  "notificationID": "notif001",
  "userID": "abc123",
  "message": "Te uniste al lobby de Nico"
}


