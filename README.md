# 🌤️ Weather App

A simple and elegant weather application built with **React**, **Vite**, and **OpenWeatherMap API**. Search for any city and get real-time temperature, weather condition, humidity, and wind speed.

---

## 🔧 Features

- 🔍 Search weather by city name
- 🌡️ Real-time temperature and weather icon
- 💧 Humidity and wind speed
- 📱 Responsive UI
- ☁️ Weather icons based on current condition

---

## 🚀 Tech Stack

- **React**
- **Vite**
- **JavaScript (ES6+)**
- **OpenWeatherMap API**
- **CSS**

---

## 🌐 API Reference

This app uses the [OpenWeatherMap API](https://openweathermap.org/current) to fetch real-time weather data.

> 🔐 **Note:** You’ll need an API key from [https://openweathermap.org/api](https://openweathermap.org/api)

---

## 📁 Project Structure

WEATHER_APP/
├── public/
├── src/
│ ├── assets/ # Weather icons
│ │ ├── clear.png
│ │ ├── cloud.png
│ │ ├── drizzle.png
│ │ ├── humidity.png
│ │ ├── rain.png
│ │ ├── search.png
│ │ ├── snow.png
│ │ └── wind.png
│ ├── components/
│ │ ├── Weather.jsx # Weather component logic
│ │ └── Weather.css # Weather component styles
│ ├── App.jsx # Main app component
│ ├── index.css # Global styles
│ └── main.jsx # Entry point
├── .env # API Key (not committed)
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
└── README.md


---

## 🌐 OpenWeatherMap API

This app uses the [OpenWeatherMap Current Weather API](https://openweathermap.org/current).

### 🔐 Environment Setup

Create a `.env` file in the root with your API key:

```env
VITE_APP_ID=your_api_key_here
⚠️ Never commit your .env file!

---

##🙋‍♀️ Author
Made with 💙 by Anindita Panigrahi

