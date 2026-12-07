# BetterAcco

BetterAcco is a full-stack student accommodation platform that helps students discover, compare, shortlist, and book housing near universities worldwide.

## Live Frontend Demo

- [https://better-acco-v3.vercel.app/](https://better-acco-v3.vercel.app/)

## About the Project

- **Search & Filtering:** Browse student housing by city, university, postal code, budget, room type, lease duration, ratings, and amenities.
- **Property Details & Transit Maps:** View room options, special offers, FAQs, media tabs, and nearby transit using interactive Leaflet maps.
- **Side-by-Side Comparison:** Compare multiple properties together across pricing and amenities.
- **Accounts, Shortlists & Bookings:** Register/log in with JWT authentication, save shortlisted properties, manage user profiles, and submit room bookings or consultation/waitlist inquiries.
- **Partner Portal & Guides:** Includes partner listing management, country-specific pages, and student blogs.

## Project Structure

- `client/` — React + Vite frontend styled with Tailwind CSS, DaisyUI, and Material UI (falls back to mock data when the API is unavailable).
- `server/` — Express + Prisma (PostgreSQL) REST API powering authentication, property listings, bookings, shortlists, leads, blogs, and metadata.
