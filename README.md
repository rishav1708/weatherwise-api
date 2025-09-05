# WeatherWise API

A comprehensive weather API built with FastAPI, providing real-time weather data, forecasts, historical data, and weather analytics with Redis caching and global coverage.

## ⚡ Features

### Core Weather Services
- **Real-time Weather Data** - Current weather conditions for any location
- **Weather Forecasts** - 7-day weather forecasts with hourly breakdown
- **Historical Weather** - Access to historical weather data
- **Weather Alerts** - Severe weather warnings and notifications
- **Air Quality Index** - Real-time air pollution data
- **UV Index** - Sun exposure safety information

### Advanced Features
- **Geographic Search** - Find weather by city, coordinates, or postal code
- **Multiple Data Sources** - Aggregated data from multiple weather services
- **Data Validation** - Comprehensive data validation and error handling
- **Rate Limiting** - Built-in API rate limiting and usage analytics
- **Caching Layer** - Redis caching for improved performance
- **API Documentation** - Interactive Swagger/OpenAPI documentation

### Analytics & Monitoring
- **Usage Analytics** - Track API usage and performance metrics
- **Health Monitoring** - Real-time API health and uptime monitoring
- **Error Tracking** - Comprehensive error logging and tracking
- **Performance Metrics** - Response time and throughput monitoring

## 🚀 Tech Stack

### Backend
- **FastAPI** - Modern, fast Python web framework
- **Python 3.11+** - Latest Python with type hints
- **Pydantic** - Data validation using Python type annotations
- **SQLAlchemy** - SQL toolkit and ORM
- **Alembic** - Database migration tool

### Caching & Storage
- **Redis** - In-memory caching and session storage
- **PostgreSQL** - Primary database for persistent data
- **MinIO** - Object storage for weather maps and images

### External APIs
- **OpenWeatherMap** - Primary weather data provider
- **WeatherAPI** - Backup weather service
- **AirVisual** - Air quality data
- **NASA APIs** - Satellite and atmospheric data

### DevOps & Monitoring
- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **Prometheus** - Metrics collection
- **Grafana** - Monitoring dashboards
- **Sentry** - Error tracking

## 🛠️ Installation

### Prerequisites
- Python 3.11+
- Redis Server
- PostgreSQL
- Docker (optional)

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/rishav1708/weatherwise-api.git
   cd weatherwise-api
   ```

2. **Create virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Setup**
   Create a `.env` file:
   ```bash
   # Database
   DATABASE_URL=postgresql://user:password@localhost:5432/weatherwise
   
   # Redis
   REDIS_URL=redis://localhost:6379/0
   
   # API Keys
   OPENWEATHERMAP_API_KEY=your_openweathermap_key
   WEATHERAPI_KEY=your_weatherapi_key
   AIRVISUAL_API_KEY=your_airvisual_key
   
   # Security
   SECRET_KEY=your-secret-key-here
   API_RATE_LIMIT=1000  # requests per hour
   
   # Monitoring
   SENTRY_DSN=your_sentry_dsn_here
   
   # Environment
   ENVIRONMENT=development
   DEBUG=True
   ```

5. **Database Setup**
   ```bash
   alembic upgrade head
   ```

6. **Start the server**
   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

### Docker Setup

```bash
# Build and run with Docker Compose
docker-compose up --build

# Or run individual services
docker run -d --name weatherwise-api -p 8000:8000 weatherwise-api
```

## 📚 API Documentation

### Base URL
- **Development:** `http://localhost:8000`
- **Production:** `https://weatherwise-api.railway.app`

### Authentication
```bash
# Get API key
POST /auth/api-key
{
  "email": "your-email@example.com",
  "name": "Your App Name"
}

# Use API key in headers
X-API-Key: your-api-key-here
```

### Weather Endpoints

#### Current Weather
```bash
GET /weather/current?location=London,UK
GET /weather/current?lat=51.5074&lon=-0.1278
```

#### Weather Forecast
```bash
GET /weather/forecast?location=New York&days=7
GET /weather/forecast/hourly?location=Tokyo&hours=24
```

#### Historical Weather
```bash
GET /weather/history?location=Paris&date=2023-01-01
GET /weather/history/range?location=Berlin&start_date=2023-01-01&end_date=2023-01-31
```

#### Weather Alerts
```bash
GET /weather/alerts?location=Miami
POST /weather/alerts/subscribe
{
  "location": "San Francisco",
  "alert_types": ["severe_weather", "temperature_extreme"],
  "notification_method": "webhook",
  "webhook_url": "https://your-app.com/webhooks/weather"
}
```

### Air Quality & UV Index
```bash
GET /air-quality/current?location=London
GET /uv-index/current?lat=40.7128&lon=-74.0060
```

### Geocoding
```bash
GET /geocode/search?query=Central Park, New York
GET /geocode/reverse?lat=40.7829&lon=-73.9654
```

## 📊 Response Format

### Standard Response
```json
{
  "success": true,
  "data": {
    "location": {
      "name": "London",
      "country": "UK",
      "coordinates": {
        "latitude": 51.5074,
        "longitude": -0.1278
      }
    },
    "current": {
      "temperature": 22.5,
      "feels_like": 24.1,
      "humidity": 65,
      "pressure": 1013.2,
      "wind_speed": 12.5,
      "wind_direction": 230,
      "visibility": 10.0,
      "uv_index": 3,
      "condition": "partly_cloudy",
      "description": "Partly cloudy with light winds"
    },
    "updated_at": "2023-11-15T14:30:00Z"
  },
  "metadata": {
    "source": "openweathermap",
    "cache_hit": true,
    "response_time_ms": 45
  }
}
```

### Error Response
```json
{
  "success": false,
  "error": {
    "code": "LOCATION_NOT_FOUND",
    "message": "The specified location could not be found",
    "details": "Please check the location spelling or try coordinates instead"
  },
  "request_id": "req_12345"
}
```

## 🔧 Configuration

### Rate Limiting
- **Free Tier:** 1,000 requests/hour
- **Pro Tier:** 10,000 requests/hour
- **Enterprise:** Custom limits

### Caching Strategy
- **Current Weather:** 10 minutes
- **Forecasts:** 1 hour
- **Historical Data:** 24 hours
- **Air Quality:** 30 minutes

### Data Sources Priority
1. Primary: OpenWeatherMap
2. Backup: WeatherAPI
3. Fallback: National Weather Services

## 📁 Project Structure

```
weatherwise-api/
├── app/
│   ├── api/                # API endpoints
│   │   ├── v1/            # API version 1
│   │   └── dependencies/   # Shared dependencies
│   ├── core/              # Core configuration
│   ├── models/            # Database models
│   ├── schemas/           # Pydantic schemas
│   ├── services/          # Business logic
│   ├── utils/             # Utility functions
│   └── main.py           # FastAPI application
├── alembic/              # Database migrations
├── tests/                # Test files
├── docker/               # Docker configurations
├── scripts/              # Utility scripts
└── docs/                 # Documentation
```

## 🧪 Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=app

# Run specific test categories
pytest tests/test_weather.py
pytest tests/test_api.py -v

# Load testing
locust -f tests/load_test.py --host=http://localhost:8000
```

## 📈 Monitoring

### Health Check
```bash
GET /health
{
  "status": "healthy",
  "version": "1.0.0",
  "uptime": 3600,
  "database": "connected",
  "redis": "connected",
  "external_apis": {
    "openweathermap": "healthy",
    "weatherapi": "healthy"
  }
}
```

### Metrics Endpoint
```bash
GET /metrics  # Prometheus metrics format
```

## 🚀 Deployment

### Railway Deployment
```bash
# Install Railway CLI
npm install -g @railway/cli

# Login and deploy
railway login
railway init
railway add postgresql
railway add redis
railway deploy
```

### Docker Deployment
```bash
# Build production image
docker build -t weatherwise-api:latest .

# Run with environment variables
docker run -d \
  --name weatherwise-api \
  -p 8000:8000 \
  --env-file .env \
  weatherwise-api:latest
```

### Environment Variables (Production)
```bash
DATABASE_URL=postgresql://prod-db-url
REDIS_URL=redis://prod-redis-url
ENVIRONMENT=production
DEBUG=False
API_RATE_LIMIT=10000
CORS_ORIGINS=["https://your-frontend.com"]
```

## 🔒 Security Features

- **API Key Authentication** - Secure API access
- **Rate Limiting** - Prevent API abuse
- **CORS Protection** - Configurable CORS policies
- **Input Validation** - Comprehensive request validation
- **Error Sanitization** - Safe error responses
- **Security Headers** - Standard security headers

## 📖 API Examples

### Python Client Example
```python
import requests

API_KEY = "your-api-key"
BASE_URL = "https://weatherwise-api.railway.app"

headers = {"X-API-Key": API_KEY}

# Get current weather
response = requests.get(
    f"{BASE_URL}/weather/current",
    params={"location": "London,UK"},
    headers=headers
)

weather_data = response.json()
print(f"Temperature: {weather_data['data']['current']['temperature']}°C")
```

### JavaScript Client Example
```javascript
const API_KEY = 'your-api-key';
const BASE_URL = 'https://weatherwise-api.railway.app';

async function getCurrentWeather(location) {
  const response = await fetch(
    `${BASE_URL}/weather/current?location=${location}`,
    {
      headers: {
        'X-API-Key': API_KEY
      }
    }
  );
  
  const data = await response.json();
  return data.data.current;
}

// Usage
getCurrentWeather('Tokyo,JP').then(weather => {
  console.log(`Temperature: ${weather.temperature}°C`);
});
```

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- OpenWeatherMap for weather data
- FastAPI community
- Redis team for caching solutions

---

**Live API:** [https://weatherwise-api.railway.app](https://weatherwise-api.railway.app)  
**Documentation:** [https://weatherwise-api.railway.app/docs](https://weatherwise-api.railway.app/docs)  
**GitHub:** [https://github.com/rishav1708/weatherwise-api](https://github.com/rishav1708/weatherwise-api)

Built with ⚡ FastAPI and ❤️ for developers
