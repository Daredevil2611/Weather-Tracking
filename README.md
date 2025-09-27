# Weather Tracking Web App

This is a React-based web application that allows users to track current weather conditions for any city using a public weather API (such as OpenWeatherMap).

## Features
- Search for weather by city name
- Display current temperature, weather description, and icon
- Responsive and modern UI

## Getting Started

### Prerequisites
- Node.js (v16 or newer recommended)
- npm (comes with Node.js)

### Setup
1. Install dependencies:
   ```sh
   npm install
   ```
2. Start the development server:
   ```sh
   npm start
   ```
3. Open your browser and go to `http://localhost:3000`

### API Key
This app uses the OpenWeatherMap API. You need to get a free API key from [OpenWeatherMap](https://openweathermap.org/api) and add it to a `.env` file in the project root:

```
REACT_APP_OPENWEATHER_API_KEY=your_api_key_here
```

### Deploying
You can deploy this app to GitHub Pages, Vercel, Netlify, or any static hosting provider.

## Uploading to GitHub
1. Initialize a git repository (if not already):
   ```sh
   git init
   ```
2. Add all files:
   ```sh
   git add .
   ```
3. Commit:
   ```sh
   git commit -m "Initial commit"
   ```
4. Create a new repository on GitHub and follow the instructions to push your code.

## License
MIT
