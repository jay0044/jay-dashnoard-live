# 📊 Real-Time Data Dashboard with Custom SVG Chart Engine

## 🚀 Project Overview

This project is a **real-time monitoring dashboard** inspired by tools like Datadog and Grafana.
It visualizes live streaming data using **custom-built SVG charts (no charting libraries)** and supports dynamic widgets, alerts, and export functionality.

The application demonstrates strong fundamentals in:

- Real-time data handling
- Custom rendering using SVG
- Performance optimization
- UI/UX engineering

---

## ⭐ Highlights

- Built **Line, Bar, and Area charts from scratch (no libraries)**
- Real-time streaming data engine using custom pub/sub
- Responsive widgets using ResizeObserver (no window resize)
- Export charts as **SVG and PNG**
- Draggable 12-column grid layout with persistence
- Time range replay (1m, 5m, 15m, 1h)

---

## 🛠️ Tech Stack

- **React (Functional Components + Hooks)**
- **Custom Pub/Sub Data Engine**
- **SVG (for chart rendering)**
- **CSS Variables (Theming)**
- **ResizeObserver API**
- **LocalStorage (Persistence)**

---

## ⚙️ Core Features

### 📈 1. Custom SVG Chart Engine

- Built **Line, Bar, and Area charts from scratch using SVG**
- Implemented scaling logic for dynamic datasets
- Smooth animated transitions using `path interpolation`
- Sliding window (last 60 data points)
- Fully responsive using `ResizeObserver`

---

### 🔴 2. Real-Time Data Engine

- Simulated WebSocket using `setInterval`
- Custom **pub/sub system**
- Supports:
  - Live streaming updates
  - Pause / Resume per widget
  - Buffered historical replay

---

### 🧱 3. Draggable Grid Layout

- Custom **12-column grid system (no libraries)**
- Widgets:
  - Draggable
  - Snap to grid
  - Persist layout to `localStorage`

---

### ⏱️ 4. Time Range Replay

- Selectable time ranges:
  - 1 minute
  - 5 minutes
  - 15 minutes
  - 1 hour

- Data dynamically sliced from buffered stream

---

### 🚨 5. Alerting System

- Configurable threshold per widget
- When threshold is breached:
  - Widget border highlights
  - Toast notification appears

- Toast queue:
  - Maximum 3 visible alerts
  - Auto-dismiss after 3 seconds

---

### 🎨 6. Theming

- Light / Dark theme using CSS variables
- Theme persisted in `localStorage`
- No flicker on reload

---

### 📤 7. Export Functionality

- Export charts as:
  - **SVG** (serialized directly)
  - **PNG** (SVG → Canvas → Image)

- Enables easy sharing and reporting

---

## 📐 SVG Rendering Approach

Charts are generated using normalized coordinate mapping:

- X-axis:
  index / (totalPoints - 1) \* width

- Y-axis:
  (value - min) / (max - min) \* height

This ensures:

- Accurate scaling across datasets
- Smooth visual transitions
- Consistent rendering performance

---

## 🔄 Data Layer Design (Pub/Sub)

A custom pub/sub system is used for real-time streaming:

- A central data emitter generates values every second
- Widgets subscribe via a custom hook (`useMetrics`)
- Each widget maintains its own independent state

### Benefits:

- No unnecessary re-renders
- Independent widget control
- Clean separation of data and UI

---

## ⚡ Performance Optimizations

- Controlled state updates to avoid re-renders
- Limited buffer size (sliding window)
- Lightweight SVG rendering
- Efficient subscription management

---

## 📁 Folder Structure

```
src/
 ├── charts/
 │    ├── LineChart.jsx
 │    ├── BarChart.jsx
 │    └── AreaChart.jsx
 │
 ├── components/
 │    ├── Dashboard.jsx
 │    ├── Widget.jsx
 │    └── Toast.jsx
 │
 ├── hooks/
 │    └── useMetrics.js
 │
 ├── utils/
 │    └── pubsub.js
 │
 ├── styles/
 │    └── index.css
 │
 └── App.js
```

---

## ▶️ Getting Started

### Install dependencies

```bash
npm install
```

### Run project

```bash
npm start
```

### Build for production

```bash
npm run build
```

---

## 🌐 Live Demo

👉 https://jay-dashboard-live.netlify.app

---

## 📦 GitHub Repository

👉 https://github.com/jay0044/jay-dashnoard-live.git


---

## 🧠 What I Would Improve with More Time

- Add anomaly detection using statistical methods
- Implement cross-widget correlation
- Add unit tests for SVG calculations
- Improve grid system with resize handles

---

## 👨‍💻 Author

**Jay Parmar**
