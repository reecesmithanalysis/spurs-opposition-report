# Opposition Report: Tottenham Hotspur (Premier League 2015/16)

A data-informed pre-match opposition report on Mauricio Pochettino's Tottenham Hotspur, written as if preparing for a fixture against them at the end of the 2015/16 season.

**📄 [Read the full report](https://reecesmithanalysis.github.io/spurs-opposition-report/)**

![Tottenham Hotspur pass network](pass_network.png)

## The brief

Act as the opposition analyst for a Premier League club and produce the pre-match pack for the next game against Spurs: how they play, where they are vulnerable, which players to stop, and a game plan the coaching staff can act on.

The analysis window is Spurs' **last 6 league matches** (vs Manchester United, Stoke City, West Bromwich Albion, Chelsea, Southampton and Newcastle United), to mirror a real preparation window. League-wide pressing comparisons use all 380 matches.

## Key findings

| Phase | Finding | How to use it |
|---|---|---|
| **In possession** | Centre-backs split, Dier screens, both full-backs push to halfway. A narrow, compact front five. | Space behind the full-backs and between the centre-backs once the ball is won. |
| **Out of possession** | 3rd most intense press in the league (PPDA 12.6), but only 19% of pressures in the attacking third. A wide mid-block trap. | Play through the centre or switch early. Going direct reduced their pressing most. |
| **Transitions** | 79% of turnovers happen in the opponent's half. 54% of fast attacks against them come through the middle, 31% behind Walker. | Win it and attack the central gap immediately. |
| **Set pieces** | Their biggest chance source: 3.59 xG and 4 goals in 6 games. 42% of corners target the near post. Opponents reached a teammate from 45% of corners against them. | Defend the near post, avoid fouls in your own half, use short corners against them. |
| **Key players** | Lamela (3.25 xA, 24 box entries) and Eriksen create; Kane (26 shots) and Alli (1.11 npxG+xA per 90) finish. | Close the right half-space, track Alli's late runs, keep Kane outside the box. |

## Visuals

| | |
|---|---|
| ![League PPDA](league_ppda.png) | ![Pressure map](pressure_map.png) |
| ![Transitions](transitions.png) | ![Corners](corners.png) |

![Key player threats](key_players.png)

## Method

- **PPDA:** opponent passes in their defensive 60% divided by tackles, interceptions and fouls in the same zone. Absolute values differ from some published figures because definitions vary, but every team is measured the same way.
- **Transitions:** open-play possessions with a shot within 15 seconds of the first on-ball action.
- **Set pieces:** shots attributed by the possession's play pattern; corners ending outside the width of the penalty area classed as short.
- **Players:** minutes from starting line-ups and substitutions; npxG excludes penalties; xA is the xG of shots assisted.
- **Limits:** six matches is a realistic preparation window but a small sample. Findings are tendencies to confirm on video.

## Tools

Python · pandas · [statsbombpy](https://github.com/statsbomb/statsbombpy) · [mplsoccer](https://github.com/andrewRowlinson/mplsoccer) · matplotlib · Jupyter

## Run it yourself

```bash
pip install statsbombpy mplsoccer pandas matplotlib jupyter
jupyter notebook opposition_report.ipynb
```

No login is needed: the notebook uses StatsBomb's free open data. The league-wide PPDA cell downloads all 380 matches and takes 10–20 minutes.

## Files

| File | Contents |
|---|---|
| `index.html` | The full report (served by GitHub Pages) |
| `opposition_report.ipynb` | All the analysis code |
| `*.png` | Exported visuals |

## Data

Data provided by Hudl StatsBomb, from the [StatsBomb open data repository](https://github.com/statsbomb/open-data).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="hudl-statsbomb-logo-reversed.png">
  <img src="hudl-statsbomb-logo-default.png" alt="Hudl StatsBomb" width="260">
</picture>

## About

**Reece Smith**: football analyst. MSc Football Science (Southampton Solent University), PFSA Level 1–3 Performance Analysis, and former volunteer analyst at Hemel Hempstead Town F.C.

[GitHub](https://github.com/reecesmithanalysis)
