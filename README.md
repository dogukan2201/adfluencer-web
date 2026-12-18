<div align="center">

# Adfluencer

**An influencer marketing platform that connects brands with the right content creators.**

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-512BD4?style=flat-square&logo=dotnet&logoColor=white)

</div>

---

## Overview

Adfluencer is a two-sided marketplace: **brands** publish campaigns and discover creators, while **influencers** find paid collaborations and apply to them. This repository contains the web frontend; it talks to a .NET REST API and uses SignalR for real-time messaging.

## Features

**For brands**
- Discover influencers with filters for category, platform, follower count, engagement and price
- Influencer cards and detail pages with follower and engagement metrics
- Create, publish and manage campaigns; review incoming applications
- Invite creators directly to a campaign
- Real-time chat with creators
- Payment flow with success / failure states

**For influencers**
- Browse open jobs and campaign details
- Apply to campaigns and track application status
- Manage invitations from brands
- Real-time chat with brands

**Shared**
- Role-based routing and layouts (brand / influencer / public)
- JWT authentication, form validation with Formik + Yup
- Notifications, profile management, pricing page
- Responsive UI with Framer Motion animations

## Tech Stack

| Area | Tools |
| --- | --- |
| UI | React 19, TypeScript, Tailwind CSS 4, PrimeReact, Framer Motion |
| Routing & State | React Router, Context API |
| Forms | Formik, Yup |
| Data | Axios, JWT (`jwt-decode`) |
| Real-time | `@microsoft/signalr` |
| Build & Deploy | Vite, Vercel |

## Project Structure

```
src/
├── components/     # Shared UI, landing sections, brand & influencer components
├── context/        # Auth context
├── data/           # Constants, filter options, mock data
├── pages/          # CompanyPages, InfluencerPages, ProfilePages, public pages
├── services/       # API services (auth, campaigns, messages, users)
├── types/          # Shared TypeScript types
└── utils/          # Date, navigation and toast helpers
```

## Getting Started

```bash
git clone https://github.com/dogukan2201/AdfluencerWeb.git adfluencer-web
cd adfluencer-web
npm install
npm run dev
```

The app expects the Adfluencer API to be running. API base URLs are set in the service classes under `src/services/`.

| Script | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Author

**Doğukan Öztürk** · [dogukanozturk.net](https://www.dogukanozturk.net) · [LinkedIn](https://www.linkedin.com/in/dogukan-ozturk-862497221/)
