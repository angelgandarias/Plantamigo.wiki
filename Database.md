# Database

**PostgreSQL**. Tables in `web/basedatos/schema.sql`. To create the database: `python web/basedatos/crear_bd.py`.

| Table | What it stores |
|---|---|
| `usuarios` | Users (Google login) and their coins |
| `perfil_planta` | Plant types and their ideal ranges (temperature, humidity, light) |
| `plantas` | Each user's plants and their type |
| `datos_planta` | Daily averages of the sensors for each plant |
| `clima` | Weather outside (OpenWeatherMap), one row per hour |
| `canciones` | Songs for the buzzer |
| `usuarios_canciones` | Songs each user has unlocked |

## Relations
- A user has many **plants**. Each plant has one **type** (`perfil_planta`).
- A plant has many rows in **datos_planta** (one per day).
- Users and songs: many to many (`usuarios_canciones`).
- If a user is deleted, their plants, data and songs are deleted too (`ON DELETE CASCADE`).