# PhishNet (PutraPhish)

A phishing detection web app. Paste a URL, upload a QR code image, or paste the text of an email, and PhishNet uses a machine learning model to say whether it looks like phishing. It also has a threat intelligence dashboard that shows live data from the OpenPhish feed and recent cybercrime news.

Built with React and Tailwind CSS on the frontend, and Python (FastAPI) with scikit-learn on the backend.

## Screenshots

**Threat Intelligence Dashboard:** phishing volume over time, built from the OpenPhish feed.

![Threat Intelligence Dashboard](docs/screenshots/dashboard.png)

**Live threat feed and news:** the most reported phishing domains on OpenPhish right now, plus the latest phishing and cybercrime headlines.

![Top phishing links and cybercrime news](docs/screenshots/threat-feed-and-news.png)

**Scan page:** check a URL, a QR code image, or an email.

![Scan for threats page](docs/screenshots/scan-page.png)

## Features

- **URL scanning:** a scikit-learn Random Forest model scores a URL on features such as its length, the number of dots, hyphens and digits, `@` symbols, HTTPS use, and words often seen in phishing links (`login`, `verify`, `account` and so on).
- **QR code scanning:** upload an image. OpenCV decodes the QR code and the URL inside is checked the same way.
- **Email scanning:** paste the text of an email. It is scored on links, urgent wording, phishing keywords and similar signals.
- **Scan history:** every scan is saved to a Supabase (PostgreSQL) database, and the 20 most recent scans are shown on the Scan History page.
- **Threat Intelligence Dashboard:**
  - phishing volume over time, from OpenPhish feed snapshots stored in a local SQLite database
  - the 10 most reported phishing domains in the live OpenPhish feed
  - the latest phishing and cybercrime news from NewsAPI

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, React Router, Tailwind CSS, Chart.js, React Icons |
| Backend | Python, FastAPI, Uvicorn |
| Machine learning | scikit-learn (Random Forest), NumPy, pandas, joblib |
| Image processing | OpenCV (QR code decoding) |
| Data | Supabase (scan history), SQLite with SQLAlchemy (feed statistics) |
| External data | OpenPhish feed, NewsAPI |

## Project structure

```
PutraPhish/
├── src/                      # React frontend
│   ├── App.js                # Routes: /, /scan, /how-it-works, /history
│   └── components/           # Dashboard, ScanPage, ScanHistory, ThreatStats, ...
├── public/                   # Static assets
├── backend/
│   ├── main.py               # FastAPI app and all API endpoints
│   ├── train_model.py        # Trains the model and saves phishing_model.pkl
│   ├── phishing_model.pkl    # Trained model
│   ├── fetch_openphish.py    # Saves an OpenPhish feed snapshot to SQLite
│   ├── seed_delivery_stats.py
│   └── requirements.txt
└── docs/screenshots/         # Images used in this README
```

## Getting started

### Prerequisites

- [Node.js](https://nodejs.org/) 18 or newer
- [Python](https://www.python.org/) 3.10 or newer
- A free [Supabase](https://supabase.com/) project (stores scan history)
- Optional: a free [NewsAPI](https://newsapi.org/) key (needed for the news section)

### 1. Clone the repository

```bash
git clone https://github.com/aidilqayyim/PutraPhish.git
cd PutraPhish
```

### 2. Install dependencies

```bash
npm install
pip install -r backend/requirements.txt
```

### 3. Create the Supabase table

In your Supabase project, open the **SQL Editor** and run:

```sql
create table scan_history (
  id bigint generated always as identity primary key,
  created_at timestamptz default now(),
  url text,
  is_phishing boolean,
  confidence float8,
  scan_duration float8
);
```

### 4. Set environment variables

Create a file named `.env` in the project root:

```
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_KEY=your_supabase_anon_key
NEWSAPI_KEY=your_newsapi_key
```

The backend will not start without `SUPABASE_URL` and `SUPABASE_KEY`. `NEWSAPI_KEY` is optional; without it, the news section shows a message asking for a key. `.env` is listed in `.gitignore`, so your keys stay out of git.

### 5. Run the app

```bash
npm start
```

This starts both servers together:

- Frontend: http://localhost:3000
- Backend API: http://localhost:8000 (interactive API docs at http://localhost:8000/docs)

### Optional: fill the dashboard charts

Run these from the project root, so they write to the same `phishing_stats.db` that the app reads:

```bash
python backend/fetch_openphish.py        # saves a snapshot of the OpenPhish feed for the volume chart
python backend/seed_delivery_stats.py    # adds sample delivery-method statistics
```

Run `fetch_openphish.py` regularly to build up the volume chart over time. [backend/fetch_openphish_task.xml](backend/fetch_openphish_task.xml) is a Windows Task Scheduler task that runs it every 3 hours. Before you import it, set `WorkingDirectory` to your project root and `Arguments` to `backend\fetch_openphish.py`.

## API endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/scan` | Scan a URL. Body: `{ "url": "..." }` |
| POST | `/api/scan/qr` | Scan an uploaded QR code image (multipart form, field `file`) |
| POST | `/api/scan/email` | Scan email text |
| GET | `/api/history` | The 20 most recent scans |
| GET | `/api/trends/openphish` | Most reported domains in the OpenPhish feed |
| GET | `/api/news` | Latest phishing and cybercrime news |
| GET | `/api/stats/phishing-volume` | Phishing volume over time |
| GET | `/api/stats/delivery-methods` | Phishing delivery-method statistics |

## Retraining the model

```bash
python backend/train_model.py
```

Run this from the project root. It writes a new `backend/phishing_model.pkl`. The current model was trained on a small synthetic dataset to demonstrate the full pipeline. To make it more accurate, you would train it on a large labelled dataset such as PhishTank or OpenPhish exports.

## Troubleshooting

| Problem | Fix |
|---|---|
| `'concurrently' is not recognized` | Run `npm install` first. |
| `ModuleNotFoundError` in the backend | Run `pip install -r backend/requirements.txt`. |
| `__cinit__() takes exactly 4 positional arguments` when the model loads | Your scikit-learn version doesn't match the one the model was saved with. Run `pip install scikit-learn==1.7.2`, or retrain the model as shown above. |
| `Supabase credentials not configured` | Create the `.env` file from step 4. |
| News section says the key is missing | Add `NEWSAPI_KEY` to `.env` and restart. |
