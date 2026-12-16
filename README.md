# 🌦️ Weather Dashboard – API Integration

A modern Weather Dashboard application built using **React, TypeScript, Tailwind CSS, and Python FastAPI**. This project integrates a public weather API to retrieve and display real-time weather information for different cities.

The application demonstrates REST API integration, secure API key management, error handling, retry mechanisms, and automated testing with AI assistance.

## 📌 Project Overview

| Details | Description |
|---|---|
| Project Name | Weather Dashboard |
| Task Number | Task 21 – API Integration |
| Domain | Full Stack Development |
| Frontend | React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Python FastAPI |
| External API | OpenWeatherMap |
| Testing | Pytest, React Testing Library |
| AI Assistance | ChatGPT |

## ✨ Features

- 🔍 Search weather information by city name.
- 🌡️ Display current temperature in Celsius.
- 💧 Display humidity percentage.
- 💨 Display wind speed.
- ☁️ Display weather conditions.
- 🌤️ Display weather icons.
- ⏳ Show loading indicators while fetching data.
- ❌ Display messages for invalid city names.
- ⚠️ Handle API and network errors.
- 🔄 Provide retry functionality.
- 🔐 Secure API key management using environment variables.
- 🚀 Implement bounded retries with exponential backoff.

## 🛠️ Technology Stack

**Frontend**
- React
- TypeScript
- Tailwind CSS
- React Testing Library

**Backend**
- Python
- FastAPI
- HTTPX
- Pydantic

**Testing**
- Pytest
- Pytest-Asyncio
- Mock API responses

**API Integration**
- OpenWeatherMap Weather API

## 🌐 API Provider

This project uses the [OpenWeatherMap API](https://openweathermap.org/api) to retrieve current weather information.

The backend uses weather data such as:

- Temperature
- Humidity
- Wind speed
- Weather description
- Weather icon

The application can use the Geocoding API to convert a city name into geographical coordinates and then retrieve weather information using latitude and longitude.

**API Documentation:** https://openweathermap.org/api

**API Key Registration:** https://home.openweathermap.org/users/sign_up

**Free-tier information:** OpenWeatherMap offers free access to selected APIs with usage limits. Check the current subscription requirements and limits before using the service. API key activation may take some time after registration.

## 📁 Project Structure

```text
Task_21_API_Integration/
│
├── README.md
│
├── frontend/
│   └── src/
│       ├── App.tsx
│       └── components/
│           ├── WeatherCard.tsx
│           ├── SearchBar.tsx
│           └── LoadingState.tsx
│
├── backend/
│   ├── main.py
│   ├── weather_service.py
│   └── config.py
│
├── tests/
│   ├── test_weather_service.py
│   └── test_api.py
│
├── docs/
│   ├── api_integration.md
│   ├── error_handling.md
│   ├── retry_strategy.md
│   └── test_results.md
│
├── .env.example
├── .gitignore
├── requirements.txt
├── learning_notes.md
└── ai_usage.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

Navigate to the project folder:

```bash
cd Task_21_API_Integration
```

### 2. Backend Setup

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the project root using `.env.example` as a template.

Example:

```env
OPENWEATHER_API_KEY=your_api_key_here
OPENWEATHER_BASE_URL=https://api.openweathermap.org/data/2.5
```

Replace the placeholder with your own API key.

**Security Note:** Never upload your `.env` file or expose API credentials in frontend code or GitHub.

### 4. Run the Backend

```bash
uvicorn backend.main:app --reload
```

Backend URL:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 5. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the React application:

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 🔄 Application Workflow

1. User enters a city name.
2. React sends a request to the FastAPI backend.
3. FastAPI validates the city input.
4. Backend retrieves the API key from environment variables.
5. Backend calls the OpenWeatherMap API.
6. Weather information is validated and processed.
7. Backend returns structured JSON data.
8. React displays the weather information.
9. If an error occurs, an appropriate message and retry option are displayed.

## ⚠️ Error Handling

The application handles different types of API failures.

| Error | Handling |
|---|---|
| Invalid city | Display city not found |
| Network failure | Display connection error |
| Timeout | Handle request timeout |
| HTTP 401 | Report invalid or inactive API key |
| HTTP 403 | Report access denied |
| HTTP 429 | Handle rate limiting |
| HTTP 500 | Display server error |
| Invalid JSON | Handle invalid API response |

## 🔁 Retry Strategy

The backend implements a bounded retry mechanism for temporary failures.

**Retry strategy:**
- Use exponential backoff.
- Set a maximum retry count.
- Retry temporary network failures.
- Retry eligible server errors.
- Respect the `Retry-After` header for rate limits.
- Avoid retrying invalid city requests.
- Do not retry authentication failures (401 and 403).
- Prevent unnecessary duplicate requests.

Example exponential backoff:

```text
Attempt 1 → Immediate request
Attempt 2 → Wait 1 second
Attempt 3 → Wait 2 seconds
Attempt 4 → Wait 4 seconds
```

The actual retry count and delay are controlled by the backend configuration.

## 🧪 Testing

Testing is performed using Pytest and React Testing Library.

**Backend Testing**

- Successful weather API response.
- Invalid city name.
- Network connection failure.
- Request timeout.
- Rate limit response.
- Authentication errors.
- Invalid API response.
- Retry mechanism.
- Maximum retry limit.

**Frontend Testing**

- Search functionality.
- Weather information display.
- Loading indicator.
- Error message display.
- Retry button functionality.

Run backend tests:

```bash
pytest -v
```

Run frontend tests:

```bash
cd frontend
npm test
```

API responses are mocked during automated tests to avoid unnecessary external API calls.

## 🔐 Security Practices

- API keys are stored in backend environment variables.
- Frontend never receives the API key.
- `.env` is included in `.gitignore`.
- `.env.example` contains placeholder values only.
- Input validation is performed on the backend.
- API errors are handled without exposing sensitive information.
- External API requests use timeout protection.

## 📚 What I Learned

Through this project, I learned:

1. How to integrate third-party REST APIs.
2. How React communicates with a FastAPI backend.
3. How to manage API keys securely using environment variables.
4. How to process JSON API responses.
5. How to handle network failures and HTTP errors.
6. How to implement exponential backoff and bounded retries.
7. How to write automated tests using Pytest.
8. How to test React components using React Testing Library.
9. How AI assistance can improve development and debugging.

## 🤖 AI Usage Disclosure

AI assistance was used during the development of this project.

**AI tool used:** ChatGPT

AI assistance helped with:

- Understanding API documentation.
- Designing the application architecture.
- Generating code suggestions.
- Implementing API error handling.
- Developing retry strategies.
- Creating test cases.
- Debugging and improving code.
- Preparing technical documentation.

All generated code and suggestions should be reviewed, tested, and understood before submission.

## 🎯 Project Outcome

The Weather Dashboard demonstrates practical knowledge of full-stack application development and third-party API integration.

It combines a React frontend with a Python FastAPI backend to retrieve and display weather information securely while handling API failures through structured error handling and retry mechanisms.

**Task Status:** Complete after implementation and successful verification of all required tests.

---

⭐ **If you find this project useful, consider giving the repository a star!**
