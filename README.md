# ACC Reality Check

**Team:** Marlise Lucas, Nate Bushey

## Sources
| Source | URL | Dates pulled |
|---|---|---|
| Torvik ratings | https://barttorvik.com/2027_team_results.csv | 12/01/26, 12/17/26 |
| ESPN scoreboard | https://site.api.espn.com/apis/site/v2/sports/basketball/mens-college-basketball/scoreboard | 12/17/26 |
| ESPN summary | https://site.api.espn.com/apis/site/v2/sports/basketball/mens-college-basketball/summary | 12/17/26 |

## How to run
The Torvik site blocks downloads from code, so the CSV was saved by hand. Dated copies are `raw/torvik_2026-12-17.csv`.

Open the notebook in Google Colab, then Runtime > Restart session and run all. It saves raw files to `raw/` and builds `acc.db`.

## Database tables
`teams`, `team_crosswalk`, `ratings`, `games`, `team_games`, `player_games`

## API
Live address: https://marluc.pythonanywhere.com (interactive docs at `/docs`)

- `/teams`
- `/teams/{team}`
- `/games?date=YYYY-MM-DD`
- `/matchup?a=...&b=...`
- `/leaders?stat=points|rebounds|assists|steals|blocks`

## Reflection
At the end of the notebook (Section 7).

## Presentation
Video: https://drive.google.com/file/d/1Iv9GRq7_jmtyLW7aSoWXetU3YYdjaZdi/view?usp=sharing

Slides: (https://1drv.ms/p/c/94062340b0ad9c4b/IQBeqB9PHtubTbL0UjGoYnilAdIQkIse1bPOQJFm65O_dO4)
