# Cosmo Vitals — Crew Health Monitoring

**NASA Space Apps Challenge 2026 · Collaborative hackathon project · Muhammad Umair & Urwa Usman**

[![Real Cosmo Vitals dashboard](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/cover.jpg)](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/)

**[Open the interactive project gallery — 28 real screenshots](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/)** · [Official Space Apps project](https://www.spaceappschallenge.org/2026/find-a-team/cosmo-vitals/?tab=project) · [GitHub profile](../README.md)

## Project artwork

[<img src="https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/concept-art.jpg" width="300" alt="cosmo-vitals concept artwork">](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/)

UM Technology concept artwork. The company owner credit does not replace the collaborative project credit; Cosmo Vitals was created by the team.

[View the interactive showcase and detailed testing scope](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/#validation)

## The challenge

Long-duration space missions put crews in demanding environments. Changes in sleep, stress, movement and other wellbeing indicators may be subtle. Cosmo Vitals explores a lightweight daily monitoring experience that makes changes easier to record and review, without presenting fictional readings as a medical diagnosis.

The project was created collaboratively for the 2026 NASA Space Apps Challenge. We designed a browser-based crew check-in and dashboard, using AI-assisted development to support implementation. The team's project entry was listed as a local nominee, not a global winner.

## The product experience

| Feature | What the user sees |
| --- | --- |
| Crew Health Terminal | Start or resume a fictional mission; optionally load sample mission entries. |
| Daily check-in | Ten sliders across five wellbeing domains, with a radar chart that updates with the input. |
| Dashboard | Individual scores, daily trend views, readable status indicators and a comparison with a recent average. |
| Interactive body map | Front and back views; select a body location and record discomfort severity. |
| Longitudinal trends | Overall view plus five separate trends for sleep, mood, muscle pain, balance and symptoms. Missing days appear as a gap. |
| Weekly reports | Compare two weeks and review summaries, observations and recorded check-ins. |
| Streaks & badges | Visual feedback for check-in consistency and mission milestones. |
| Mobile experience | Responsive navigation, compact dashboard, check-in, body map, reports and badges. |

## How the workflow fits together

**Start or resume session → Check in → Review radar and trends → Log body-map observations → Compare weekly summaries.**

The dashboard groups the five wellbeing areas into a single health shape, supporting both a quick overview and a closer review of individual categories. The feature set connects daily self-reporting to changes over time. The sample data in the gallery is entirely fictional.

| Daily health check-in | Body map |
| --- | --- |
| [![Check-in screen](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/Screenshots/04-check-in.png)](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/) | [![Front body map](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/Screenshots/07-body-map.png)](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/) |

## Technical implementation

- React, TypeScript and TanStack Start.
- Tailwind CSS and responsive UI components.
- Recharts for radar and longitudinal trend charts.
- Browser-local storage for sample entries.
- Vite and Vitest for development and automated testing.

The January 1, 2027 portfolio run captured all 28 views using a fictional crew member and sample entries. Nine automated tests passed in that local run. The official team's separate project description reports its own test count; neither is independent clinical validation. Mission and sensor scenarios are simulated.

## Responsible design & evidence

Cosmo Vitals is a hackathon prototype, not a medical device or a validated diagnosis system. Sample scores illustrate the interface, not any person's actual health. Source code remains private and any public source release would require review of team ownership and dependencies.

**[Browse all 28 screenshots with search, category filters and zoom](https://umair-cosmo-vitals-showcase.pro-bo-9779.chatgpt.site/)**

- [NASA Space Apps team entry](https://www.spaceappschallenge.org/2026/find-a-team/cosmo-vitals/?tab=project)
- [Application URL published by the team](https://support.mumair.site)
- [LinkedIn profile](https://www.linkedin.com/in/mumair-cyber-expert/)

[Back to Featured Projects](../README.md)
