# MedFlow: Clinic Management Dashboard

> Patients, doctors and appointments in one dashboard.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_site-2ea44f?style=for-the-badge)](https://medflow-hospitality.vercel.app) ![Stack](https://img.shields.io/badge/Built_with-React-61DAFB?style=for-the-badge)

## Preview

<img width="1886" height="985" alt="MedFlow: Clinic Management Dashboard hero section" src="https://github.com/user-attachments/assets/cb92142f-40b2-4a2a-81fb-8b5441141105" />

## About

An admin app for a clinic, with an Express backend that handles password reset by email.

## Features

- Dashboard with patient and appointment overviews
- Patient, doctor and appointment management
- Calendar view and protected pages
- Password reset with an emailed confirmation code

## Tech stack

React · Vite · React Router · Express · PostgreSQL · Resend

## Run it locally

Requires Node.js 20 or newer.

```bash
git clone https://github.com/prasadshreenidhi11-source/medflow-hospitality.git
cd medflow-hospitality
npm install
npm run server   # API
npm run dev      # website, in a second terminal
```

Then open http://localhost:5173.

## Environment variables

Create a `.env` file with:

```ini
DATABASE_URL=
PORT=
RESEND_API_KEY=
```

## Author

**Shreenidhi Prasad** · [GitHub](https://github.com/prasadshreenidhi11-source)
