# SQL Query Generator

Describe what you need in plain language — get a ready-to-use SQL query instantly, powered by Groq API.

## Features

- **Natural language to SQL** — describe your query in any language, get valid SQL back
- **Schema-aware** — paste your table definitions for more accurate queries
- **Multi-dialect** — supports PostgreSQL, MySQL, SQLite, MS SQL Server, and Oracle
- **Clause breakdown** — explains each part of the query in a clear table
- **Alternative approaches** — shows different ways to write the same query
- **Performance tips** — actionable index and optimization suggestions
- **Query history** — last 5 queries saved locally, one click to restore

## How to Use

1. Get a free Groq API key at [console.groq.com](https://console.groq.com)
2. Open `index.html` in your browser
3. Paste your API key into the key field (saved automatically)
4. Optionally paste your table schema
5. Choose your SQL dialect
6. Describe your query in plain language and click **Generate SQL** (or press `Ctrl+Enter`)

## Supported Dialects

- PostgreSQL
- MySQL
- SQLite
- MS SQL Server
- Oracle

## Tech Stack

- Vanilla JavaScript (no frameworks, no build tools)
- Plain HTML & CSS
- Groq API — `llama-3.3-70b-versatile` model
- `localStorage` for API key and query history persistence

## License

MIT
