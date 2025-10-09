# Railway Station Navigation System

A smart indoor navigation system designed to help users find their way inside complex railway stations — from platforms to amenities — using QR-based positioning and real-time data.

---

## Table of Contents

- [What it Is](#what-it-is)  
- [Features](#features)  
- [Tech Stack](#tech-stack)  
- [Architecture & Flow](#architecture--flow)  
- [Setup / Installation](#setup--installation)  
- [Usage](#usage)  
- [Configuration](#configuration)  
- [Contributing](#contributing)  
- [Roadmap / Future Work](#roadmap--future-work)  
- [License](#license)  
- [Credits](#credits)

---

## What it Is

This project is a **QR-based railway station navigation system** that enables users to move efficiently within a station by scanning QR codes placed at checkpoints.  

It provides:
- Indoor navigation with shortest route computation using **A*** algorithm  
- Real-time navigation updates after every QR scan  
- Interactive 2D map rendering (3D under development)  
- Platform and amenity search (restrooms, exits, stalls, etc.)  

**Goal:** To make navigation inside large railway stations intuitive, accurate, and accessible to everyone.

---

## Features

- QR-based indoor navigation system  
- Pathfinding using **A\*** algorithm  
- Dynamic re-routing at each QR checkpoint  
- Interactive 2D visualization (fully functional)  
- 3D navigation system (under development)  
- Modular backend for routing and data handling  
- Mobile-friendly UI  
- Extensible architecture for multiple stations  

---

## Tech Stack

| Layer | Technology / Library |
|---|---|
| Frontend | Flutter, Dart, React (for web version), Tailwind CSS |
| Backend / API | Node.js, Express |
| Algorithms | A* (A-star) Graph Search |
| Database | PostgreSQL / MongoDB |
| Real-time Communication | REST APIs / WebSockets |
| Deployment | Vercel|

---

## Architecture & Flow

Here’s how the navigation process works:

1. **User scans a QR code** placed at their current location inside the station.  
2. The **QR code contains a unique ID** representing that position.  
3. The **frontend sends this QR ID and destination** to the backend.  
4. The **backend computes the shortest path** between the source and destination using the **A\*** algorithm on a graph representation of the station layout.  
5. The backend **returns navigation data** (directions, route coordinates, distance, next checkpoints).  
6. The **frontend renders this route** on a 2D map, showing step-by-step navigation.  
7. As the user reaches the next QR checkpoint, the process repeats — ensuring accuracy and preventing drift.  

### Current Status
- ✅ **2D Navigation System** — Completed and functional  
- 🚧 **3D AR Model Integration** — In progress (using Unity + AR SDKs)  
- 🔜 **Full AR Navigation App** — Under development  

---

## Setup / Installation

Here’s how to run this project locally:

```bash
# 1. Clone the repo
git clone https://github.com/nish13nt/Railway-Station-Navigation-System.git
cd Railway-Station-Navigation-System

# 2. Install dependencies
npm install

# 3. (Optional) Setup environment variables
# e.g. .env:
#   RAILWAY_API_KEY=your_api_key
#   DB_CONNECTION_STRING=your_database_url

# 4. Run in dev mode
npm run dev

# 5. Build & run (production mode)
npm run build
npm start
