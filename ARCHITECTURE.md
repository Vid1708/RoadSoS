# 🏗️ RoadSoS System Architecture

## Overview

RoadSoS is built on a **microservices-ready, event-driven architecture** optimized for:
- Low-latency emergency response (< 200ms)
- High availability and reliability (99.95% uptime SLA)
- Offline-first capability with zero data loss
- Global scalability across regions
- Real-time data synchronization

---

## 1. High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           CLIENT LAYER                                          │
│  ┌──────────────────────────────────────────────┐  ┌─────────────────────────┐ │
│  │  Web Client (PWA)              │  Mobile Client (RN)       │ │
│  │  • React.js                    │  • React Native           │ │
│  │  • Service Worker              │  • Native Bridge          │ │
│  │  • IndexedDB Cache             │  • SQLite Cache           │ │
│  │  • Offline Mode                │  • Device Sensors         │ │
│  └──────────────────────────────────────────────┘  └─────────────────────────┘ │
│               │                                 │                                 │
└───────────────┼─────────────────────────────────┼─────────────────────────────────┘
                │                                 │
    ┌───────────────────────────────────────────────────────┐
    │        NETWORK LAYER                                  │
    │  • HTTPS/TLS                                          │
    │  • Request Compression                                │
    │  • Socket.io (Real-time)                              │
    └───────────────────────────────┬───────────────────────┘
                                    │
        ┌───────────────────────────────────────────────────────────────┐
        │        API GATEWAY & LOAD BALANCER                            │
        │  • Request routing & rate limiting                            │
        │  • JWT validation & CORS                                      │
        │  • Request/Response logging                                   │
        │  • Metrics collection                                         │
        └───────────────────────────────┬──────────────────────────────┘
                                        │
        ┌───────────────────────────────────────────────────────────────┐
        │        BACKEND SERVICES (Express.js)                          │
        │  ┌───────────┐  ┌────────┐  ┌───────────────────────┐       │
        │  │ Emergency │  │  Auth  │  │ Location Service &    │       │
        │  │ Service   │  │        │  │ Mapping               │       │
        │  │ Manager   │  └────────┘  │ • Geo Caching        │       │
        │  │           │              │ • Route Planning      │       │
        │  │ • SOS     │  ┌────────┐  └───────────────────────┘       │
        │  │ • Alert   │  │ Chat   │                                  │
        │  │ • Notify  │  │ API    │  ┌───────────────────────┐       │
        │  │           │  │        │  │ Data Aggregation      │       │
        │  └───────────┘  └────────┘  │ • Service Discovery   │       │
        │                              └───────────────────────┘       │
        └───────────────────────────────┬──────────────────────────────┘
                                        │
        ┌───────────────────────────────────────────────────────────────┐
        │  CACHE LAYER (Redis)                                          │
        │  • Service directory cache (TTL: 5min)                         │
        │  • User session cache (TTL: 24h)                              │
        │  • API response cache (TTL: 7d)                               │
        │  • Real-time location tracking                                │
        └───────────────────────────────┬──────────────────────────────┘
                                        │
    ┌───────────────────────────────────────────────────────────────────┐
    │        DATABASE LAYER                                             │
    │  ┌────────────────────────────────────────────────────────────┐  │
    │  │  MongoDB                                                   │  │
    │  │  • User profiles & emergency contacts                      │  │
    │  │  • SOS history & logs                                      │  │
    │  │  • Chat history (TTL-indexed)                              │  │
    │  └────────────────────────────────────────────────────────────┘  │
    │  ┌────────────────────────────────────────────────────────────┐  │
    │  │  PostgreSQL (with PostGIS)                                 │  │
    │  │  • Services (hospitals, police, ambulances, etc)           │  │
    │  │  • Geographic data & Geo-spatial indexes                   │  │
    │  │  • Audit logs & transactions                               │  │
    │  └────────────────────────────────────────────────────────────┘  │
    └─────────────────────────────────────────────────────────────────┘
                                        │
    ┌───────────────────────────────────────────────────────────────────┐
    │  ASYNC PROCESSING & MESSAGING                                     │
    │  • RabbitMQ Message Queue (async events)                          │
    │  • Elasticsearch (full-text search & location index)              │
    └─────────────────────────────────────────────────────────────────┘
                                        │
    ┌───────────────────────────────────────────────────────────────────┐
    │  EXTERNAL INTEGRATIONS                                            │
    │  • Google APIs (Places, Maps)                                     │
    │  • OpenStreetMap / Mapbox                                         │
    │  • Firebase (push notifications)                                  │
    │  • Twilio (SMS fallback)                                          │
    │  • OpenAI (chatbot)                                               │
    └────────────────────────────────────────────────────────────────── ┘
```

---

## 2. Service Architecture

### 2.1 Emergency Service Manager

**Responsibilities:**
- Locate nearest emergency services using geo-spatial queries
- Aggregate data from multiple sources
- Calculate distances and ETAs
- Filter by availability and ratings
- Handle SOS alerts and emergency contacts

**Data Flow:**
```
User Location (GPS)
    ↓
Find Nearby Services (Geo Query)
    ├→ Check Redis Cache
    ├→ Query PostgreSQL with PostGIS
    └→ Call External APIs (Google Places, OSM)
    ↓
Aggregate & Filter Results
    • Sort by distance
    • Filter by availability
    • Score by rating & reputation
    ↓
Cache Results (Redis)
    • TTL: 5 minutes
    ↓
Return to Client
```

### 2.2 AI Chatbot Service

**Responsibilities:**
- Process user messages with NLP
- Provide emergency guidance and first-aid instructions
- Suggest nearby services based on context
- Multilingual support
- Offline FAQ fallback

**Inference Flow:**
```
User Message
    ↓
Preprocessing
    • Tokenization
    • Intent detection
    • Entity extraction
    ↓
┌─ Check Local FAQ DB (Offline Mode)
├─ Call OpenAI API (Online Mode)
│   • System Prompt: Emergency context
│   • User Context: Location, nearby services
│   • Emergency Type: Injury, accident, etc
    ↓
Generate Response
    • Add action suggestions
    • Include nearby service buttons
    • Cache similar responses
    ↓
Return Response
```

### 2.3 Mapping & Navigation Service

**Multi-Provider Strategy:**
```
Mapping Request
    ├→ Primary: Google Maps (best coverage)
    ├→ Fallback: Mapbox (if primary fails)
    └→ Last Resort: OpenStreetMap (free, open-source)
         ↓
    Response Caching (Redis + IndexedDB)
```

**Capabilities:**
- Reverse geocoding (coordinates → address)
- Route planning with distance/time estimates
- Turn-by-turn navigation
- Offline map support (cached tiles)
- Real-time traffic integration (premium)

### 2.4 Authentication & Authorization

**JWT Flow:**
```
User Login
    ↓
Validate Credentials
    ├→ Check MongoDB database
    ├→ Verify password (bcrypt with salt)
    ↓
Generate JWT Tokens
    ├→ Access Token (15 min expiry)
    ├→ Refresh Token (7 day expiry)
    ↓
Store Securely
    ├→ Web: HttpOnly, Secure cookie
    └→ Mobile: OS Secure Keystore
    ↓
Subsequent Requests
    ├→ Include JWT in Authorization header
    ├→ Server validates signature & expiry
    ├→ Check user permissions
    └→ Return resource if allowed
```

---

## 3. Database Schema

### 3.1 MongoDB Collections

**users**
```javascript
{
  _id: ObjectId,
  email: String (unique),
  phone: String,
  passwordHash: String,
  profile: {
    firstName: String,
    lastName: String,
    avatar: String,
    bloodType: String,
    medicalHistory: [String],
    emergencyContacts: [
      {
        name: String,
        phone: String,
        relationship: String,
        priority: Number (1-3)
      }
    ]
  },
  preferences: {
    language: String,
    region: String,
    notificationSettings: Object,
    preferredProviders: [String]
  },
  createdAt: Date,
  updatedAt: Date
}
```

**sos_alerts**
```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  status: String, // 'pending', 'acknowledged', 'in_progress', 'resolved'
  location: {
    type: "Point",
    coordinates: [lng, lat]
  },
  severity: String, // 'critical', 'high', 'medium', 'low'
  description: String,
  nearbyServices: [
    {
      serviceId: ObjectId,
      type: String,
      distance: Number (meters),
      eta: Number (minutes),
      rating: Float
    }
  ],
  notifiedContacts: [
    {
      contactId: ObjectId,
      notifiedAt: Date,
      responded: Boolean
    }
  ],
  responders: [
    {
      responderId: ObjectId,
      arrivedAt: Date
    }
  ],
  createdAt: Date,
  resolvedAt: Date
}
```

**chat_history**
```javascript
{
  _id: ObjectId,
  userId: ObjectId,
  messages: [
    {
      sender: String, // 'user', 'assistant'
      content: String,
      timestamp: Date,
      intent: String,
      context: Object
    }
  ],
  context: {
    userLocation: { lat, lng },
    nearbyServices: Array,
    emergencySeverity: String
  },
  createdAt: Date,
  updatedAt: Date,
  expiresAt: Date // TTL Index: 7 days
}
```

### 3.2 PostgreSQL Tables

**services** (Geo-spatial enabled)
```sql
CREATE TABLE services (
  id SERIAL PRIMARY KEY,
  name VARCHAR(255) NOT NULL,
  type VARCHAR(50) NOT NULL,
  phone VARCHAR(20),
  address VARCHAR(255),
  city VARCHAR(100),
  region VARCHAR(100),
  location GEOGRAPHY(POINT, 4326) NOT NULL,
  rating FLOAT DEFAULT 0,
  availability BOOLEAN DEFAULT true,
  website VARCHAR(255),
  hours_open VARCHAR(100),
  emergency_24h BOOLEAN DEFAULT false,
  capacity_beds INT,
  equipment JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_services_location ON services USING GIST (location);
CREATE INDEX idx_services_type ON services(type);
CREATE INDEX idx_services_region ON services(region);
CREATE INDEX idx_services_availability ON services(availability);
```

**audit_logs**
```sql
CREATE TABLE audit_logs (
  id SERIAL PRIMARY KEY,
  user_id UUID,
  action VARCHAR(100),
  resource_type VARCHAR(50),
  resource_id VARCHAR(100),
  details JSONB,
  ip_address INET,
  user_agent TEXT,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_timestamp ON audit_logs(timestamp);
```

---

## 4. Caching Strategy

### 4.1 Redis Cache Layers

**Layer 1: Service Directory**
```
Key: services:nearby:{lat}:{lng}:{radius}
TTL: 5 minutes
Value: [{ id, name, type, distance, rating }]
```

**Layer 2: User Session**
```
Key: session:{userId}
TTL: 24 hours
Value: { token, preferences, emergencyContacts }

Key: user:location:{userId}
TTL: 1 minute (real-time)
Value: { lat, lng, timestamp }
```

**Layer 3: API Response**
```
Key: chat:response:{messageHash}
TTL: 7 days
Value: AI chatbot response

Key: directions:{origin}:{destination}
TTL: 30 minutes
Value: Route data
```

### 4.2 Client-Side Caching

**IndexedDB (Web)**
```
Stores:
- services: Nearby services (5MB)
- maps: Offline map tiles (50MB)
- chatFAQ: FAQ & first-aid
- userProfile: Local user data
- offlineQueue: Pending requests
```

**SQLite (Mobile)**
```
Tables:
- services_cache
- map_tiles
- faq_cache
- user_data
- sync_queue
```

---

## 5. Real-Time Communication

### WebSocket Events (Socket.io)

```
CLIENT                              SERVER
  │                                   │
  ├──→ location:update ──────────────→├─→ Update user location
  │                                   │
  │←─── nearby:services ──────────────┤ Real-time service list
  │     (realtime updates)            │
  │                                   │
  ├──→ sos:trigger ───────────────────→├─→ Broadcast to responders
  │                                   │
  │←─── sos:acknowledged ──────────────┤ Confirmation
  │                                   │
  ├──→ chat:message ──────────────────→├─→ Process by AI
  │                                   │
  │←─── chat:response ─────────────────┤ AI response
  │                                   │
  ├──→ responder:arrived ─────────────→├─→ Notify user
  │                                   │
  │←─── notification:alert ────────────┤ Alert updates
```

---

## 6. Offline Architecture

### Offline Data Sync

```
┌─────────────────────────────┐
│  Online Mode                │
│  • Direct API calls         │
│  • Real-time updates        │
│  • Push notifications       │
│  • Cache frequently used    │
└─────────────────────────────┘
           ↓
      Network Lost
           ↓
┌─────────────────────────────┐
│  Offline Mode               │
│  • Use cached services      │
│  • Local FAQ responses      │
│  • Queue SOS for later      │
│  • SMS fallback available   │
└─────────────────────────────┘
           ↓
      Network Restored
           ↓
┌─────────────────────────────┐
│  Sync Mode                  │
│  • Upload queued SOS        │
│  • Sync chat history        │
│  • Refresh service data     │
│  • Back to online mode      │
└─────────────────────────────┘
```

### SMS Fallback Flow

```
User Triggers SOS
    ├─ Internet available?
    │  ├─ YES: Send via API + push notifications
    │  └─ NO: Send via SMS
    │         • User location (GPS if available)
    │         • Brief emergency message
    │         • Shortcode to respond
    ↓
Queue in Local Database
    ├─ Once online: Sync with server
    └─ Server: Send confirmation
```

---

## 7. Scaling Strategy

### Horizontal Scaling

```
┌──────────────────────────────────┐
│  Load Balancer (AWS ALB/NGINX)  │
└──────────────────┬───────────────┘
                   │
    ┌──────────┬───┴───┬──────────┐
    │          │       │          │
┌───▼──┐  ┌───▼──┐  ┌─▼────┐  ...
│API 1 │  │API 2 │  │API 3 │
│:5000 │  │:5001 │  │:5002 │
└───┬──┘  └───┬──┘  └─┬────┘
    │         │       │
    └─────┬───┴───┬───┘
          │       │
    ┌─────▼───────▼─────┐
    │  Redis Cluster    │
    │ (Shared cache)    │
    └─────┬───────┬─────┘
          │       │
    ┌─────▼───────▼─────┐
    │ Database Layer    │
    │ • MongoDB Replica │
    │ • PostgreSQL Main │
    └───────────────────┘
```

### Database Sharding by Region

- **Shard 1:** India region (MongoDB shard)
- **Shard 2:** USA region (MongoDB shard)  
- **Shard 3:** EU region (MongoDB shard)

---

## 8. Security Architecture

### Authentication Flow

```
┌─────────────────────────┐
│  User Login             │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│  Credentials Validation │
│  (HTTPS only)           │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│  Generate JWT Tokens    │
│  • Access: 15 min       │
│  • Refresh: 7 days      │
└────────────┬────────────┘
             ↓
┌─────────────────────────┐
│  Store Securely         │
│  • Web: HttpOnly cookie │
│  • Mobile: Keystore     │
└─────────────────────────┘
```

### Security Features

✅ **Authentication:** JWT with 15-min expiry
✅ **Authorization:** Role-based access control
✅ **Encryption:** TLS 1.3 in transit, AES-256 at rest
✅ **Rate Limiting:** 1000 req/min per IP
✅ **Input Validation:** Sanitization on all inputs
✅ **CORS:** Properly configured
✅ **CSRF Protection:** Token validation
✅ **Security Headers:** Helmet.js middleware
✅ **API Key Rotation:** Supported
✅ **SQL Injection Prevention:** Parameterized queries
✅ **XSS Protection:** Content Security Policy

---

## 9. Monitoring & Observability

### Logging Stack

```
Application Logs
    ├─ Request/Response logs
    ├─ Error logs
    └─ Audit logs
         ↓
Log Aggregation (ELK)
    ├─ Elasticsearch (indexing)
    └─ Kibana (visualization)
         ↓
Alerts & Dashboards
    └─ Critical errors → Slack/Email
```

### Metrics to Monitor

- **Latency:** p50, p95, p99
- **Error Rates:** By endpoint
- **Availability:** Uptime %
- **Cache Hit Ratio:** Redis performance
- **Database Queries:** Slow query logs
- **API Usage:** Requests per second
- **System Health:** CPU, memory, disk

---

## 10. Disaster Recovery

### Backup Strategy

```
Database Backups
├─ Hourly: Incremental (7 days)
├─ Daily: Full backup (30 days)
└─ Weekly: Archived (1 year)

RTO: 1 hour
RPO: 15 minutes
```

### Failover Mechanism

```
Primary Database Down
    ├─ Automatic detection
    ├─ Promote Secondary Replica
    ├─ Update connection strings
    ├─ Notify team
    └─ Serve from backup (< 5 min)
```

---

**Architecture built for reliability, scalability, and performance.** ✅
