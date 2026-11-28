<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Weather App | TXON Internship</title>

    <script src="https://cdn.tailwindcss.com"></script>

</head>


<body class="min-h-screen bg-gradient-to-br from-blue-950 via-indigo-900 to-purple-950 flex items-center justify-center p-4">


    <main class="w-full max-w-md bg-white/95 rounded-3xl shadow-2xl p-7">


        <!-- Header -->

        <div class="text-center mb-7">

            <h1 class="text-3xl font-bold text-gray-800">
                Weather App
            </h1>

            <p class="text-gray-500 mt-2">
                Check real-time weather anywhere.
            </p>

        </div>


        <!-- Search -->

        <form id="searchForm" class="flex gap-2 mb-6">

            <input
                type="text"
                id="cityInput"
                placeholder="Enter city name..."
                class="flex-1 min-w-0 border border-gray-300 rounded-xl px-4 py-3 outline-none focus:border-blue-500"
                required
            >

            <button
                type="submit"
                id="searchBtn"
                class="bg-blue-600 text-white px-5 rounded-xl hover:bg-blue-700 transition">

                Search

            </button>

        </form>


        <!-- Error Message -->

        <p id="errorMessage"
            class="hidden text-center text-red-500 mb-5 text-sm">

        </p>


        <!-- Loading -->

        <div id="loading" class="hidden text-center py-8">

            <p class="text-blue-600 font-semibold animate-pulse">
                Fetching weather information...
            </p>

        </div>


        <!-- Weather Information -->

        <section id="weatherResult" class="hidden text-center">


            <!-- Location -->

            <h2 id="cityName" class="text-2xl font-bold text-gray-800">
                Kathmandu
            </h2>

            <p id="countryName" class="text-gray-500">
                Nepal
            </p>


            <!-- Weather Icon -->

            <div id="weatherIcon" class="text-8xl my-5">
                ☀️
            </div>


            <!-- Temperature -->

            <h2 id="temperature"
                class="text-6xl font-bold text-gray-800">

                25°C

            </h2>


            <!-- Condition -->

            <p id="weatherCondition"
                class="text-gray-500 text-lg mt-3">

                Clear Sky

            </p>


            <!-- Weather Details -->

            <div class="grid grid-cols-2 gap-4 mt-8">


                <!-- Humidity -->

                <div class="bg-blue-50 p-5 rounded-xl">

                    <div class="text-3xl mb-2">
                        💧
                    </div>

                    <p class="text-gray-500 text-sm">
                        Humidity
                    </p>

                    <h3 id="humidity"
                        class="text-xl font-bold text-gray-800">

                        60%

                    </h3>

                </div>


                <!-- Wind -->

                <div class="bg-blue-50 p-5 rounded-xl">

                    <div class="text-3xl mb-2">
                        🌬️
                    </div>

                    <p class="text-gray-500 text-sm">
                        Wind Speed
                    </p>

                    <h3 id="windSpeed"
                        class="text-xl font-bold text-gray-800">

                        10 km/h

                    </h3>

                </div>

            </div>


            <!-- Last Updated -->

            <p id="lastUpdated"
                class="text-xs text-gray-400 mt-6">

            </p>

        </section>


        <!-- Initial Message -->

        <div id="initialMessage" class="text-center py-8">

            <div class="text-6xl mb-4">
                🌤️
            </div>

            <p class="text-gray-500">
                Search for a city to see its current weather.
            </p>

        </div>


        <!-- Footer -->

        <div class="border-t mt-8 pt-5 text-center">

            <p class="text-sm text-gray-400">
                Developed by Bikash Gosain | TXON Task 04
            </p>

            <p class="text-xs text-gray-400 mt-2">
                Weather data powered by Open-Meteo
            </p>

        </div>


    </main>


    <script>


        // 1. DOM Elements

        const searchForm = document.getElementById("searchForm");

        const cityInput = document.getElementById("cityInput");

        const searchBtn = document.getElementById("searchBtn");

        const weatherResult = document.getElementById("weatherResult");

        const loading = document.getElementById("loading");

        const errorMessage = document.getElementById("errorMessage");

        const initialMessage = document.getElementById("initialMessage");


        // 2. Search Form Event

        searchForm.addEventListener("submit", async function(event) {

            event.preventDefault();

            const city = cityInput.value.trim();

            if (!city) {

                showError("Please enter a city name.");

                return;

            }

            await getWeather(city);

        });


        // 3. Fetch Weather Data

        async function getWeather(city) {

            try {

                // Show Loading

                loading.classList.remove("hidden");

                weatherResult.classList.add("hidden");

                initialMessage.classList.add("hidden");

                errorMessage.classList.add("hidden");

                searchBtn.disabled = true;

                searchBtn.textContent = "Searching...";


                // Step 1: Get City Coordinates

                const geoURL =
                    `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(city)}&count=1&language=en&format=json`;

                const geoResponse = await fetch(geoURL);

                if (!geoResponse.ok) {
                    throw new Error("Unable to connect to location service.");
                }

                const geoData = await geoResponse.json();


                // Check City

                if (!geoData.results || geoData.results.length === 0) {

                    throw new Error("City not found. Please enter a valid city name.");

                }


                const location = geoData.results[0];

                const latitude = location.latitude;

                const longitude = location.longitude;


                // Step 2: Fetch Weather Information

                const weatherURL =
                    `https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,relative_humidity_2m,apparent_temperature,is_day,precipitation,weather_code,wind_speed_10m&timezone=auto`;

                const weatherResponse = await fetch(weatherURL);

                if (!weatherResponse.ok) {

                    throw new Error("Unable to fetch weather information.");

                }

                const weatherData = await weatherResponse.json();


                // Step 3: Display Weather

                displayWeather(location, weatherData);


            } catch (error) {

                showError(error.message);

            } finally {

                loading.classList.add("hidden");

                searchBtn.disabled = false;

                searchBtn.textContent = "Search";

            }

        }


        // 4. Weather Code Description

        function getWeatherDescription(code) {

            const weatherCodes = {

                0: ["Clear Sky", "☀️"],
                1: ["Mainly Clear", "🌤️"],
                2: ["Partly Cloudy", "⛅"],
                3: ["Overcast", "☁️"],

                45: ["Fog", "🌫️"],
                48: ["Depositing Rime Fog", "🌫️"],

                51: ["Light Drizzle", "🌦️"],
                53: ["Moderate Drizzle", "🌧️"],
                55: ["Dense Drizzle", "🌧️"],

                61: ["Slight Rain", "🌧️"],
                63: ["Moderate Rain", "🌧️"],
                65: ["Heavy Rain", "🌧️"],

                71: ["Slight Snow", "🌨️"],
                73: ["Moderate Snow", "❄️"],
                75: ["Heavy Snow", "❄️"],

                80: ["Rain Showers", "🌦️"],
                81: ["Moderate Rain Showers", "🌧️"],
                82: ["Violent Rain Showers", "⛈️"],

                95: ["Thunderstorm", "⛈️"],
                96: ["Thunderstorm with Hail", "⛈️"],
                99: ["Heavy Thunderstorm", "⛈️"]

            };

            return weatherCodes[code] || ["Unknown Weather", "🌡️"];

        }


        // 5. Display Weather Information

        function displayWeather(location, data) {

            const current = data.current;

            const weather =
                getWeatherDescription(current.weather_code);


            document.getElementById("cityName").textContent =
                location.name;

            document.getElementById("countryName").textContent =
                [location.admin1, location.country]
                    .filter(Boolean)
                    .join(", ");

            document.getElementById("weatherIcon").textContent =
                weather[1];

            document.getElementById("temperature").textContent =
                `${Math.round(current.temperature_2m)}°C`;

            document.getElementById("weatherCondition").textContent =
                weather[0];

            document.getElementById("humidity").textContent =
                `${current.relative_humidity_2m}%`;

            document.getElementById("windSpeed").textContent =
                `${current.wind_speed_10m} km/h`;


            document.getElementById("lastUpdated").textContent =
                `Last updated: ${current.time.replace("T", " ")} (local time)`;


            weatherResult.classList.remove("hidden");

        }


        // 6. Error Handling

        function showError(message) {

            errorMessage.textContent = message;

            errorMessage.classList.remove("hidden");

            weatherResult.classList.add("hidden");

            initialMessage.classList.add("hidden");

        }


        // 7. Default City

        getWeather("Kathmandu");


    </script>

</body>

</html>