# Weather App

A browser-based weather interface that looks up a location with the OpenWeatherMap current-weather API and displays temperature, conditions, and country information.

## Run

Serve the repository directory locally so the app's relative asset paths resolve:

```bash
python -m http.server 8000
```

Open <http://localhost:8000/Weather%20App/> in a browser and search for a city or country. Internet access and a valid OpenWeatherMap API credential are required. The current client code contains a credential: revoke/rotate it before publishing or deploying, and do not put private API keys in browser code. Use a backend proxy or a provider-supported restricted key for a deployed app.
