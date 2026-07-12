# NammaHelp — AI-Powered Emergency Assistance Platform

Hackathon frontend prototype. React 19 + Vite, Tailwind CSS, React Router, Framer Motion,
Leaflet/OpenStreetMap, Axios. All data is mocked from local JSON — no backend included.

## Run locally

```bash
npm install
npm run dev
```

Open the printed local URL (default `http://localhost:5173`).

## Login

Use the **Continue with Demo Account** button on the login screen, or enter any email/password
— authentication is simulated against `src/data/users.json`.

## Project structure

```
src/
  assets/            static assets
  components/
    common/          Button, Badge, Modal, Toast, SearchBar, LoadingSkeleton
    cards/           EmergencyCard, ServiceCard
    maps/             Leaflet map wrapper
    layout/          Navbar, Sidebar, BottomNav, AppLayout
  pages/             one folder per route
  context/           Auth, Theme, Toast (React Context API)
  hooks/             useLocalStorage, useDebounce, useGeolocation
  services/          api.js (axios instance) + servicesApi.js (mock-backed functions)
  data/              mock JSON: services, categories, users, history, detectionResults
  utils/             formatting helpers
```

## Connecting the real backend later

- `src/services/api.js` is a pre-configured axios instance pointed at `VITE_API_BASE_URL`
  (see `.env.example`).
- `src/services/servicesApi.js` exposes the functions pages actually call
  (`getServices`, `getServiceById`, `detectEmergency`, etc). Swap their internals from mock JSON
  to `api.get(...)` calls — no page or component needs to change.
- The AI Scan page (`src/pages/Camera/AIScan.jsx`) simulates a Python/OpenCV detection response;
  replace the `setTimeout` mock with a call to `detectEmergency()` once the AI service is live.

## Notes

- Dark mode persists via `localStorage` and toggles Tailwind's `dark:` variant.
- Map tiles are served by the public OpenStreetMap tile server for the prototype — swap for a
  paid tile provider before production use.
