# snake-game_api
# Snake Game API

REST API for Snake Game scores — built with **Python Flask** and **SQLite**.

---

## Requirements

```bash
pip install flask
```

---

## Chalane Ka Tarika

```bash
python snake_scores_api.py
```

Server: `http://127.0.0.1:5000`

---

## Database Table

```sql
CREATE TABLE scores (
    id     INTEGER PRIMARY KEY AUTOINCREMENT,
    player TEXT,
    score  INTEGER,
    level  INTEGER,
    date   TEXT
)
```

---

## API Endpoints

| Method | URL | Description |
|--------|-----|-------------|
| GET | `/` | API status |
| GET | `/scores` | TOTAL scores (leaderboard) |
| GET | `/top` | Top 5 players |
| POST | `/add_score` | save new score |
| GET | `/player/<name>` | one player  scores |
| DELETE | `/delete_score/<id>` | Score deleteted |

---

## Usage Examples

### Score save
```bash
curl -X POST http://127.0.0.1:5000/add_score \
  -H "Content-Type: application/json" \
  -d '{"player":"abdullah","score":150,"level":3}'
```

### deaderboard cheak
```bash
curl http://127.0.0.1:5000/scores
```

### Top 5 cheak
```bash
curl http://127.0.0.1:5000/top
```

###cheak  Player score
```bash
curl http://127.0.0.1:5000/player/Abdullah
```

---

## Tech Stack
- **Language:** Python 3
- **Framework:** Flask
- **Database:** SQLite3
- **Format:** JSON
- # username:
- ```
  https://github.com/m9544998/snake-game
  ```
  # creator:
  ```
  MAHEEN ASAD
  ```
  
