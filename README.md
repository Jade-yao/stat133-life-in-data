# Your Life in Data

*STAT 133 (Concepts in Computing with Data), UC Berkeley, Fall 2026 — Project 3 · Yao Yao*

## Question
**When am I most active on Instagram, and which month was I most nocturnal?** More broadly: what could a platform infer about me from my own activity export?

## Data
My personal Instagram data export (nested JSON of liked posts and other activity). The raw export is **not** included in this repository, for privacy.

## Findings
- **Schedule:** I'm active in the morning and from 7–10 p.m., and asleep from 1–5 a.m.
- **Habits:** I stay up later in summer, with night-time likes appearing only from June to September 2026, and I never liked posts during STAT 133 lecture.
- **What the data can reveal:** my time zone, my housing search near UC Berkeley, which friends I interact with most, and which colleges I've looked at.
- **Easiest to get wrong:** guessing my plans from accounts I liked only once or twice. The data shows *what* I did, not *why*.

![When I like posts on Instagram, by month and time of day](project_files/figure-revealjs/p2-e-1.png)

## Methods
R: `jsonlite` to parse nested JSON, `tidyverse` + `lubridate` for time-zone handling and time-of-day binning, `gt` for tables. The report is a Quarto reveal.js slide deck.

📊 **[View the slides](https://YOUR_GITHUB_USERNAME.github.io/stat133-life-in-data/project.html)** · Source: [`project.qmd`](project.qmd)
