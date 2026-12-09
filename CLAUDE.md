# Law School Outcomes Agent: project notes for Claude

A governed data agent that lands, cleans, scores and publishes school-level law school employment
outcomes from real ABA Standard 509 disclosures, with a Streamlit dashboard. See README.md for the
architecture and `config.toml` for settings.

## Conventions
- Run tests with `uv run pytest`. Python version is in `.python-version`.
- Never write API keys or tokens into any file; keys live only in `.env` (see `.env.example`) and
  GitHub/Streamlit secrets.
- Real ABA data is attributed and never edited by hand. Simulated data is always labeled as simulated.
- Jev (classification expert) is not wired; the router falls back to Claude Haiku and logs why.
