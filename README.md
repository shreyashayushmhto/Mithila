# Mithila
# Mithila Safar

## Run
    python -m venv .venv
    source .venv/bin/activate          # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    python tools/fetch_map.py          # real Janakpur streets (needs internet, run once)
    uvicorn server:app --reload
Open http://127.0.0.1:8000

Without fetch_map.py the game uses a simplified, stylised road layout.

## Structure
- server.py: FastAPI backend, SQLite scores
- static/: page, styles, Three.js game, audio, recording
- data/landmarks.json: places (coordinates are approximate, please verify)
- tools/fetch_map.py: OpenStreetMap download

## API
- GET /api/landmarks
- GET /api/map
- GET, POST /api/scores  ({"name","found","seconds"})

## Credit
Map data © OpenStreetMap contributors (ODbL). Show this credit if you publish.

## Mithila content to add next
- Languages: Maithili (main), with Nepali; "अहाँ केहन छी?" (how are you?), "हम ठीक छी" (I am fine)
- Festivals: Vivah Panchami, Chhath at the ponds, Sama Chakeva, Jur Sital
- Art: Mithila (Madhubani) painting on house walls
- Food: makhana, fish dishes, thekua, pedakiya
