# Kogenta Explorer Lite

Demo FastAPI + Leaflet app showing POI search, busyness, flows, and forecasts.

## Local run
```bash
pip install -r requirements.txt
uvicorn api.main:app --host 0.0.0.0 --port 8000
# then open http://localhost:8000/web/
```

## Render deployment
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn api.main:app --host 0.0.0.0 --port $PORT`
- Health check path: `/web/`
