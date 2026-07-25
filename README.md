# OpenWeather ETL Pipeline

## Project Overview
This project is an automated ETL (Extract, Transform, Load) pipeline built to extract, clean, and store real-time weather data for multiple African cities.

## Data Source
Real-time weather data was retrieved using the [OpenWeather API](https://openweathermap.org/api).

## Tools Used
* Python  (Requests, Pandas, Matplotlib)
* Jupyter Notebook 
* OpenWeather API

## ETL Process & Steps Taken
1. **Extract**: Connected to the OpenWeather API using the `requests` library to pull raw JSON data for Nairobi, Lagos, and Cape Town.
2. **Transform**: Used `pandas` to structure the JSON into a clean DataFrame. Dropped unnecessary columns and converted Unix timestamps into readable Date/Time formats.
3. **Load**: Exported the cleaned DataFrame to a CSV file (`weather_dataset.csv`) for storage and future analysis.

## Key Findings
* **Temperature**: Lagos recorded the highest temperature at 27.22°C, followed by Nairobi (20.99°C), and Cape Town (15.47°C).
* **Humidity**: Cape Town experienced the highest humidity at 79%, closely followed by Lagos (74%). Nairobi had the lowest (52%).
* **Conditions**: Nairobi and Lagos both reported broken clouds, while Cape Town had clear skies.