# Kwest Karz UI

The **Kwest Karz UI** is the frontend portal for KWest Karz, LLC's peer-to-peer car rental business. It is built using React, Tailwind CSS (v3), and Vite, with a modern, responsive layout suitable for desktop and mobile browsers. The UI is designed to support both public-facing content for guests and authenticated features for employees and operators.

## Overview

### Technologies Used
- React 19
- Tailwind CSS v3
- Vite
- React Router
- JWT-based authentication
- GitHub Actions CI/CD
- Deployed via NGINX with SSL (Certbot)

### Deployment
- Served under: `https://kwestkarz.lagdaemon.com/home`
- API base URL is configurable via `.env` using `VITE_API_BASE_URL`

### Pages
- **Home** – Overview and introduction to Kwest Karz
- **Vehicles** – Showcases available rental cars (public view)
- **Turo** – Information about booking through Turo
- **Help** – FAQs and support information
- **Contact** – Contact form or information
- **Login** – Employee login page

### Authentication Flow
- Login via `/api/Auth/login`
- JWT token returned and stored in `localStorage`
- Claims contain role(s): `Owner`, `Admin`, `Maintenance`, `Employee`, `Driver`
- UI switches to logged-in mode on successful login
- Displays vertical role-based navigation

### Planned Features
- Role-based menu rendering
- Restricted routes for authenticated users
- Session timeout handling
- Route guards and redirection logic

This page will be updated as development continues.
