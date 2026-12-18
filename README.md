# Bike Pooling

A ride-sharing web platform that promotes eco-friendly transportation through bike pooling and shared rides.

## Features

- **Ride Management** — create, edit, search, and manage ride listings
- **Ride Requests** — request to join rides and manage requests as a rider or driver
- **Authentication** — JWT-based registration and login with bcrypt password hashing
- **User Profiles** — manage profile details and view ride history
- **Notifications** — real-time notifications for ride requests and updates
- **Location Services** — Google Maps integration with places autocomplete for pickup/drop locations
- **Image Uploads** — vehicle/ride photos via Multer

## Tech Stack

**Frontend** — React 18, Material-UI, React Router, Google Maps API
**Backend** — Node.js, Express.js, JWT, bcryptjs, express-validator
**Database** — MongoDB (Mongoose)
**Other** — Multer, date-fns

## Project Structure

```
client/          # React frontend (react-scripts)
  src/components/  # Auth, rides, dashboard, notifications, profile
server.js        # Express backend entry point
models/          # Mongoose models (User, Ride, Notification)
routes/          # API routes (auth, rides, users, notifications)
middleware/      # Auth middleware
config/          # Database connection
```

## Getting Started

### Prerequisites

- Node.js 18+
- MongoDB (local or Atlas)

### Installation

```bash
git clone https://github.com/Salim77765/BIKE-POOLING.git
cd BIKE-POOLING
npm install
cd client && npm install && cd ..
```

### Environment Variables

Create `server/.env`:

```
MONGODB_URI=mongodb://localhost:27017/bikepooling
JWT_SECRET=your-secret-key
PORT=3000
```

Create `client/.env` (or `.env.production` for production):

```
REACT_APP_GOOGLE_MAPS_API_KEY=your-google-maps-key
REACT_APP_API_URL=http://localhost:3000
```

### Running

```bash
npm run dev    # runs backend + frontend concurrently
```

Or separately:

```bash
npm run server   # Express API on :3000
npm run client   # React app on :3001
```

## Deployment

Deployed on Vercel — see `vercel.json` and `client/.env.production` for production config.
