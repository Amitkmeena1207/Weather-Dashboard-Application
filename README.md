# 🌦️ Weather Dashboard Application

## 📌 Project Overview

The Weather Dashboard Application is a responsive web application built using **HTML5, CSS3, and JavaScript**. The application fetches real-time weather data from the **OpenWeatherMap API**, displays current weather conditions and a 5-day forecast, and stores user preferences using **Local Storage**.

This project demonstrates the use of **REST APIs, Async JavaScript (async/await), JSON data handling, error handling, and responsive web design**.

---

# 🎯 Objectives

* Fetch real-time weather data from a weather API.
* Display current weather information.
* Display 5-day weather forecast.
* Implement city search functionality.
* Save user preferences using Local Storage.
* Demonstrate asynchronous JavaScript using async/await.
* Build a responsive and accessible interface.

---

# 🚀 Features

### ✅ Current Weather

* Temperature
* Humidity
* Wind Speed
* Weather Description
* Weather Icons

### ✅ 5-Day Forecast

* Daily weather predictions
* Temperature trends
* Weather conditions

### ✅ Search Functionality

* Search weather by city name
* Instant weather updates

### ✅ Local Storage

* Save last searched city
* Store user preferences
* Persist data after refresh

### ✅ Error Handling

* Invalid city detection
* API error handling
* User-friendly messages

### ✅ Responsive Design

* Mobile Friendly
* Tablet Compatible
* Desktop Optimized

---

# 🛠️ Technologies Used

| Technology         | Purpose                 |
| ------------------ | ----------------------- |
| HTML5              | Structure               |
| CSS3               | Styling                 |
| JavaScript (ES6)   | Functionality           |
| Fetch API          | API Requests            |
| Async/Await        | Asynchronous Operations |
| Local Storage      | Data Persistence        |
| OpenWeatherMap API | Weather Data            |

---

# 📂 Project Structure

```text
Weather-Dashboard/
│
├── index.html
│
├── css/
│   └── styles.css
│
├── js/
│   ├── app.js
│   ├── api.js
│   └── storage.js
│
├── screenshots/
│   ├── home-dashboard.png
│   ├── search-result.png
│   ├── forecast.png
│   └── mobile-view.png
│
└── README.md
```

---

# ⚙️ Installation & Setup

### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/weather-dashboard.git
```

### Step 2: Open Project

Open the project folder in **Visual Studio Code**.

### Step 3: Add API Key

Open:

```javascript
js/api.js
```

Replace:

```javascript
const API_KEY = "YOUR_API_KEY";
```

with your OpenWeatherMap API key.

### Step 4: Install Live Server

Install the **Live Server** extension in VS Code.

### Step 5: Run Project

Right-click:

```text
index.html
```

Select:

```text
Open with Live Server
```

---

# 🌐 API Integration

### API Provider

OpenWeatherMap

### Current Weather Endpoint

```text
https://api.openweathermap.org/data/2.5/weather
```

### Forecast Endpoint

```text
https://api.openweathermap.org/data/2.5/forecast
```

### Example Request

```text
https://api.openweathermap.org/data/2.5/weather?q=Delhi&appid=API_KEY&units=metric
```

---

# ⚡ Async JavaScript Usage

The project uses **async/await** for asynchronous API communication.

### Workflow

1. User enters city name.
2. Application sends API request.
3. Waits for server response.
4. Converts response to JSON.
5. Updates UI with weather data.
6. Handles errors using try-catch.

---

# 💾 Local Storage Implementation

Local Storage is used to:

* Save last searched city
* Save theme preferences
* Store favorite locations

Example:

```javascript
localStorage.setItem(
"defaultCity",
"Delhi"
);
```

Retrieve:

```javascript
localStorage.getItem(
"defaultCity"
);
```

---

# 🧠 Technical Details

## Architecture

### Presentation Layer

* HTML5
* CSS3

### Application Layer

* JavaScript Modules

### Data Layer

* Weather API
* Local Storage

---

## Data Structures Used

### JSON Objects

```javascript
{
  temperature: 30,
  humidity: 60
}
```

### Arrays

Used for forecast information:

```javascript
forecastData[]
```

### Local Storage

```javascript
key:value
```

---

# 🧪 Testing Evidence

| Test Case           | Expected Result    | Status |
| ------------------- | ------------------ | ------ |
| Valid City Search   | Weather displayed  | ✅      |
| Invalid City Search | Error shown        | ✅      |
| API Failure         | Error handled      | ✅      |
| Page Refresh        | Preferences loaded | ✅      |
| Mobile View         | Responsive layout  | ✅      |

---

# 📸 Screenshots

Include screenshots inside the screenshots folder:

```text
screenshots/
│
├── home-dashboard.png
├── search-result.png
├── forecast.png
├── mobile-view.png
└── dark-mode.png
```

---

# 🚀 Deployment

## GitHub Pages

1. Push project to GitHub.
2. Open Repository Settings.
3. Select Pages.
4. Choose Branch.
5. Publish Website.

## Netlify

1. Login to Netlify.
2. Drag and drop project folder.
3. Generate live URL.
4. Share deployment link.

---

# 🔮 Future Enhancements

* Weather Maps
* Air Quality Index
* Hourly Forecast
* Geolocation Support
* Dark Mode
* Multiple Language Support
* Favorite Cities Feature

---

# 🎓 Learning Outcomes

After completing this project:

* Learned REST API integration
* Mastered Async/Await
* Worked with JSON data
* Implemented Local Storage
* Improved Responsive Design skills
* Enhanced JavaScript problem-solving skills

---
