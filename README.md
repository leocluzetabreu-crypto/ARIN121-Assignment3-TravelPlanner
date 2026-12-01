# ARIN121-Assignment3-TravelPlanner

## Purpose

An AI travel planning assistant for travellers who want help deciding where to go, building a day-by-day itinerary, and adjusting that itinerary as plans change. The assistant is defined entirely by its system instructions and runs in the Google AI Studio Playground. (ARIN 121, Assignment 3.)

## Files

| File | Contents |
|------|----------|
| `system-prompt.md` | The complete current system prompt. Paste it into **System instructions** in Google AI Studio Playground. |
| `development-log.md` | Each development cycle: the issue, the revision, the test results, and the decision. |
| `README.md` | This guide. |

The original Assignment 2 prompt is preserved in the commit history: see the commit **"Preserve Assignment 2 starting prompt"** on `main`. The menu and the new activity were developed on the `conversational-features` branch and merged into `main` through a pull request.

## How to use it

1. Open a new chat in Google AI Studio Playground and paste the contents of `system-prompt.md` into **System instructions**.
2. Send a general message such as *"Hi, can you help me with a trip?"*. The planner displays its menu:

   > How can I help with your trip?
   > 1. Plan a new trip
   > 2. Revise my itinerary
   > 3. Help me choose a destination

3. Choose an activity with its **number** (`3`), its **name** (`Help me choose a destination`), or **your own words** (`I can't decide between Lisbon and Barcelona`). A clear request such as *"Plan 4 days in Tokyo"* starts the matching activity directly, without the menu.

## Features

| Activity | What it does |
|----------|--------------|
| **1. Plan a new trip** | Asks only for missing details (destination and number of days), clarifies ambiguous places such as "Kingston", and builds a morning/afternoon/evening itinerary. |
| **2. Revise my itinerary** | Changes only the day or activity you name and adds a "What changed" summary. |
| **3. Help me choose a destination** *(new in Assignment 3)* | A multi-turn activity. You name two or three destinations and up to three priorities (for example, budget, weather, food). The planner shows a comparison table and a provisional recommendation, then asks whether anything still concerns you. It uses your answer to reweigh the options (up to two rounds), gives a final recommendation, and offers to plan the trip. |

Across activities:
- **Switching activities:** ask for another activity at any time (*"Actually, let's just plan the trip"*). The planner confirms the switch and carries forward what you already told it (destinations, dates, budget, interests), listing those details in one line instead of asking again.
- **Side questions:** ask a quick related question mid-activity and the planner answers briefly, then returns to the unfinished step.
- **Budget-aware planning:** cost estimates per activity (in two currencies if needed), a category breakdown, daily and trip totals, and a check against your budget.
- **Bad-weather backups:** an indoor "Backup if the weather is poor" option for every outdoor day.
- **Application boundaries:** briefly declines requests unrelated to travel planning.

## Limitations

- Prices, costs, and weather are general estimates from the model, not live data. The planner cannot check availability or make bookings.
- The destination comparison is limited to three candidates and up to two refinement rounds, to keep the conversation focused.
- Responses can vary between runs, so important behaviours should be retested after any prompt change (see `development-log.md`).
