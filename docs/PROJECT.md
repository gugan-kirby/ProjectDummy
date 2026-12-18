# Personal Assistant: Project Overview

A personal assistant app that tracks everything in my day: money, bike, health,
work hours, learning, tasks and more, in one place, on both laptop and phone.

Started: 18 December 2026. Status: **planning**, no code yet.

## Why

A lot runs in parallel (office work, freelance, job hunt, N'LESS, bike, health,
learning) and none of it is tracked in one place. Separate apps exist for
expenses, bike mileage or water, but they do not talk to each other. This app
puts it all together so I can see where my money, time and energy actually go,
for example:

- "Freelance brought in ₹X this month, but tea and snacks cost ₹Y."
- "The bike's cost per km went up compared to last month."
- "Worked 60 hours this week and skipped the gym 4 times."

## Decisions made

| Decision | Choice | Date |
|---|---|---|
| Platform | One web app, usable in any laptop browser and installable on the phone home screen (PWA). No separate Android/iOS app. | 2026-12-18 |
| Hosting | Online, on free tiers (for example Vercel + a free Supabase database), behind my own login. Cost ₹0 for personal use. | 2026-12-18 |
| Scope | Everything in the feature list below, built in small releases, not all at once. | 2026-12-18 |

## Core idea: one entry model

Almost everything I want to track has the same shape: **a time, a category, and
sometimes an amount or a number.**

- "Tea ₹15"
- "Water 500 ml"
- "Petrol ₹300 at 12,450 km"
- "Gym 1 h"

So the app is built around one fast logging system. Each area is a set of
categories plus its own reports. Logging must take about 3 seconds: one-tap
buttons for frequent things (water, tea) and a quick-add box.

## Direction: a talking assistant, Jarvis-style (proposed 2026-12-18)

I want it to feel like Jarvis from Iron Man, not like a plain tracker app. In
practice that means:

1. **Talk to it, it talks back.** Voice or text, in normal sentences. "How much
   did I spend on tea this month?" gives a spoken answer.
2. **It knows everything I log** and can answer any question about it.
3. **It speaks up first:** morning briefing, "mileage dropped 8% this month",
   "oil change due in 200 km", "client payment pending 10 days", "no water
   logged since 2 pm", sent as phone notifications.
4. **It does things:** logs entries, sets reminders, later drafts emails and
   looks things up.

What this changes: the chat and voice become the main way to use the app (not
module 8 at the end). Dashboards stay for charts and history.

Limits:
- Voice is push-to-talk (tap the mic). A web app on the phone cannot listen in
  the background, so no always-on wake word.
- The app gets its own name, since the repo is public and "JARVIS" belongs to
  Marvel.
- The "brain" (language model) is the one part that is not free. See open
  questions.

## Full feature list

### 1. Money
- Daily spending by category: tea, snacks, food, petrol, bike, outings,
  hospital, etc.
- Income: salary, freelance client payments.
- Totals per day, week, month and year; this month vs last month.
- GPay: Google Pay has no API to read personal payments. Options: manual
  quick-add, or reading bank SMS automatically (Android only).

### 2. Bike
- Fuel log: litres, cost and odometer reading at each fill-up.
- Mileage (km/l) and km travelled calculated automatically, per day, week,
  month and year.
- Mileage drop alerts compared with the previous month.
- Oil change and service log, with reminders ("oil change due in 300 km").
- Petrol spend and maintenance spend.

### 3. Health and body
- Water intake.
- Meals and snacks (and what snacks cost).
- Workouts and gym.
- Hospital visits and health notes.

### 4. Time and work
- Working hours split into office work, freelance work and personal work.
- Freelance clients: what each paid, what is still pending.

### 5. Life
- Travel, outings, friend outings, with costs linked to Money.

### 6. Growth
- Learning, self-improvement, communication practice, with streaks.

### 7. Tasks and follow-ups
- Tasks with a next action and a due date.
- N'LESS client leads: status, last contact, next follow-up.
- Job hunt: applications, stage, interviews, when to check back.
- Daily brief: overdue, due today, gone quiet.

### 8. Smart chat
- Type in plain language, for example "tea 15, petrol 300 at 12450 km", and it
  logs both entries.
- Later: drafts emails, answers "what's slipping?".
- Uses a paid language API, billed per use (expected to be small for one person).

## Proposed build order

1. **v1 (about 1 to 2 weeks):** quick logging, Money (spend and earn), Bike
   (petrol, mileage, km), daily and monthly dashboard on the phone.
2. **Use v1 daily for 2 weeks.** Whether I keep logging decides what comes next.
3. Then one module at a time: Health, Time and work, Growth, Tasks and
   follow-ups, Smart chat.

Not yet confirmed. See open questions.

## Assessment

**Strengths**
- Solves a real, daily problem.
- Cross-area insights that no single existing app gives.
- Strong portfolio piece: a real full-stack app with a smart chat layer, used
  every day.
- Fully owned: no ads, no subscriptions.

**Risks**
- Scope is huge (roughly 8 apps). Building everything before using any of it
  will stall. Mitigation: small releases.
- Logging fatigue: most people stop tracking by week 2. Mitigation: 3-second
  logging, one-tap buttons, smart chat.
- Competes for time with the job hunt and N'LESS client work.

## Open questions

1. **Which brain?** (asked 2026-12-18, not answered yet)
   - A. Paid language API: best understanding of Tamil-English mixed and casual
     messages, smartest answers; roughly ₹200–800 a month depending on use.
     (Recommended.)
   - B. Free tier, for example Google Gemini free plan: ₹0, daily limits, data
     may be used for training.
   - C. Model running on the Mac: free and private, slower, less smart, only
     works while the Mac is on.
2. Phone: Android or iPhone? Decides what can be automatic (bank SMS for
   payments, steps and workouts) versus logged by hand.
3. Is the v1 scope and build order OK, now that voice and chat move to the
   center?
4. Project name (the repo is still called ProjectDummy; the app needs its own
   name instead of "JARVIS").
5. Tech stack details (framework, database, auth) to be proposed after the
   questions above are answered.
