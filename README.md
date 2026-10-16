# CommuteX - Smart Corporate Mobility System

A high-performance corporate carpooling and fleet mobility platform built with Next.js, React, Tailwind CSS, TypeScript, and MongoDB.

## Features

- **Employee Commute Sharing**: Match corporate commuters by campus, corridor route, and schedules.
- **Sustainability & Carbon Accounting**: Real-time CO₂ avoidance calculations, baseline comparisons, and fleet impact analytics.
- **Admin Fleet & Campus Console**: Manage campus facilities, verified vehicles, employee onboarding, and concurrency settings.
- **Dynamic Routing & Leaflet Maps**: Interactive route planning, live corridor tracking, and stop-by-stop progress.
- **High Concurrency Engine**: Built-in queue management, worker pools, and automated ride booking safeguards.

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Styling**: Tailwind CSS & Lucide Icons
- **Database**: MongoDB Atlas with Mongoose ODM
- **Authentication**: NextAuth.js
- **Mapping**: Leaflet with OpenStreetMap

## Getting Started

1. **Install dependencies**:
   ```bash
   npm install
   ```

2. **Configure environment variables**:
   Copy `.env.example` to `.env` and provide your MongoDB URI and NextAuth secret.
   ```bash
   cp .env.example .env
   ```

3. **Run the development server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) to view the application.

4. **Production build**:
   ```bash
   npm run build
   npm run start
   ```
