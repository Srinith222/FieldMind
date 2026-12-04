# FieldMind AI

FieldMind AI is a farm-management web app for growers. It brings field information, crop checks, weather, produce listings, selling advice, and seasonal tasks into one workspace.

## Features

- **Farm dashboard:** View farm and field information in one place.
- **Crop detection:** Use the crop-scanning feature to review crop information.
- **Disease detection:** Submit a leaf photo for a diagnosis, with treatment and prevention guidance.
- **Weather:** View a seven-day forecast and field-specific advice.
- **Marketplace:** Create produce listings and review harvest grades.
- **Selling advisor:** Get a suggested price range and selling week.
- **Crop calendar:** See a dated task plan from sowing through harvest.
- **Adjustable opening animation:** Use the “Motion” button at the bottom right of the home page to change the animation’s length and intensity.

## Technology

The app is built with Next.js 16, React 19, TypeScript, and Tailwind CSS 4.

## Run locally

You’ll need Node.js and npm installed.

Install the project dependencies:

```bash
npm ci
```

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

To create and run a production build:

```bash
npm run build
npm start
```

To run the linter:

```bash
npm run lint
```

## Demo account

- **Email:** `demo@fieldmind.ai`
- **Password:** `demo1234`

## Weather setup

The weather feature can use an OpenWeather API key. Set the `WEATHER_API_KEY` environment variable before starting the app.

Without a key, the app uses a modelled forecast for the selected location.

## Data and persistence

Accounts, sessions, and marketplace listings are stored in memory. They reset when the server restarts, so this setup is intended for a demo rather than permanent record keeping.

For persistent data, replace the in-memory stores in `src/lib/auth.ts` and `src/app/api/marketplace/route.ts` with a database-backed store.

## Opening animation

The opening animation and its settings are in `src/components/intro.tsx`. On the home page, the “Motion” button lets you adjust its length and intensity.
