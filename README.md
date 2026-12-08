# TripSplit

A mobile-first group trip planner with multi-stop routes, shared expenses and automatic settlement. Built for the GDG IIT Patna x Hack2Skill PromptWars hackathon.

**Live site:** (add your URL here)

## Chosen challenge
TripSplit: a collaborative group trip planner with multi-stop routes and smart expense settlement.

## Approach
Keep all money logic in small, deterministic functions (`split`, `calc`, `settle` in `index.html`) and keep the interface simple enough to add an expense in a few taps on a phone.

## Assumptions
- Dates are whole days; a person is "on the trip" from their join date to their left date, inclusive.
- Anyone can edit the route and add expenses; only the Admin can mark people as left, include off-trip people in an expense, and close the trip.
- Data lives in the browser (localStorage), so there is no cross-device sync yet.
- The "Viewing as" switcher at the top of the page lets a reviewer try Admin and Member roles on one device.

## Features
- Create a trip (name, origin, destination, dates, currency) with a join code
- Roles: Trip Admin and Member
- Join mid-trip (join date recorded) and mark people as left
- Route with any number of stops: add, edit, delete, reorder, insert in the middle
- Travel mode for every leg (car/cab, bus, train, flight, bike, walking)
- Stop arrival/departure, stay duration and notes
- Expenses: equal or exact split, six categories, fixed (pre-booked) costs
- Live running balances
- Summary: total, per-person spend, paid vs. consumed, category chart, day-wise chart
- Settlement plan with minimised payments

## How the logic works
- **Money is stored as whole paise (integers)**, never floats.
- **Rounding:** an equal split gives everyone the floor share, then the leftover paise go one each to the first people. Splits always add up exactly to the total. Exact splits must match the total or the expense is rejected.
- **Late joiners / early leavers:** when you pick an expense date, only people who were on the trip that day are ticked. Others are disabled. Only the Admin can tick them to include them explicitly.
- **Payer in the split:** net = paid - own share, so nobody owes themselves.
- **Settlement:** compute each person's net balance, then repeatedly match the largest debtor with the largest creditor. This cancels circular debts (A to B to C to A) and uses at most n-1 payments.
- All calculations are plain deterministic code. No AI is used for money.

## Tech stack
Plain HTML, CSS and JavaScript in one file. Data is saved in the browser (localStorage).

## Setup
Open `index.html`, or deploy the folder on Vercel / Netlify. No environment variables or API keys are needed.

## Known limits
Data is stored per browser, so there is no cross-device live sync yet.

## Declaration
Built during the event window with AI assistance (Claude by Anthropic).
