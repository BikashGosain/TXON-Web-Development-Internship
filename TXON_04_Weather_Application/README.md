# TXON Internship - Task 04: Real-Time Weather Web Application

A weather application created as **Task 04** of the TXON Internship Program. Users can search for a city and view its current weather information using the Open-Meteo public APIs.

## Built With

- HTML5
- Tailwind CSS (loaded through the Tailwind CDN)
- JavaScript
- Fetch API
- Async/Await
- Open-Meteo Geocoding API
- Open-Meteo Forecast API

## Features

- Search for a city by name
- Find the city's geographic coordinates using the Geocoding API
- Fetch current weather data for the selected coordinates
- Display current temperature
- Display relative humidity
- Display wind speed
- Display a weather description and matching emoji icon
- Show the local time of the weather data
- Display loading feedback while fetching data
- Handle invalid city names and network/API errors
- Load Kathmandu weather by default
- Responsive interface

## Project Structure

```text
TXON_04/
└── index.html
```

## Run Locally

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Run the page using Live Server, or deploy it to a static hosting service.
4. Keep an internet connection available. The application needs internet access for Tailwind CSS and the Open-Meteo APIs.

## How It Works

1. The user enters a city name.
2. JavaScript sends a request to the Open-Meteo Geocoding API.
3. The application gets the first matching location's latitude and longitude.
4. It sends those coordinates to the Open-Meteo Forecast API.
5. The returned current weather data is displayed on the page.
6. Loading and error messages are handled with `try`, `catch`, and `finally`.

## API Endpoints

- **Geocoding:** `https://geocoding-api.open-meteo.com/v1/search`
- **Forecast:** `https://api.open-meteo.com/v1/forecast`

The application does not require an API key for normal non-commercial use under Open-Meteo's applicable terms. Review the provider's current terms before using the service commercially.

## Useful Links

- [Open-Meteo Documentation](https://open-meteo.com/en/docs)
- [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)

## Deployment

This static application can be deployed using GitHub Pages, Netlify, or Vercel.

For GitHub Pages:

1. Push `index.html` to a GitHub repository.
2. Open the repository's **Settings**.
3. Select **Pages**.
4. Under the build and deployment settings, choose the branch containing `index.html` and the root folder.
5. Save and wait for GitHub Pages to publish the site.
6. Open the published URL and test a few city searches.

## Learning Outcomes

- Making API requests with `fetch()`
- Writing asynchronous functions with `async` and `await`
- Working with JSON responses
- Using geographic coordinates to retrieve weather data
- Handling loading states and errors
- Updating the DOM with API data

## Internship

**Program:** TXON Internship Program  
**Task:** 04 - Real-Time Weather Web Application  
**Developer:** Bikash Gosain
