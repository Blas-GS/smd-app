# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

Copy `.env.example` to `.env` and choose a password for the database in it
(`.env` is never committed). Then:

    docker compose up --build

This starts three services: `db` (PostgreSQL, with its data in the volume
`pgdata`), `api` and `web` (nginx, serving the page). Open the page at
http://localhost:8080; the API is at http://localhost:8000 (documentation at
http://localhost:8000/docs).

To load the CSV file into the database in the container, from your laptop:

    DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

`docker compose down` stops the application and keeps the data;
`docker compose down -v` also deletes it.

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

Blas-GS
