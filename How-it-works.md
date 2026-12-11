# How it works

## 1. Reading the sensors

- The app (`web/app.py`) starts some **background threads** on the Raspberry Pi.
- Every **5 seconds** they read the temperature, the light and the soil humidity.
- Every **5 minutes** a reading is saved in a file (`web/instance/lecturas_hoy.jsonl`).
- At the end of the day, the app saves the **daily average** in the database (table `datos_planta`).

## 2. The plant

- Each plant has a **type** (for example, Hydrangea). Each type has ideal ranges: min and max temperature, humidity and light.
- The Raspberry Pi takes care of the **last plant** of its owner (`USUARIO_RASPBERRY` in the `.env`).

## 3. Labels on the home page

The website (`web/static/etiquetas.js`) turns each value into a simple label with a color:

| Label | When | Color |
|---|---|---|
| Good | Inside the ideal range | Green |
| Dry, Cold, Hot, Low light, Too bright | A bit outside the range | Orange |
| Danger | Far outside the range | Red |
| Watered | Soil humidity above the max (the plant was just watered) | Blue |
| Night | At night, for the light card | Grey |

## 4. Alerts on the LCD screen

The file `web/avisos.py` decides when to show an alert:

| Alert | When | LCD text |
|---|---|---|
| Thirsty | Humidity below the min | I'm thirsty! / Please water me |
| Watered | Humidity above the max | I'm watered! / Thank you :D |
| Too hot | Temperature above the max | It's too hot! / Move me to shade |
| Too cold | Temperature below the min | I'm cold! / I need warmth |
| Too dark | Light below the min | It's too dark! / I need more sun |
| Too much sun | Light above the max | Too much sun! / I'm burning up! |

- Humidity alerts start at once. Temperature and light alerts need **5 readings in a row** (about 25 seconds), so a short shadow does not start an alert.
- Each alert shows the message and **beeps once** when it starts. It does not repeat while the problem continues.
- When the plant is **watered**, the LCD says thank you without a beep, and the website plays the selected song.

## 5. Weather

- Every hour the app gets the weather in Bilbao from **OpenWeatherMap** (`web/clima.py`).
- It is saved in the database (table `clima`).
- If there is **rain or a storm**, the home page shows an alert: bring your plant inside.

## 6. Coins, map and shop

- A new user starts with **150 coins**.
- **Map** (`/map`): nature places near you, from **OpenTripMap**, shown with Leaflet and OpenStreetMap. Click a place and claim it to get **100 coins**. You can claim **2 places per day**.
- **Shop** (`/tienda`): each song costs **100 coins**. Everybody has "Himno alegria" from the start.
- Bought songs are saved in the database, so they appear in the song list on the home page.

## 7. Chat with the plant

- The chat (`/chat`) uses an LLM (`web/asistente.py`).
- The plant knows its sensor values, its type and the weather outside, and answers as the plant.
- You can send a **photo** and it tells you which plant it is.
- Max **10 messages per minute** per IP.

## 8. Adding a plant

- After the first login, the user chooses a plant (`/elegir-planta`):
  - from the list of types,
  - by hand, writing its ideal ranges,
  - or with a **photo**: the AI finds the type and fills the form.

## 9. Calendar

- Click a day to see the **daily averages** of your plants and the weather outside that day.
- You only see your own plants.

## 10. Users

- Log in with **Google**.
- The account page shows your plant and lets you **delete your account**. All your plants, data and songs are deleted too.