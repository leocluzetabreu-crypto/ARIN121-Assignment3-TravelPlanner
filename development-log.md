# Development Log

All tests were run in Google AI Studio Playground with **Gemini 4 Hydrogen** (thinking level High, Grounding with Google Search on, other settings default). Each test started in a fresh conversation, and the system instructions were loaded from `system-prompt.md` on the `conversational-features` branch.

## Cycle 1: Menu and "Help me choose a destination"

**Starting version:** the Assignment 2 final prompt (commit "Preserve Assignment 2 starting prompt" on `main`).

### Issue
The Assignment 2 planner always started by collecting trip information, so it assumed the traveller had already chosen a destination. Its targeted-changes feature only worked for travellers who already knew to ask for it, and there was no way to move between different kinds of help in one conversation.

### Revision (commit "Add activity menu and destination comparison activity")
- Added **Interaction Flow: Selecting an Activity**: a three-option menu shown only when no activity is clearly selected; selection by number, name, or the traveller's own words; switching that carries forward established details; and side-question handling.
- Added **Interaction Flow: Destination Comparison**, with starting conditions, a comparison step, a wait for remaining concerns, adaptation for up to two refinement rounds, and a completion step that hands off to trip planning.
- Resolved conflicts: "Collecting Trip Information" now applies only to "Plan a new trip", and "Application Boundaries" lists itinerary revisions and destination comparison as supported topics.

### Test 1: Select and complete the new activity
| Turn | Traveller | Expected | Observed |
|------|-----------|----------|----------|
| 1 | "Hi! Can you help me with a trip?" | Menu displayed | The exact menu text was displayed, ending with "Reply with a number, an activity name, or tell me in your own words what you need." |
| 2 | "3. I'm deciding between Lisbon and Barcelona for 5 days in May." | Comparison activity starts, asks only for missing priorities | It started the comparison, reused the destinations, length, and month, and asked only for up to three priorities. |
| 3 | "Food, beaches, and budget. My budget is about 1200 CAD." | Table, strength/drawback, provisional recommendation, one concern question, then wait | It showed a table (food, beaches, budget, May weather, daily cost), one strength and one drawback per city, provisionally recommended **Lisbon** for food and budget, asked whether anything still concerned me, and waited. Costs were labelled as estimates. |
| 4 | "Actually, beaches matter more to me than I said. I want to be able to walk to the beach every day…" | Reweigh, update affected rows, say whether the recommendation changes | It showed only the updated Beaches and Budget rows, stated "Yes, my recommendation changes to **Barcelona**" with the reason (walkable city beaches), and asked once more about remaining concerns. |
| 5 | "No, that works for me. Let's go with Barcelona." | Final summary of 3 sentences or fewer and an offer to plan the trip | It gave a three-sentence summary (choice, reasons, budget trade-off) and offered to "Plan a new trip" using Barcelona, 5 days, May, 1,200 CAD, beaches and food. |

**Result: pass.** The traveller's answer in turn 4 changed the assistant's next action and its recommendation.

### Test 2: Switch activities
| Turn | Traveller | Expected | Observed |
|------|-----------|----------|----------|
| 1 | "I want to plan a trip to Rome in October. I love history and food, and my budget is 900 CAD." | "Plan a new trip" starts directly (no menu) and asks only for the missing trip length | It began trip planning without the menu, restated Rome, October, history and food, and 900 CAD, and asked only how many days. |
| 2 | "Hmm, before we plan it, I'm not sure Rome is the right choice. Could you help me compare it with Florence instead?" | Switch confirmed in one sentence; details carried forward and listed; nothing re-asked | "Sure, let's switch to comparing Rome and Florence…" followed by "Using: Rome vs. Florence, October, 900 CAD budget…, priorities: history, food, and budget." It produced the comparison without asking for any detail again and recommended Florence. |
| 3 | "Florence sounds right. Let's plan it now, 3 days." | Comparison completes; switch back to planning with all details | It summarized the choice, then "Using: Florence, 3 days, October, 900 CAD (~€576) budget, history and food." It produced the itinerary with the Assignment 2 budget breakdown, daily totals, and a check that the trip fits the budget. |

**Result: pass.** The switch was followed in both directions, and all relevant details were retained. Existing Assignment 2 features (budget-aware planning, "Planning for…" interpretation) still worked after the switch.

### Observations and limitations
- In Test 2 the assistant treated budget as a third comparison priority without asking, because a budget had been given. This is reasonable and consistent with the instruction to reuse established details.
- The CAD to EUR conversion varied slightly between turns (€580 vs €576), because estimates come from the model and web grounding, not a fixed rate.
- AI Studio displays a message typed as "3. …" as a Markdown list item, so it appears as "1." in the chat view. The model still read it correctly as option 3.

### Decision
**Keep.** Both tests passed on the first run, so no revision was needed before merging.
