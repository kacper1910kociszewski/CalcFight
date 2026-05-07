# ⚔ CalcFight — Terminal Math Duel Game

> A turn-based, competitive math game for two players, played entirely in the terminal. Race to solve equations, track scores in PostgreSQL, and dominate the leaderboard.

![Python](https://img.shields.io/badge/Python-3.8+-blue) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-12+-336791) ![License](https://img.shields.io/badge/License-MIT-green)

---

## Features

| | Feature | Description |
|---|---|---|
| ⚔ | **Head-to-Head Battles** | Two players compete over 5 rounds of math challenges |
| ➗ | **Equation Generator** | Random +, −, × problems with integer answers |
| 🗄 | **Persistent Stats** | Player stats and battle history saved to PostgreSQL |
| 🎚 | **Difficulty Levels** | Easy (numbers 1–5) and Hard (numbers 1–20) |
| 🏆 | **Scoreboard** | CLI flag `--stats` displays all-time top players |
| 📴 | **Offline Mode** | Falls back to in-memory play if DB is unreachable |

---

## Tech Stack

| Category | Technology |
|---|---|
| Language | Python 3.8+ |
| Database | PostgreSQL 12+ |
| Dependencies | `psycopg2-binary`, `python-dotenv` |
| Testing | `unittest` (standard library) |

---

## File Structure

```
CalcFight/
├── battle.py               # Main game loop & user interaction
├── game_engine.py          # Equation generation & answer verification
├── database.py             # DB connection & CRUD operations
├── config.py               # Difficulty settings & constants
├── tests/
│   ├── test_database.py
│   ├── test_game_engine.py
│   └── test_integration.py
├── setup_db.sql            # SQL script to initialize tables
├── requirements.txt
├── .env.template           # Template for environment variables
├── .gitignore
└── README.md
```

---

## Database Schema

### `players`
| Column | Type | Description |
|---|---|---|
| `id` | SERIAL PRIMARY KEY | Unique player ID |
| `name` | VARCHAR(50) UNIQUE | Player's display name |
| `created_at` | TIMESTAMP | Account creation time |

### `battles`
| Column | Type | Description |
|---|---|---|
| `id` | SERIAL PRIMARY KEY | Unique battle ID |
| `played_at` | TIMESTAMP | When the battle took place |
| `winner_id` | INT → players | Overall battle winner |

### `rounds`
| Column | Type | Description |
|---|---|---|
| `id` | SERIAL PRIMARY KEY | Unique round ID |
| `battle_id` | INT → battles | Parent battle |
| `round_number` | INT | Round index (1–5) |
| `equation` | VARCHAR(20) | The math problem shown |
| `answers` | JSONB | Both players' submitted answers |
| `winner_id` | INT → players | Round winner (NULL on tie) |

---

## Getting Started

### Prerequisites

- Python 3.8 or higher
- PostgreSQL 12 or higher

### 1. Clone the repository

```bash
git clone https://github.com/kacper1910kociszewski/CalcFight.git
cd CalcFight
```

### 2. Set up a virtual environment

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure environment variables

```bash
cp .env.template .env
```

Edit `.env` with your PostgreSQL credentials:

```ini
DB_HOST=localhost
DB_PORT=5432
DB_NAME=calcfight
DB_USER=your_username
DB_PASSWORD=your_password
```

### 4. Initialize the database

```bash
psql -U your_username -d calcfight -f setup_db.sql
```

### 5. (Optional) Verify connection

```bash
python test_db_connection.py
```

---

## How to Play

```bash
# Start a game
python battle.py

# View the scoreboard
python battle.py --stats
```

1. Enter names for **Player 1** and **Player 2**
2. Select a difficulty level
3. A math equation appears — each player types their answer (input is hidden from the opponent)
4. Correct answer wins the round — ties award no points
5. After 5 rounds, the player with the most points wins
6. Results are saved to the database automatically

---

## Configuration

All tuning parameters live in `config.py`:

| Variable | Default | Description |
|---|---|---|
| `ROUNDS_TO_WIN` | `3` | Rounds needed to win a battle |
| `MAX_NUMBER_EASY` | `5` | Upper bound for easy difficulty |
| `MAX_NUMBER_HARD` | `20` | Upper bound for hard difficulty |
| `OPERATIONS` | `["+", "-", "*"]` | Allowed math operators |

---

## Running Tests

```bash
python -m unittest discover tests/
```

- `test_game_engine.py` — equation generation & answer checking
- `test_database.py` — player, battle & round CRUD operations
- `test_integration.py` — full battle flow simulation

---

## Error Handling

- **Database offline** — game continues in memory, user is warned
- **Invalid input** — non-integer answers are rejected, player is re-prompted
- **Duplicate names** — `save_player` reuses existing IDs instead of creating duplicates
- **Ties** — if both players answer correctly (or incorrectly), no round points are awarded

---

## Roadmap

| Issue | Description |
|---|---|
| #1 | Project skeleton & PostgreSQL setup |
| #2 | Database helper functions |
| #3 | Equation generator & answer verification |
| #4 | Player input & round logic |
| #5 | Main battle loop |
| #6 | Save players to DB during battles |
| #7 | Save battles & rounds to DB |
| #8 | Error handling & edge cases |
| #9 | Visual polish & user experience |
| #10 | Scoreboard & statistics |
| #11 | Config file & difficulty levels |
| #12 | Final testing, docs & v1.0 release |

---

## Contributing

Contributions are welcome! Please open an issue to discuss your ideas before submitting a pull request.

## License

This project is open source and available under the [MIT License](LICENSE).