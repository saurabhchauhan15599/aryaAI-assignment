# LLM Monitoring Dashboard

A customizable grid-based dashboard for monitoring LLM performance. You can add, remove, resize, and rearrange widgets — and everything persists in localStorage so your layout survives page refreshes.

## Tech Stack

- React 19, TypeScript, Vite
- **State**: Zustand (persisted to localStorage)
- **Data fetching**: TanStack Query
- **Grid**: react-grid-layout v2
- **Charts**: Recharts
- **Styling**: Tailwind CSS v4 + custom CSS

## Getting Started

```bash
npm install
npm run dev
```

App runs at `http://localhost:5173`.

## Available Widgets

- **Token Usage Over Time** — area chart tracking token consumption
- **Latency Distribution** — bar chart colored by latency severity (green/yellow/red)
- **Cost Analysis** — donut chart comparing spend across models

All widgets use mock data that refreshes every 30s with slight randomization.

## Project Structure

```
src/
├── components/
│   ├── Dashboard.tsx          # grid layout + empty state
│   ├── Header.tsx             # top bar
│   ├── AddWidgetSidebar.tsx   # slide-out panel for adding widgets
│   └── widgets/
│       ├── WidgetWrapper.tsx  # shared card shell (drag handle, close btn)
│       ├── TokenUsageWidget.tsx
│       ├── LatencyWidget.tsx
│       └── CostWidget.tsx
├── store/
│   └── dashboardStore.ts     # zustand store
├── services/
│   └── mockApi.ts            # fake API w/ simulated latency
├── constants/
│   └── widgets.ts            # widget registry + grid config
├── types/
│   └── index.ts
├── App.tsx
├── main.tsx
└── index.css
```

## Build

```bash
npm run build    # typecheck + production build
npm run preview  # serve the build locally
npm run lint
```
