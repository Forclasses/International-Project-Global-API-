CMIS 130 Section 092
SIUE

Contributors:
Christopher Edward Bruce

Alexander Felix Kirsten

Arif Emre Güzel

Name: WetterPlan
Explanation:
WetterPlan is a command-line weather planning prototype that fetches real-time hourly forecasts from the Open-Meteo API and provides 
temperature-unit conversion along with activity and clothing recommendations.

Make sure all four Python modules are in the same project directory:
- `main.py` – Entry point, user input validation, cooldown handling, JSON export, and built in `assert` tests. 
- `weather_api.py` – Location search (Open-Meteo Geocoding API) and hourly forecast retrieval/parsing (Open-Meteo Forecast API).
- `weather_display.py` – Temperature conversion (`C`/`F`) and formatted hourly terminal table display.
- `recommendation.py` – Weather-based activity and clothing suggestions.
Note: Running the program will automatically generate `ForUser.json` in the same folder with your latest forecast and recommendations.


Setup:
1. Ensure Python 3.9 or higher is installed.
2. Open a terminal in the project folder and install the required packages:
   
   pip install requests tzdata
   
   (If `pip` is not recognized on Windows, run `python -m pip install requests tzdata`.)

How to Run:
Start the application from the project directory:

python main.py


Testing and Usage
- Built-in Tests: When `main.py` starts, it automatically runs 14 offline `assert` tests to verify temperature conversion, JSON parsing,
     formatting, recommendations, and file saving before prompting for input.
- City Input: Enter a city name—optionally with a state or country for disambiguation (e.g., `Springfield, IL`, `Paris, France`, or `Mainz`).
- Temperature Unit: Enter `C` for Celsius or `F` for Fahrenheit.
- Output: View the hourly forecast and recommendations in the terminal, or open `ForUser.json` to inspect the saved JSON output.

Other:
- No API Keys Required: Uses the free Open-Meteo API over HTTPS; no accounts, passwords, or API keys are needed or stored.
- Rate-Limit Cooldown: Searching more than 5 cities in a single session triggers a 10-second cooldown to prevent excessive API requests.
- tzdata is being used.
Known Limits:
- Requires an active internet connection for live queries
- Ambiguous city names without a state/country default to the top geocoding match
- Forecasts are limited to short-term hourly windows
- - Command-line output is optimized for standard terminal widths and may wrap on narrow screens.

Example Output:
================ WetterPlan ================

Enter city name (e.g., 'Paris, France' or 'Springfield, IL'): Hamburg, Germany
Select temperature unit (C or F): C

--- Hourly Forecast for Hamburg (°C) ---
Local Time        | Temp    | Prob  | Wind       | Precip   | Rain     | Showers  | Snow    
----------------------------------------------------------------------------------------
2026-12-05 22:00 |  -1.4°C |    0% | 5.9 km/h   | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm
2026-12-05 23:00 |  -1.2°C |    0% | 6.0 km/h   | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm

================ WetterPlan Summary ================
City: Hamburg (53.55673, 9.996149)
Timezone: Europe/Berlin
Forecast Time: 2026-12-05 22:00
Temperature: -1.4°C
Precipitation Prob: 0%
Total Precipitation: 0.0 mm
Rain: 0.0 mm | Showers: 0.0 mm | Snowfall: 0.0 cm
Wind Speed: 5.9 km/h
Recommended Activities: Visit a museum, Go ice skating, Watch a movie
Clothing Suggestion: Wear a thick winter jacket, gloves, scarf and warm shoes.
====================================================

Results saved to ForUser.json:

Another Example Output:
================ WetterPlan ================

Enter city name (e.g., 'Paris, France' or 'Springfield, IL'): Edwardsville, IL
Select temperature unit (C or F): F

--- Hourly Forecast for Edwardsville (°F) ---
Local Time        | Temp    | Prob  | Wind       | Precip   | Rain     | Showers  | Snow    
----------------------------------------------------------------------------------------
2026-12-05 15:00 |  55.4°F |    0% | 7.6 km/h   | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm
2026-12-05 16:00 |  54.9°F |    1% | 4.3 km/h   | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm
2026-12-05 17:00 |  54.1°F |    1% | 7.0 km/h   | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm
2026-12-05 18:00 |  53.8°F |    3% | 4.7 km/h   | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm
2026-12-05 19:00 |  52.5°F |    6% | 7.6 km/h   | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm
2026-12-05 20:00 |  52.3°F |   11% | 6.5 km/h   | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm
2026-12-05 21:00 |  51.4°F |   17% | 5.4 km/h   | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm
2026-12-05 22:00 |  51.8°F |   19% | 15.1 km/h  | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm
2026-12-05 23:00 |  50.5°F |   38% | 10.7 km/h  | 0.0 mm  | 0.0 mm  | 0.0 mm  | 0.0 cm

================ WetterPlan Summary ================
City: Edwardsville (38.82262, -89.949356)
Timezone: America/Chicago
Forecast Time: 2026-12-05 15:00
Temperature: 55.4°F
Precipitation Prob: 0%
Total Precipitation: 0.0 mm
Rain: 0.0 mm | Showers: 0.0 mm | Snowfall: 0.0 cm
Wind Speed: 7.6 km/h
Recommended Activities: Visit a zoo, Go hiking, Take nature photographs
Clothing Suggestion: Wear a jacket or hoodie.
====================================================

Results saved to ForUser.json:

json example output:
{
  "city": "Edwardsville",
  "latitude": 38.82262,
  "longitude": -89.949356,
  "timezone": "America/Chicago",
  "unit": "F",
  "current_summary": {
    "time": "2026-12-05T15:00",
    "temperature": 55.4,
    "precipitation_probability": 0,
    "precipitation": "0.0 mm",
    "rain": "0.0 mm",
    "showers": "0.0 mm",
    "snowfall": "0.0 cm",
    "wind_speed": 7.6
  },
  "recommendations": {
    "activities": [
      "Visit a zoo",
      "Go hiking",
      "Take nature photographs"
    ],
    "clothing": "Wear a jacket or hoodie."
  },
  "hourly_forecast": [
    {
      "time": "2026-12-05T15:00",
      "temperature": 55.4,
      "unit": "\u00b0F",
      "precipitation_probability": 0,
      "wind_speed": 7.6,
      "precipitation": "0.0 mm",
      "rain": "0.0 mm",
      "showers": "0.0 mm",
      "snowfall": "0.0 cm"
    },
    {
      "time": "2026-12-05T16:00",
      "temperature": 54.9,
      "unit": "\u00b0F",
      "precipitation_probability": 1,
      "wind_speed": 4.3,
      "precipitation": "0.0 mm",
      "rain": "0.0 mm",
      "showers": "0.0 mm",
      "snowfall": "0.0 cm"
    },
    {
      "time": "2026-12-05T17:00",
      "temperature": 54.1,
      "unit": "\u00b0F",
      "precipitation_probability": 1,
      "wind_speed": 7.0,
      "precipitation": "0.0 mm",
      "rain": "0.0 mm",
      "showers": "0.0 mm",
      "snowfall": "0.0 cm"
    },
    {
      "time": "2026-12-05T18:00",
      "temperature": 53.8,
      "unit": "\u00b0F",
      "precipitation_probability": 3,
      "wind_speed": 4.7,
      "precipitation": "0.0 mm",
      "rain": "0.0 mm",
      "showers": "0.0 mm",
      "snowfall": "0.0 cm"
    },
    {
      "time": "2026-12-05T19:00",
      "temperature": 52.5,
      "unit": "\u00b0F",
      "precipitation_probability": 6,
      "wind_speed": 7.6,
      "precipitation": "0.0 mm",
      "rain": "0.0 mm",
      "showers": "0.0 mm",
      "snowfall": "0.0 cm"
    },
    {
      "time": "2026-12-05T20:00",
      "temperature": 52.3,
      "unit": "\u00b0F",
      "precipitation_probability": 11,
      "wind_speed": 6.5,
      "precipitation": "0.0 mm",
      "rain": "0.0 mm",
      "showers": "0.0 mm",
      "snowfall": "0.0 cm"
    },
    {
      "time": "2026-12-05T21:00",
      "temperature": 51.4,
      "unit": "\u00b0F",
      "precipitation_probability": 17,
      "wind_speed": 5.4,
      "precipitation": "0.0 mm",
      "rain": "0.0 mm",
      "showers": "0.0 mm",
      "snowfall": "0.0 cm"
    },
    {
      "time": "2026-12-05T22:00",
      "temperature": 51.8,
      "unit": "\u00b0F",
      "precipitation_probability": 19,
      "wind_speed": 15.1,
      "precipitation": "0.0 mm",
      "rain": "0.0 mm",
      "showers": "0.0 mm",
      "snowfall": "0.0 cm"
    },
    {
      "time": "2026-12-05T23:00",
      "temperature": 50.5,
      "unit": "\u00b0F",
      "precipitation_probability": 38,
      "wind_speed": 10.7,
      "precipitation": "0.0 mm",
      "rain": "0.0 mm",
      "showers": "0.0 mm",
      "snowfall": "0.0 cm"
    }
  ]
}

Who did what:
Christopher Edward Bruce: main.py and weather_display.py
Alexander Felix Kirsten: weather_api.py
Arif Emre Güzel: recommendation.py

AI used:
Google Gemini - Christopher used for helping with weather display and main
Chatgpt - Arif Emre Güzel  used for recommendation
Google gemini pro - Alexander Felix Kirsten used for helping with weather_api

