🚀 Features

⚡ High-speed indexing with batch inserts

🧠 Smart re-indexing (skips unchanged files)

📂 Recursive file scanning

🔎 Slash command lookup system

🗄 SQLite performance tuning (WAL, memory cache, mmap)

🔄 Live reindex command

📊 Embedded Discord results display

🧵 Async-safe indexing lock


📁 Supported File Types

The bot automatically scans:

.txt
.sql
.csv

Files must be placed inside:

./data
🛠 How It Works
1️⃣ Indexing

Scans all files in DATA_DIR

Extracts identifiers using regex

Stores results in SQLite database (index.db)

Uses file size + modification time to detect changes

Skips files already indexed

2️⃣ Database Structure

Table: files

id

path

size

mtime

Table: lookup

key

file_id

offset

discord

ip

email

license

steam

xbl

live

fivem

Indexed columns:

lookup.key

lookup.file_id

⚙️ Installation
Requirements

Python 3.9+

discord.py

Install dependencies:

pip install discord.py
🔧 Configuration

Open the script and configure:

TOKEN = "YOUR_DISCORD_BOT_TOKEN"
DATA_DIR = "./data"
DB_FILE = "index.db"
LOG_FILE = "bot.log"
▶️ Running the Bot
python bot.py

On first startup:

If index.db does not exist → indexing starts automatically.

If database exists → bot loads instantly.

💬 Slash Commands
/lookup <query>

Search for:

IP

Discord ID

Email

License

Steam

XBL

Live

FiveM

Returns a formatted Discord embed with all matched identifiers.

/lookup_debug <query>

Returns raw debug results from database (max 10 entries).

/reindex

Force full reindex of all files.

🧠 Performance Optimizations

The SQLite database is tuned for extreme performance:

WAL journal mode

Synchronous OFF

Memory temp storage

Large mmap size (~30GB)

1GB cache size

Exclusive locking

Batch inserts (70,000 rows per batch)

This allows handling very large datasets efficiently.

🔒 Concurrency Safety

Uses asyncio.Lock() to prevent concurrent indexing.

Slash commands are blocked while indexing runs.

📜 Logging

Logs are written to:

bot.log

Includes:

Indexing progress

Indexed files

Skipped files

Errors

Bot connection events

⚠️ Important Notes

Very large files (>120,000 characters per line) are skipped.

Ensure your system has enough RAM for large mmap/cache settings.

Designed for local/private use.

📌 Regex Extraction

The bot extracts:

Discord IDs (17–19 digits)

IPv4 addresses

Emails

License hashes

Steam IDs

Xbox Live IDs

FiveM IDs

🏗 Project Structure
project/
│
├── bot.py
├── index.db
├── bot.log
└── data/
    ├── file1.txt
    ├── file2.sql
    └── file3.csv
🛡 Disclaimer

This project is provided for educational and private indexing purposes only.
You are responsible for how you use this software.
