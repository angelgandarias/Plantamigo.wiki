# REST API

All data uses **JSON**. Routes are in `web/app.py`.

## Sensors and plant
| Method | Route | What it does |
|---|---|---|
| GET | `/api/temperatura` | Temperature |
| GET | `/api/luz` | Light, and if it is day |
| GET | `/api/humedad` | Soil humidity |
| GET | `/api/perfil` | Plant name, type and ideal ranges |
| GET | `/api/clima` | Weather outside, and rain/storm alert |
| GET | `/api/dia/<fecha>` | Daily averages of your plants and the weather (date: `YYYY-MM-DD`) |

Example: `GET /api/temperatura` → `{"temperatura": 21.5, "antiguedad_s": 3}`

## Songs, coins and map
| Method | Route | What it does |
|---|---|---|
| GET | `/api/canciones` | Your songs |
| POST | `/api/melodia` | Play a song on the buzzer: `{"cancion": "himno_alegria", "volumen": 0.05}` |
| POST | `/api/tienda/comprar` | Buy a song: `{"cancion": "tetris"}` |
| GET | `/api/lugares` | Nature places near a point (`lat`, `lon`, `radio`, `filtro`) |
| POST | `/api/mapa/reclamar` | Claim a place: +100 coins (2 per day) |

## Chat and plants
| Method | Route | What it does |
|---|---|---|
| POST | `/api/chat` | Send messages (and a photo) to the plant |
| POST | `/api/planta/reconocer` | Find the plant type from a photo |

## Users
| Method | Route | What it does |
|---|---|---|
| POST | `/api/auth/google` | Log in with Google |
| GET | `/api/auth/me` | Logged-in user |
| POST | `/api/auth/logout` | Log out |
| POST | `/api/auth/borrar` | Delete your account |

## Test mode
| Method | Route | What it does |
|---|---|---|
| POST | `/api/pruebas` | Set fake sensor values (only with `MODO_PRUEBAS=1`) |

## Pages
`/` home · `/chat` · `/calendar` · `/map` · `/tienda` shop · `/login` account · `/elegir-planta` add a plant