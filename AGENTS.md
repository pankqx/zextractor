# AGENTS.md: Zextractor — jewellery store lead generator

Instructions for AI coding agents (Claude Code, Codex, Cursor, Copilot and others) working in this repository. People can read it too.

## What this is
A small CLI that searches Google Maps for jewellery stores in an area and exports name, address and phone number to CSV. Built for House of Anaika's B2B outreach.

## Stack
Python (`lead_generator.py`), Google Maps / Places API.

## Run it
```bash
pip install -r requirements.txt
cp .env.example .env   # add your Google Maps API key
python lead_generator.py
```

## Deploy
Runs locally.

## Project rules
- The API key lives only in `.env`. Respect Google's terms and rate limits; never scrape personal data beyond public business listings.

## Owner rules (same in every one of Pankaj's repos)

### Git identity: hard rule
- Author every commit as the owner only:
  ```bash
  git config user.name "pankqx"
  git config user.email "pankqx@gmail.com"
  ```
- Never commit with `17rhytms@gmail.com` or any other email.
- No `Co-Authored-By` lines, no "Generated with ..." lines, no AI or tool names and no session links in commit messages, PR titles or PR descriptions.
- Small commits with plain messages that say what changed. Never push a broken build to `main`.

### Safety
- Never commit secrets: `.env` files, API keys, tokens, service-role keys, passwords. Keep `.env.example` (if any) up to date with the names only.
- Do not commit `node_modules/`, build output, caches or editor junk.
- Do not add a dependency without saying what it does and why it is needed.

### Working with Pankaj
- Pankaj rebuilds and extends these projects himself with his private build guides. When he asks how something works or asks for help with a step, explain it in plain English and give a hint first. Write the full solution only when he asks for it.
- Prefer readable code over clever code. Add a short comment where the reason is not obvious.
- Update the README when setup or behaviour changes.
