# How it works

## Sensors
- Background threads in `web/app.py` read the sensors every **5 seconds**.
- The **daily average** is saved in the database (`datos_planta`).
- The Raspberry Pi takes care of the last plant of its owner (`USUARIO_RASPBERRY`).

## Labels (home page)
Each plant type has ideal ranges. `web/static/etiquetas.js` shows:
- **Good** (green): inside the range.
- **Dry / Cold / Hot / Low light** (orange): a bit outside.
- **Danger** (red): far outside.
- **Watered** (blue): soil humidity above the max.

## LCD alerts
`web/avisos.py` shows a message and **beeps once** when there is a problem: thirsty, too hot, too cold, too dark or too much sun.
- Temperature and light need **5 readings in a row**.
- When the plant is **watered**, the LCD says thank you and the website plays a song.

## Weather
Every hour from **OpenWeatherMap**. If there is rain or a storm, the home page shows an alert.

## Coins
- New users start with **150 coins**.
- **Map**: nature places near you (OpenTripMap + Leaflet). Claim a place to get **100 coins** (2 per day).
- **Shop**: each song costs **100 coins**.

## Other pages
- **Chat**: talk to your plant (LLM). It knows its sensors and the weather, and recognises plants in photos.
- **Add plant**: from a list, by hand, or with a photo (AI).
- **Calendar**: daily averages of your plants and the weather.
- **Account**: log in with Google, see your plant, delete your account.