# 🚨 RoadSoS - AI-Powered Emergency Response Platform

A production-ready, cross-platform emergency response platform for road accidents with intelligent location-based service discovery, AI-powered assistance, and offline support.

## 🎯 Quick Overview

**RoadSoS** helps accident victims and bystanders instantly:
- 📍 Find nearest hospitals, ambulances, police, and rescue services
- 🚨 Trigger instant SOS alerts to emergency contacts
- 🤖 Get AI-powered guidance and first-aid instructions
- 📡 Work offline with cached data and SMS fallback
- 🌍 Access services globally across different regions

---

## 🏗️ Project Structure

```
RoadSoS/
├── backend/                    # Node.js Express API Server
│   ├── src/
│   │   ├── routes/            # API endpoints
│   │   ├── controllers/       # Business logic
│   │   ├── models/            # Database schemas
│   │   ├── middleware/        # Auth, validation, error handling
│   │   ├── services/          # External integrations
│   │   ├── utils/             # Helpers and utilities
│   │   ├── config/            # Configuration files
│   │   └── app.js             # Express app setup
│   ├── tests/                 # Test suites
│   ├── package.json
│   ├── .env.example
│   └── Dockerfile
│
├── frontend/
│   ├── web/                   # React Web Application (PWA)
│   │   ├── src/
│   │   │   ├── components/    # Reusable components
│   │   │   ├── pages/         # Page components
│   │   │   ├── hooks/         # Custom React hooks
│   │   │   ├── services/      # API client
│   │   │   ├── utils/         # Utilities
│   │   │   ├── offline/       # Offline storage & sync
│   │   │   ├── App.jsx
│   │   │   └── index.jsx
│   │   ├── public/            # Static assets
│   │   ├── package.json
│   │   └── Dockerfile
│   │
│   └── mobile/                # React Native App (iOS/Android)
│       ├── src/
│       │   ├── screens/
│       │   ├── components/
│       │   ├── services/
│       │   ├── navigation/
│       │   └── App.tsx
│       └── app.json
│
├── docker-compose.yml         # Multi-container setup
├── ARCHITECTURE.md            # Detailed architecture docs
├── API_DOCUMENTATION.md       # API endpoints reference
├── DEPLOYMENT.md              # Deployment guide
├── CONTRIBUTING.md            # Development guidelines
└── .gitignore
```

---

## ⚡ Quick Start

### Prerequisites
- Node.js 18+
- Docker & Docker Compose
- Git

### 1. Clone Repository
```bash
git clone https://github.com/Vid1708/RoadSoS.git
cd RoadSoS
```

### 2. Environment Setup
```bash
cp backend/.env.example backend/.env
cp frontend/web/.env.example frontend/web/.env
```

### 3. Configure Environment Variables

**backend/.env:**
```
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://mongo:27017/roadsos
REDIS_URL=redis://redis:6379
JWT_SECRET=your_jwt_secret_key_here

# Google APIs
GOOGLE_PLACES_API_KEY=your_google_places_api_key
GOOGLE_MAPS_API_KEY=your_google_maps_api_key

# Firebase
FIREBASE_API_KEY=your_firebase_api_key
FIREBASE_PROJECT_ID=your_firebase_project_id

# OpenAI
OPENAI_API_KEY=your_openai_api_key

# Twilio (SMS Fallback)
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1234567890
```

**frontend/web/.env:**
```
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

### 4. Run with Docker
```bash
# Build and start all services
docker-compose up -d

# Check logs
docker-compose logs -f

# Access:
# Backend: http://localhost:5000
# Frontend: http://localhost:3000
# Kibana: http://localhost:5601
```

### 5. Alternative: Manual Setup

**Backend:**
```bash
cd backend
npm install
npm run dev
```

**Frontend:**
```bash
cd frontend/web
npm install
npm start
```

---

## 🎯 Core Features

### ✅ 1. Location-Based Emergency Discovery
- Real-time GPS integration
- Multi-service aggregation (hospitals, police, ambulances, rescue, mechanics)
- Intelligent caching with Redis
- Distance-based sorting & availability filtering
- Reputation/rating scores

### ✅ 2. One-Tap Emergency Actions
- Instant emergency contact calling
- Live location sharing with responders
- SMS fallback via Twilio
- Push notifications via Firebase
- Emergency contact management

### ✅ 3. Navigation & Mapping
- Google Maps / Mapbox integration
- Real-time route optimization
- Offline map support (cached tiles)
- Turn-by-turn guidance
- Reverse geocoding

### ✅ 4. AI Chatbot Assistant
- OpenAI GPT-4 integration
- Context-aware emergency guidance
- First-aid instructions
- Low-bandwidth response optimization
- Multilingual support ready

### ✅ 5. Offline Functionality
- IndexedDB for web caching
- SQLite for mobile
- Service Worker for PWA
- SMS-based fallback when offline
- Automatic sync when connection restored

### ✅ 6. Global Applicability
- Region-specific emergency numbers (911, 999, 112, 100)
- Modular service provider system
- Multi-language support
- Configurable country settings

---

## 🏗️ Tech Stack

### Backend
- **Framework:** Express.js (Node.js)
- **Databases:** MongoDB + PostgreSQL (with PostGIS)
- **Cache:** Redis
- **Message Queue:** RabbitMQ
- **Real-time:** Socket.io
- **Authentication:** JWT
- **AI:** OpenAI API

### Frontend
- **Framework:** React 18
- **State Management:** Zustand
- **Offline Storage:** IndexedDB (Dexie.js)
- **Maps:** Leaflet + Google Maps
- **UI:** Tailwind CSS
- **PWA:** Service Workers

### DevOps
- **Containerization:** Docker & Docker Compose
- **Databases:** MongoDB + PostgreSQL with PostGIS
- **Cache:** Redis
- **Message Queue:** RabbitMQ
- **Logging:** ELK Stack
- **Monitoring:** Prometheus + Grafana (ready)

---

## 📊 API Endpoints

### Health & Status
- `GET /api/health` - Server health status

### Emergency Services
- `GET /api/services/nearby` - Find nearest services
- `POST /api/services/search` - Advanced search
- `GET /api/services/:id` - Service details

### SOS & Alerts
- `POST /api/sos/trigger` - Trigger emergency alert
- `GET /api/sos/status/:id` - Check alert status
- `POST /api/sos/contact` - Add emergency contact
- `GET /api/sos/history` - SOS history

### AI Chatbot
- `POST /api/chat/message` - Send message to AI
- `GET /api/chat/faq` - Frequently asked questions

### Mapping & Navigation
- `GET /api/maps/directions` - Get directions
- `GET /api/maps/geocode` - Reverse geocoding

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/refresh` - Refresh token

### User Management
- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update profile
- `GET /api/user/contacts` - Get emergency contacts

For detailed API documentation, see [API_DOCUMENTATION.md](./API_DOCUMENTATION.md)

---

## 🧪 Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend/web
npm test

# Coverage report
npm run test:coverage
```

---

## 📈 Performance Optimizations

- **Caching:** Redis for hot data, IndexedDB for client-side
- **API Rate Limiting:** 1000 req/min per IP
- **Response Compression:** gzip enabled
- **Lazy Loading:** Components and maps on demand
- **Service Worker:** PWA for instant loading
- **Database Indexing:** Geo-spatial indexes for location queries
- **Query Optimization:** Connection pooling, query batching

---

## 🔒 Security Features

✅ JWT-based authentication
✅ Rate limiting & DDoS protection
✅ HTTPS/TLS enforced in production
✅ Environment variable encryption
✅ Input validation & sanitization
✅ CORS properly configured
✅ API key rotation support
✅ Helmet.js middleware for security headers
✅ SQL injection prevention (parameterized queries)
✅ XSS protection via CSP headers
✅ CSRF token validation

---

## 📱 Platform Support

- ✅ Web (React + PWA)
- ✅ iOS (React Native)
- ✅ Android (React Native)
- ✅ Offline-first design
- ✅ Mobile-optimized UI

---

## 🌍 Regional Configuration

Supported regions (expandable):
- 🇮🇳 India (911, 1938-AMBULANCE)
- 🇺🇸 USA (911)
- 🇬🇧 UK (999)
- 🇪🇺 EU (112)
- 🇦🇺 Australia (000)

Edit `backend/src/config/regions.js` to add more regions.

---

## 🚀 Deployment

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed instructions:
- **AWS** (EC2, ECS, RDS)
- **Google Cloud** (App Engine, Firestore)
- **Azure** (App Service, Cosmos DB)
- **Docker & Kubernetes**
- **CI/CD Pipeline** (GitHub Actions)

---

## 📚 Documentation

- [System Architecture](./ARCHITECTURE.md) - Detailed system design
- [API Documentation](./API_DOCUMENTATION.md) - All endpoints reference
- [Deployment Guide](./DEPLOYMENT.md) - Production setup
- [Contributing Guidelines](./CONTRIBUTING.md) - Development guide
- [Roadmap](./TODO.md) - Future features

---

## 🤝 Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

```bash
# Create feature branch
git checkout -b feature/your-feature

# Make changes and commit
git commit -am 'Add new feature'

# Push and create PR
git push origin feature/your-feature
```

---

## 📄 License

MIT License - See LICENSE file

---

## 📞 Support

For issues and questions:
- **GitHub Issues:** https://github.com/Vid1708/RoadSoS/issues
- **Email:** support@roadsos.dev
- **Documentation:** https://roadsos-docs.dev

---

## 🛣️ Roadmap

- [ ] Machine learning accident detection
- [ ] Voice activation triggers ("Help! Accident!")
- [ ] Real-time traffic integration
- [ ] Crowd-sourced incident reporting
- [ ] Integration with official emergency dispatch systems
- [ ] Advanced analytics dashboard for responders
- [ ] Multi-language chatbot (15+ languages)
- [ ] Wearable device integration (smartwatches)
- [ ] Live video streaming to responders
- [ ] Drone detection for rescue coordination

---

**Built with ❤️ for emergency response | Made with 🚀 for production**

*RoadSoS - Saving lives, one alert at a time.*
