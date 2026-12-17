<div align="center">

# 🌍 TravelMate

### Plan Smarter. Explore Further. Travel Together.

**An AI-powered travel planning and group travel safety platform.**

Discover destinations, create personalized itineraries, manage travel budgets, explore routes, and stay connected with your private travel group.

<br />

![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Strict-blue?style=for-the-badge&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-Backend-black?style=for-the-badge&logo=express&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini_AI-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-Frontend-646CFF?style=for-the-badge&logo=vite&logoColor=white)

</div>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [The Problem](#-the-problem)
- [Our Solution](#-our-solution)
- [Key Features](#-key-features)
- [Private Group Travel & Safety](#-private-group-travel--safety)
- [AI Travel Assistant](#-ai-travel-assistant)
- [Technology Stack](#-technology-stack)
- [How It Works](#-how-it-works)
- [Project Architecture](#-project-architecture)
- [API Overview](#-api-overview)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Available Scripts](#-available-scripts)
- [Current Limitations](#-current-limitations)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌍 About the Project

**TravelMate** is a travel companion web application designed to simplify the complete travel planning experience.

Planning a trip often involves switching between multiple applications for destination discovery, itinerary preparation, budgeting, weather updates, navigation, and group coordination. TravelMate brings these travel-planning capabilities together in one interface.

The platform combines a curated travel discovery experience with an AI-powered assistant and a private group safety feature. Users can explore destinations, plan multi-day trips, save places, view routes, and coordinate with people travelling together.

TravelMate also includes destination-specific information and responsible tourism guidance, with a special curated heritage and artisan travel experience for Udaipur.

### 🎯 Project Vision

To build a unified travel companion that makes travelling more organized, informed, collaborative, and safety-conscious.

---

## ❗ The Problem

Travellers commonly face these challenges:

1. **Scattered travel information:** Destination research, places, routes, weather, and travel tips are spread across different platforms.
2. **Time-consuming itinerary planning:** Creating a practical day-wise schedule requires manual research and organization.
3. **Budget uncertainty:** Travellers need to estimate trip expenses and compare plans with their available budget.
4. **Group coordination difficulties:** Friends and family travelling together may lose track of one another, especially in unfamiliar places.
5. **Limited group awareness:** Travellers need a convenient way to voluntarily share their location and know when a group member moves beyond an agreed distance.
6. **Generic travel recommendations:** Travellers often need contextual guidance about local culture, food, heritage, and responsible tourism.

---

## 💡 Our Solution

TravelMate brings these needs into one platform:

| Challenge | TravelMate solution |
|---|---|
| Scattered travel research | Destination discovery and curated place information |
| Manual itinerary preparation | Multi-day itinerary generation and trip management |
| Budget uncertainty | Budget preferences and estimated activity costs |
| Finding places and routes | Interactive maps and route information |
| Group coordination | Private groups with invite-code joining |
| Group location awareness | Optional location sharing and configurable safety radius |
| Travel questions | Gemini-powered assistant with a local fallback |
| Local travel awareness | Curated heritage, food, craft, and responsible tourism guidance |

---

## ✨ Key Features

### 1. 🧭 Destination Discovery

- Explore curated travel destinations.
- Search destinations and places.
- Filter results by place type.
- Sort search results by rating.
- View destination descriptions, images, tags, and budget information.
- Explore curated places and local attractions.

### 2. 🗓️ Smart Trip & Itinerary Planning

- Create and manage personal trips.
- Add destination, trip name, dates, starting location, and traveller count.
- Select a travel budget and trip style.
- Organize activities into multiple days.
- Add activity time, type, location, duration, notes, and estimated cost.
- Validate trip dates and itinerary entries.
- Detect overlapping scheduled activities.
- Calculate estimated activity costs.
- Delete saved trips.

The application supports itinerary planning for up to 14 days through its trip validation logic.

### 3. 💰 Travel Budget Management

- Set a preferred travel budget.
- Choose Budget, Standard, or Premium trip styles.
- Add estimated costs to itinerary activities.
- View estimated activity expenses.
- Use destination budget guidance while planning.

### 4. 📍 Interactive Maps & Routes

- Explore travel locations through interactive maps.
- View destination and place information.
- Generate routes using multiple waypoints.
- Support for walking and driving route profiles.
- Display route distance and estimated duration.
- Use a geodesic distance fallback if the external routing service is unavailable.

### 5. 🌦️ Weather Information

- Retrieve current weather information for supported destinations.
- Display temperature, humidity, apparent temperature, and wind information.
- Retrieve forecast data from Open-Meteo.
- Use curated destination weather values as a fallback when the external service is unavailable.

### 6. ❤️ Saved Places & Collections

- Save interesting destinations and attractions.
- Organize saved places into collections.
- Access saved places from the authenticated account.
- Remove places from saved collections.

### 7. 👤 User Profile & Preferences

- Sign up and sign in.
- View and update profile information.
- Update display name and profile image URL.
- Set preferred travel budget.
- Select preferred trip type.
- Choose travel interests such as heritage, photography, and food.

### 8. 🤖 AI Travel Assistant

- Ask travel-related questions in English, Hindi, or Hinglish.
- Get destination suggestions and travel guidance.
- Ask about itineraries, budgeting, food, routes, packing, and local attractions.
- Use Google Gemini when an API key is configured.
- Automatically fall back to a local structured travel assistant when Gemini is unavailable.

### 9. 🔔 Notification Endpoint

The backend includes an authenticated push-subscription endpoint intended for device alert integration.

---

## 🔐 Private Group Travel & Safety

One of TravelMate's key features is its **Private Group Travel & Safety** system.

It is designed for friends, families, and small travel groups who want to coordinate their trips and voluntarily share location information.

### How Private Groups Work

**Step 1 — Create a Private Group**

- A signed-in user creates a group.
- Add a group name and travel destination.
- Configure the group's safety radius.
- TravelMate generates a unique six-character invite code.
- The creator automatically becomes the group organiser and first member.

**Step 2 — Invite Members**

- Share the invite code with trusted travel companions.
- Members enter the code to join.
- Only active groups accept new members.
- Group membership is required to access that group's safety status.

**Step 3 — Enable Location Sharing**

- Each member controls their own location sharing.
- Location sharing is disabled by default for new members.
- A member can enable sharing by submitting their coordinates.
- Shared coordinates are visible to group members when the sharing and freshness conditions are satisfied.
- Members can turn sharing off, which clears their stored coordinates and location timestamp.

**Step 4 — Monitor Group Safety**

- View group members and their sharing status.
- View available shared locations on the group safety map.
- Compare member distances against the group's configured safety radius.
- Receive an in-app safety event when a location update detects that a sharing member is outside the configured range.

**Step 5 — Send an SOS Alert**

- A group member can trigger an SOS event.
- The event is added to the group's safety event feed.
- Other group members can see the SOS message and check in.

### Private Group Feature Details

| Feature | Current implementation |
|---|---|
| Create group | Yes |
| Unique invite code | Yes, six characters |
| Join using invite code | Yes |
| Group organiser | Yes |
| Configure safety radius | Yes |
| Activate/deactivate group | Yes, organiser-controlled |
| Member list | Yes |
| Optional location sharing | Yes |
| Stop location sharing | Yes |
| Group safety map | Yes |
| Distance calculation | Yes, Haversine formula |
| Out-of-range event | Yes, evaluated on location updates |
| SOS event | Yes, in-app group event |
| Location freshness check | Yes, 10-minute threshold |

### 🛡️ Privacy & Safety Design

- Location sharing is opt-in and disabled by default.
- Group status is accessible only to authenticated group members.
- Only the group organiser can update the group's radius and active status.
- The invite code is returned to the organiser, not ordinary members.
- A member's coordinates are included in group status only when sharing is enabled and the last location update is no older than 10 minutes.
- Turning off sharing clears the member's stored coordinates.
- Coordinates are validated before being accepted by the backend.
- The safety radius is constrained to a minimum of 100 metres and a maximum of 10,000 metres.

**Important:** The current SOS implementation creates an in-app event for group members. It does not contact emergency services, dispatch responders, or guarantee emergency assistance. Location and distance alerts are coordination aids, not a replacement for official safety services.

---

## 🤖 AI Travel Assistant

TravelMate integrates Google's Gemini API through the server-side `@google/genai` SDK.

### AI Request Flow

1. The user submits a travel-related question.
2. The Express backend receives the question and conversation history.
3. If a Gemini API key is available, the backend attempts a Gemini response.
4. Destination-specific project data is included in the assistant's instructions.
5. If Gemini is unavailable or its requests fail, the local travel assistant generates a fallback response.

### Udaipur Heritage & Sustainable Tourism

TravelMate includes additional curated Udaipur travel context:

- Heritage and cultural attractions.
- Local Mewar crafts and artisan discovery.
- Curated crowd-planning estimates.
- Food and dining guidance.
- Sustainable travel practices.
- Old Udaipur Heritage & Artisan Circuit.
- Walking and heritage etiquette.

Crowd information is presented as curated planning estimates, not live visitor-count or real-time crowd data.

---

## 🧰 Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React 19 | Component-based user interface |
| TypeScript | Type-safe application development |
| Vite 8 | Development server and frontend build |
| Tailwind CSS 4 | Utility-first styling integration |
| Motion | UI animations and transitions |
| Lucide React | Icon library |
| Leaflet | Interactive maps |
| React Leaflet | React integration for Leaflet maps |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js 4 | REST API and server |
| TypeScript | Backend type safety |
| tsx | TypeScript execution |
| cookie-parser | Cookie parsing |
| dotenv | Environment variable loading |
| Node.js Crypto | Session token generation and hashing |

### AI & External Services

| Technology / Service | Purpose |
|---|---|
| Google Gemini API | AI-powered travel assistance |
| Open-Meteo | Weather and forecast data |
| Project OSRM | Walking and driving route calculation |
| OpenStreetMap ecosystem | Map data and Leaflet map presentation |

### Development Tools

- Git and GitHub
- Bun lockfile (`bun.lock`)
- npm-compatible package scripts
- TypeScript compiler

---

## ⚙️ How It Works

```mermaid
flowchart TD
    A[Traveller] --> B[React + TypeScript Frontend]
    B --> C[Express REST API]
    C --> D[Authentication & Session]
    C --> E[Trip Planning]
    C --> F[Destination Search]
    C --> G[Private Group Safety]
    C --> H[AI Travel Assistant]
    C --> I[Weather & Route Services]
    H --> J[Google Gemini API]
    H --> K[Local Assistant Fallback]
    I --> L[Open-Meteo]
    I --> M[OSRM]
    B --> N[Leaflet Maps]
```

### Private Group Safety Flow

```mermaid
flowchart TD
    A[Create Private Group] --> B[Generate Invite Code]
    B --> C[Trusted Members Join]
    C --> D[Location Sharing Disabled by Default]
    D --> E{Member Enables Sharing?}
    E -- No --> F[Location Remains Hidden]
    E -- Yes --> G[Submit Coordinates]
    G --> H[Validate Coordinates]
    H --> I[Calculate Distance]
    I --> J{Outside Safety Radius?}
    J -- No --> K[Update Member Status]
    J -- Yes --> L[Create Safety Event]
    K --> M[Group Safety Dashboard]
    L --> M
    M --> N[Member Can Send SOS Event]
```

---

## 🏗️ Project Architecture

```text
travelmate/
│
├── public/
│   ├── icon.svg
│   └── sw.js
│
├── src/
│   ├── components/
│   │   ├── group-safety-map.tsx
│   │   ├── group-safety-panel.tsx
│   │   ├── profile-settings-panel.tsx
│   │   ├── place-details-modal.tsx
│   │   ├── travel-route-map.tsx
│   │   ├── travelmate-dashboard.tsx
│   │   └── travelmate-footer.tsx
│   │
│   ├── lib/
│   │   ├── group-safety.ts
│   │   ├── travel-assistant.ts
│   │   ├── travel-data.ts
│   │   └── trip-utils.ts
│   │
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
│
├── server.ts
├── index.html
├── package.json
├── bun.lock
├── tsconfig.json
├── vite.config.ts
├── .env.example
└── README.md
```

### Important Modules

| File | Responsibility |
|---|---|
| `server.ts` | Express server, REST APIs, authentication, trips, groups, AI, weather, and routes |
| `src/App.tsx` | Main application entry component |
| `src/components/travelmate-dashboard.tsx` | Main TravelMate dashboard |
| `src/components/group-safety-panel.tsx` | Private group and safety interface |
| `src/components/group-safety-map.tsx` | Group member location map |
| `src/components/travel-route-map.tsx` | Travel route map |
| `src/components/profile-settings-panel.tsx` | Profile and travel preference settings |
| `src/lib/group-safety.ts` | Coordinate validation, distance calculation, invite code, and safety constants |
| `src/lib/trip-utils.ts` | Trip input validation, itinerary normalization, and cost calculation |
| `src/lib/travel-data.ts` | Curated destination and itinerary data |
| `src/lib/travel-assistant.ts` | Local assistant fallback and conversation history handling |

---

## 🔌 API Overview

The backend exposes the following API routes.

### Configuration & Authentication

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/config` | Application configuration and provider availability |
| GET | `/api/auth` | Get current authenticated user |
| POST | `/api/auth` | Sign up, sign in, logout, or request password reset response |
| GET | `/api/profile` | Get user profile |
| PATCH | `/api/profile` | Update profile and travel preferences |

### Trips & Saved Places

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/trips` | List authenticated user's trips |
| POST | `/api/trips` | Create a trip |
| DELETE | `/api/trips/:tripId` | Delete a trip |
| GET | `/api/saved` | List saved places |
| POST | `/api/saved` | Save a place |
| DELETE | `/api/saved` | Remove a saved place |

### Discovery, Weather & Routes

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/search` | Search destinations and places |
| GET | `/api/weather` | Get destination weather |
| GET | `/api/route` | Calculate walking or driving route |

### Private Groups & Safety

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/groups` | List groups for the current user |
| POST | `/api/groups` | Create a group |
| PATCH | `/api/groups` | Update organiser-controlled group settings |
| POST | `/api/groups/join` | Join an active group using an invite code |
| GET | `/api/groups/:groupId/status` | Get group status, visible member locations, and events |
| PUT | `/api/groups/:groupId/location` | Enable/update member location sharing |
| DELETE | `/api/groups/:groupId/location` | Disable location sharing and clear coordinates |
| POST | `/api/groups/:groupId/sos` | Create an in-app SOS event |

### AI, Notifications & Health

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/assistant` | Ask the AI/local travel assistant |
| POST | `/api/push/subscribe` | Push-subscription endpoint |
| GET | `/api/health` | Server health and uptime |

---

## 🚀 Getting Started

### Prerequisites

Install the following:

- Node.js (modern LTS version recommended)
- npm
- Git
- A Google Gemini API key (optional, for Gemini-powered responses)

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd travelmate
```

Replace `<YOUR_REPOSITORY_URL>` with your repository URL.

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_gemini_api_key
APP_URL=http://localhost:3000
```

The Gemini key is optional. Without it, TravelMate uses its local assistant fallback.

### 4. Start the Development Server

```bash
npm run dev
```

Open:

```text
http://localhost:3000
```

The development command starts the Express server and mounts Vite middleware for frontend development.

### 5. Create a Production Build

```bash
npm run build
```

### 6. Start in Production Mode

After creating the build:

```bash
NODE_ENV=production npm start
```

On Windows PowerShell:

```powershell
$env:NODE_ENV="production"
npm start
```

---

## 🔑 Environment Variables

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Optional | Google Gemini API access |
| `GOOGLE_API_KEY` | Optional alternative | Gemini API key fallback |
| `GEMINI_MODEL` | Optional | Override the preferred Gemini model |
| `APP_URL` | Deployment-dependent | Application base URL configuration |
| `PORT` | Optional | Server port; defaults to `3000` |

Keep API keys and secrets private. Do not commit `.env` files or real credentials to GitHub.

---

## 📜 Available Scripts

| Command | Description |
|---|---|
| `npm install` | Install dependencies |
| `npm run dev` | Start Express with Vite development middleware |
| `npm run build` | Build the frontend using Vite |
| `npm start` | Start the Express server |
| `npm run preview` | Run Vite preview |
| `npm run typecheck` | Run TypeScript type checking |
| `npm run lint` | Run the configured TypeScript check |
| `npm run clean` | Remove generated build/server output |

---

## ⚠️ Current Limitations

TravelMate's current source is a functional application prototype with several areas that should be strengthened before production deployment.

1. **In-memory data storage:** Users, sessions, trips, saved places, groups, members, and safety events are held in server memory. Data is lost when the server restarts, and it is not shared across multiple server instances.
2. **Authentication hardening required:** The current implementation is not production-grade authentication. Password storage, login behavior, session lifecycle, rate limiting, and account recovery need a secure redesign before real users rely on it.
3. **Google OAuth is not configured:** The configuration endpoint currently reports Google authentication as unavailable.
4. **Location updates are request-driven:** The backend evaluates group distance when a member submits a location update. This is not a guaranteed continuous background tracking service.
5. **SOS is an in-app event:** It does not contact emergency services or send an independently verified emergency notification.
6. **Push notifications are not fully integrated:** The current subscription endpoint is a placeholder response, not a complete Web Push implementation.
7. **External service availability:** Weather and route features depend on external services and use fallbacks in selected failure cases.
8. **No permanent audit trail:** In-memory safety events are not durable and should not be treated as permanent incident records.

These limitations are documented so that the current capabilities are not confused with features that still require production infrastructure.

---

## 🛣️ Future Improvements

Potential next development milestones:

- [ ] Integrate a persistent database such as PostgreSQL.
- [ ] Implement secure password hashing and robust authentication.
- [ ] Add Google OAuth with verified callback and session handling.
- [ ] Add role-based group permissions and member management.
- [ ] Add a secure, configurable location update lifecycle.
- [ ] Add real-time group updates using WebSockets or Server-Sent Events.
- [ ] Add a complete Web Push notification service.
- [ ] Improve SOS delivery and emergency-contact workflows.
- [ ] Add durable safety event history and audit logging.
- [ ] Add automated tests for authentication, trip validation, and group safety.
- [ ] Add API validation, rate limiting, and security headers.
- [ ] Improve deployment monitoring and error reporting.

---

## 🤝 Contributing

Contributions, ideas, bug reports, and feature suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Run the type check and production build.
5. Submit a pull request with a clear description.

```bash
git checkout -b feature/your-feature
git add .
git commit -m "feat: describe your change"
git push origin feature/your-feature
```

---

## 📄 License

The source includes an Apache-2.0 SPDX license header in the application entry file. Confirm the repository's intended project-wide license and include the corresponding `LICENSE` file before distributing the project.

---

<div align="center">

### 🌍 TravelMate

**Plan Smarter. Explore Further. Travel Together.**

Made for travellers who want more than just a destination.

</div>
