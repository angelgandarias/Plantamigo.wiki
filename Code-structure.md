# Code structure

```
Plantamigo/
├── sensores/          Hardware (one file per part)
├── web/
│   ├── app.py         Main app: Flask routes and background threads
│   ├── app_local.py   Runs the app on a laptop with fake sensors
│   ├── basedatos/     PostgreSQL: tables and queries
│   ├── templates/     HTML pages and CSS
│   ├── static/        JavaScript and images
│   └── *.py           One module per feature (see below)
├── tests/             Tests with pytest
├── requirements.txt
└── .env.example       Settings and API keys (copy to .env)
```

## sensores/
- `temperature.py`, `lightSensor.py`, `moisture.py`: read the sensors.
- `LED.py`: LCD screen.
- `buzzer.py`: beeps and songs. `repertorio.py`: list of songs.

## web/ modules
- `avisos.py`: when to show an alert.
- `rangos.py`: ideal ranges of the plant.
- `ciclo_solar.py`: day or night.
- `clima.py`: weather (OpenWeatherMap).
- `lugares.py`: map places (OpenTripMap).
- `asistente.py`: chat with the LLM.
- `monedas.py`: coins and songs.

## web/basedatos/
- `schema.sql`: tables. `crear_bd.py`: creates the database.
- `__init__.py`, `consultas.py`: queries.
- `acumulador.py`: daily averages.

## How it connects
Sensors → `app.py` → database, LCD and buzzer → website (REST API).