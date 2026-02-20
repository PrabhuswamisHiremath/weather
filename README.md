# Weather Application (React)

A React front-end that displays weather using the [OpenWeatherMap API](https://openweathermap.org/api).

## Features

- **View Current Weather** — Search by city to see current conditions, temperature, humidity, pressure, wind, visibility, and clouds.
- **View Weather History** — Recently viewed locations are saved; click any to load that city again.
- **5-Day Forecast** — Daily min/max and conditions for the next 5 days.
- **API Key** — Uses your OpenWeatherMap API key from environment variables.

## Setup

1. **Get an API key**  
   Sign up at [OpenWeatherMap](https://openweathermap.org/api) and create an API key.

2. **Configure the key**  
   - Copy `.env.example` to `.env`
   - Replace `your_api_key_here` with your key:

   ```
   VITE_WEATHER_API_KEY=paste_your_key_here
   ```

3. **Install and run**

   ```bash
   npm install
   npm run dev
   ```

   Open the URL shown in the terminal (e.g. http://localhost:5173).

## Build

```bash
npm run build
npm run preview
```

## Tech

- React 18
- Vite 5
- OpenWeatherMap API (current weather + 5-day forecast)
- CSS modules
