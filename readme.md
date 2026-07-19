# Weather Data ETL Pipeline

## Project Overview

This project demonstrates the development of a simple **ETL (Extract, Transform, Load) pipeline** using Python. The pipeline collects current weather data for ten major African cities from a weather API, transforms the raw data into a clean and structured dataset, saves the processed data as a CSV file, and performs basic exploratory analysis through visualizations.

The project focuses on comparing:

* Temperature across cities
* Humidity levels across cities
* The frequency of different weather conditions

The final dataset contains weather information for **10 cities**.

---

## Data Source

The data was extracted from the **OpenWeatherMap API** using Python's `requests` library.

The cities included in the analysis are:

* Lagos
* Accra
* Kigali
* Johannesburg
* Nairobi
* Cairo
* Casablanca
* Port Louis
* Gaborone
* Tunisia

The following weather attributes were collected:

| Column      | Description                          |
| ----------- | ------------------------------------ |
| City        | Name of the city                     |
| Temperature | Current temperature in °C            |
| Humidity    | Current humidity percentage          |
| Condition   | Current weather description          |
| Wind_Speed  | Wind speed in metres per second      |
| Date_Time   | Date and time the data was collected |

The API returned the weather data in JSON format, which was then converted into a structured Pandas DataFrame.

---

## ETL Process

### 1. Extract

Weather data was extracted from the OpenWeatherMap API using the `requests` library.

For each city, the API request retrieved:

* City name
* Temperature
* Humidity
* Weather condition
* Wind speed
* Date and time of observation

The data was collected using a Python function called `get_weather_data()`.

The API was configured to return temperature values in **Celsius** using metric units.

---

### 2. Transform

After extracting the data, several transformation steps were performed:

1. The weather records were stored in a list.
2. The list of records was converted into a Pandas DataFrame.
3. The `Date and Time` column was converted to a proper datetime format.
4. Column names were simplified and standardized:

   * `City Name` → `City`
   * `Temperature (°C)` → `Temperature`
   * `Humidity (%)` → `Humidity`
   * `Weather Condition` → `Condition`
   * `Wind Speed (m/s)` → `Wind_Speed`
   * `Date and Time` → `Date_Time`
5. The dataset was sorted by temperature and humidity for analysis.
6. Weather conditions were counted using frequency analysis.

---

### 3. Load

The cleaned dataset was saved as:

```text
cleaned_weather_data.csv
```

The processed dataset can then be used for:

* Further analysis
* Data visualization
* Reporting
* Dashboard development
* Future data pipeline automation

---

## Tools Used

| Tool/Technology    | Purpose                                     |
| ------------------ | ------------------------------------------- |
| Python             | Main programming language                   |
| Requests           | Extracting data from the weather API        |
| Pandas             | Data cleaning, transformation, and analysis |
| Matplotlib         | Creating visualizations                     |
| OpenWeatherMap API | Source of weather data                      |
| Jupyter Notebook   | Development and documentation environment   |
| CSV                | Storage format for the cleaned dataset      |

---

## Steps Taken

### Step 1: Install and Import Required Libraries

The `requests`, `pandas`, `datetime`, and `matplotlib` libraries were used throughout the project.

### Step 2: Connect to the Weather API

An API key and API endpoint were configured to retrieve weather data.

### Step 3: Create a Data Extraction Function

The `get_weather_data()` function was created to:

* Send a request to the API
* Check whether the request was successful
* Extract the required weather fields
* Return the data in dictionary format

### Step 4: Extract Data for Multiple Cities

A list of ten African cities was created. The extraction function was applied to each city, and the successful results were stored in a list.

### Step 5: Create a DataFrame

The extracted weather records were converted into a Pandas DataFrame for easier analysis and transformation.

### Step 6: Clean and Transform the Data

The date and time column was converted to datetime format, and the column names were standardized.

### Step 7: Save the Cleaned Dataset

The transformed data was exported to a CSV file named:

```text
cleaned_weather_data.csv
```

### Step 8: Perform Exploratory Analysis

Three visualizations were created:

1. Temperature comparison across cities
2. Humidity comparison across cities
3. Frequency of weather conditions

---
## 🔍 Key Findings

### Temperature

* **Tunisia** recorded the highest temperature at approximately **42.6°C**.
* **Cairo** followed with a temperature of approximately **36.9°C**.
* **Johannesburg** recorded the lowest temperature at approximately **18.5°C**.
* This represents a temperature difference of approximately **24.1°C** between the hottest and coolest locations.

### Humidity

* **Lagos** had the highest humidity level at approximately **82%**.
* **Accra** recorded approximately **77% humidity**, while **Casablanca** recorded approximately **73%**.
* **Tunisia** had the lowest humidity level at approximately **11%**.
* The results show significant variation in humidity levels across the locations.

### Temperature and Humidity Relationship

* **Tunisia** recorded the highest temperature at approximately **42.6°C** and the lowest humidity at **11%**.
* In contrast, **Lagos** recorded a temperature of approximately **26.7°C** and the highest humidity level at **82%**.
* This suggests that some of the hottest locations in the dataset tended to have lower humidity levels.

### Weather Conditions

The most frequent weather conditions in the dataset were:

* **Clear sky** – 3 cities (30%)
* **Broken clouds** – 3 cities (30%)
* **Few clouds** – 3 cities (30%)
* **Overcast clouds** – 1 city (10%)

### Wind Speed

* **Johannesburg** recorded the highest wind speed at approximately **4.3 m/s**.
* **Accra** followed with a wind speed of approximately **3.6 m/s**.
* **Cairo** recorded the lowest wind speed at approximately **1.5 m/s**.

This indicates that cloudy and partly cloudy conditions were common across the locations included in the analysis.


---

## Conclusion

This project demonstrates a complete basic ETL workflow:

**Extract → Transform → Load → Analyze → Visualize**

Weather data was extracted from an external API, cleaned and transformed using Pandas, saved as a CSV file, and analyzed using visualizations. The project provides a practical example of how data analysts can automate the collection and preparation of data from APIs for analysis and reporting.
