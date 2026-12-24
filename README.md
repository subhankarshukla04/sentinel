# Sentinel

Before someone buys carbon credits from a forest project, they should know if the project has a land dispute, a lawsuit or bad press behind it. Sentinel does that first check. You give it a project name and its coordinates, and it gives back a green, amber or red scorecard with a link behind each finding.

It's a first look that tells you where to dig. It isn't a verdict on a project.

## What it checks

- Indigenous territory that overlaps the site, from Native Land Digital
- News, from GDELT and Google News. An article only counts against a project if it has a topic word (like land or eviction) and a claim word (like lawsuit or alleged).
- Known lawsuits and NGO reports, from a list I keep by hand in `data/known_risks.json`
- The country's corruption score, from Transparency International's 2024 index
- The carbon registry entry, environmental flags and a consent checklist

If you add an OpenRouter key, a model writes a short memo from those findings. Without the key you still get the full scorecard. The colour comes from fixed rules and not from the model.

## Run it

```bash
git clone https://github.com/subhankarshukla04/sentinel.git
cd sentinel
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python app.py
```

Open http://127.0.0.1:5099. All the keys in `.env` are optional.

Four real projects are loaded to try: Cordillera Azul and Alto Mayo in Peru, Kariba in Zimbabwe, and Mikoko Pamoja in Kenya, which is there as the clean one. You can also type in any other project.

## How well it works

I ran it on 15 projects it hadn't seen, and it didn't crash on any of them. Finding the real problems is harder, and the results move with the news.

On 25 December 2026 I ran Northern Rangelands Trust in Kenya again, which isn't in my hand-kept list. It came back red with a score of 16, from two news articles plus two litigation and three NGO findings. An earlier run had given it 11.

Where it falls short:

- The same project can score differently on the same day. Mai Ndombe came back green with 0, and then amber with 3 fifteen minutes later, because the news search returned different articles.
- It misses projects whose names are written in Chinese.
- Green means it found nothing. It doesn't mean the project is clean.
- A check took 5 to 10 seconds when I timed it, and slow news servers make it longer.

`EDGE_BATTLE_REPORT.md` has the full results from the hard cases.

## Tests

```bash
pytest
```

There are 94. The scripts in `scripts/` run live checks against the real news sources, and `blind_5.py` needs the app running first.

`ENGINE.md` explains how the parts fit together.
