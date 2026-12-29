<a href="https://play.google.com/store/apps/details?id=innerland.v1"><img src="icon.webp" width="112" align="right" alt="Innerland's icon: a woman with mint-green hair and a golden star on her forehead."></a>

# How Innerland works

[Innerland](https://play.google.com/store/apps/details?id=innerland.v1) is an Android app for keeping habits. You write down a goal and the app plants it as a seed. Your habits water it. If you keep them up, the seed becomes a tree, and if you forget it for seven days, it dies.

I built it and published it on Google Play, where it has more than 500 downloads. The code is private, so this page explains how it's put together.

![A seed grows into a tree in five stages: seed at 0 points, sprout at 100, plant at 280, bloom at 500 and harvest at 800.](seed-to-harvest.svg)

## How a goal grows

1. **You plant a goal**, like reading a book a month. The free version has room for two.
2. **Your habits give you drops.** Each drop fills 5% of the seed's water.
3. **At 90% it can move to the next stage.** That costs suns, and you earn them with short practices, like a mantra or a breathing exercise, and by taking care of a seed several days in a row.
4. **The water runs out.** The first day without care costs 15% of it and the second costs 25% more. The phone warns you after one day, two days and five days.
5. **On the seventh day the seed dies.** You can also mark a habit as deadly. If you do it once, the seed it belongs to dies right there.

<p>
<img src="seedbed.webp" width="32%" alt="The home screen, with a goal planted as a seed, its water and its points.">
<img src="habits.webp" width="32%" alt="The habits screen, with one seed for reading a book a month and another for saving money.">
<img src="journal.webp" width="32%" alt="The journal, next to the Architect, the character who reads what you write.">
</p>

## Four decisions

### The mentor has to quote you

A character called the Architect reads your journal and answers in two to four sentences. It's told to quote something you wrote, to say so when your words and your habits don't match, and to question progress that only happens on paper. What it looks for changes with the days you've been writing: honesty in the first three, patterns during the first week and real change by the end of the month.

### Three characters, three jobs

The Architect reads the journal. The Oracle talks with you and reads the tarot, with its 78 cards. The Secretary knows your goals and your habits, and helps you plan the day.

### If one AI model doesn't answer, another one does

Every request goes to a list of three models, starting with the cheapest. Each one gets 15 seconds. If it fails or takes longer, the next one takes over.

### Few ads, and no banners

People who don't pay see one full-screen ad every twelve actions. They can also choose to watch a video and earn a sun, up to five times a day. Subscribers see no ads. Subscriptions and packs of suns are paid through Google Play.

## 74 days from the first version to Google Play

| 2026 | What happened |
|---|---|
| January 8 | I save the first version. The app is called Shade |
| January 12 | It talks to an AI for the first time |
| January 16 | Now it's called Manifest Oh |
| January 21 | The seeds and the rewards arrive |
| January 30 | Now it's called Innerland, and the name stays |
| February 23 | It speaks Spanish and English |
| March 23 | It's published on Google Play |

## What it's made with

React 19, Vite and Tailwind. Capacitor turns the web app into an Android app. Firebase for accounts, database and server functions, Gemini for the AI, and Google Play for the payments.

Innerland also has [an ad that is a web page](https://github.com/pedroaulestia/ads-from-code). The plant in the drawing above comes from there.

[My portfolio](https://pedro-aulestia.web.app) · [LinkedIn](https://www.linkedin.com/in/pedro-aulestia-391b03183)
