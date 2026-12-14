# JPMorgan Chase Software Engineering Virtual Experience

![Status: Completed 2020 Archive](https://img.shields.io/badge/status-completed%202020%20archive-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

> **Archive Notice:** This repository contains my completed 2020 submissions for the **JPMorgan Chase & Co. Software Engineering Virtual Experience** (originally hosted on InsideSherpa / Forage). It is preserved as a historical project archive with dependencies frozen at their original baseline.

---

## Overview & Tasks

### 1. Establishing Financial Data Feeds (`JPMC-tech-task-1-PY3/`)
- **Goal:** Process live stock price feeds and compute bid/ask mid-prices and stock price ratios in Python 3.
- **Key Files:**
  - `client3.py` — Implements `getDataPoint(quote)` (computing `price = (bid_price + ask_price) / 2`), `getRatio(price_a, price_b)` (with zero-division guard), and queries `http://localhost:8080/query?id={}` to output `ABC` and `DEF` quotes and their ratio.
  - `server3.py` — Simulated stock market datafeed HTTP server.
  - `client_test.py` — Unit test scaffold for `client3.py`.
  - `jmp_module_1` — Git patch file generated for Task 1 submission.

### 2. Frontend Web Development & Perspective Charting (`JPMC-tech-task-2-PY3/`)
- **Goal:** Stream live stock quotes into a React + TypeScript web application and visualize them using JPMorgan's Perspective library.
- **Key Files:**
  - `src/App.tsx` — Polls `DataStreamer.getData` (`http://localhost:8080/query?id=1`) every `100ms` when **Start Streaming Data** is clicked and toggles graph rendering.
  - `src/Graph.tsx` — Attaches a `<perspective-viewer>` `y_line` chart pivoted on `stock` and `timestamp`, displaying `top_ask_price` with `aggregates` deduplication.
  - `datafeed/server3.py` — Python 3 market datafeed server.

### 3. Trader Dashboard & Ratio Alerts (`JPMC-tech-task-3-PY3/`)
- **Goal:** Build a real-time trader dashboard in Perspective tracking the ratio between two stocks (`ABC` and `DEF`) against upper and lower threshold bounds with alert triggers.
- **Key Files:**
  - `src/DataManipulator.ts` — Calculates `price_abc`, `price_def`, `ratio`, `upper_bound` (`1.05`), `lower_bound` (`0.95`), and `trigger_alert` whenever `ratio` crosses either bound.
  - `src/Graph.tsx` — Configures `<perspective-viewer>` (`y_line`) to plot `ratio`, `lower_bound`, `upper_bound`, and `trigger_alert` over `timestamp`.
  - `src/App.tsx` & `datafeed/server3.py` — React dashboard container and Python 3 datafeed backend.

---

## Running Locally (Historical Reference)

### Task 1 (Python 3)
```bash
cd JPMC-tech-task-1-PY3
python3 server3.py
# In a second terminal:
python3 client3.py
```

### Tasks 2 & 3 (Python 3 Datafeed + React / TypeScript)
> Note: `package.json` targets legacy 2020-era Node / React / `@jpmorganchase/perspective` dependencies.

```bash
cd JPMC-tech-task-2-PY3   # or JPMC-tech-task-3-PY3
pip install python-dateutil
python3 datafeed/server3.py

# In a second terminal:
npm install
npm start
```
Then open `http://localhost:3000`.

---

## License

This repository is licensed under the [MIT License](LICENSE).
