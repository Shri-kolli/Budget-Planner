Android App Product Design – Plan-Based Life & Finance Planner
1. App Vision

Build an offline-first Android app that helps users plan long-term life goals (business, agriculture, career, trips, etc.) using time-based plans (threads), with clear separation between:

Planned budgets & actual expenses (current spending reality)

Savings plans (future financial goals using RD-style calculations)

Routines (daily/recurring actions and reminders)

The app is designed for middle-class users, prioritizing clarity, realism, and long-term planning over flashy charts.

2. Core Concepts (Mental Model)
2.1 Categories

Categories are only for grouping, not logic.

Default categories:

Business

Agricultural

Career

Trip

Users can create multiple plans under each category.

2.2 Plans (Threads)

A Plan represents one real-life goal and is visualized as a thread across real calendar dates.

Each Plan has:

Name

Category

Start date

End date

Description (optional)

From start & end dates, the app generates a real date-based timeline (not abstract “Month 1”).

3. Inside a Plan (Thread Structure)

Each plan thread can contain three independent but related things:

3.1 Plan Items (Activities / Phases)

A Plan Item represents a planned activity or phase in the plan.

Examples:

“Planting sugarcane (Day 1–5)”

“Manure application (Day 60)”

“Course fee payment”

“Hotel booking”

Each Plan Item has:

Title

Start date

End date (optional)

Planned budget amount

🔹 Budget rule

Budget means: “How much I am ready to spend for this activity”

Budgets are event-based, not monthly.

Budgets are added before spending happens.

3.2 Expenses (Actual Spending)

Expenses represent real money spent, logged after the activity/date.

Each Expense:

Is linked to a Plan Item

Has a date

Has an amount

Optional note

🔹 Expense rule

Expenses reduce the remaining budget of that Plan Item

Expenses never affect savings calculations

3.3 Routines (Action Planning)

Plans can have routine actions, which may or may not involve money.

Examples:

“Call farm worker every day at 10:00 AM”

“Study every morning at 7:30 AM”

Routine features:

One-time or recurring (daily / custom)

Time-based reminders

Linked to a plan

Additionally:

App supports standalone routines not linked to any plan

4. Budget Logic (Very Important)
4.1 What Budget Means

Budget = planned spending

Budget is attached to Plan Items

Budget does not mean savings

Budget is not monthly by default

4.2 Monthly Dashboard Budget Calculation

The Home Dashboard should show:

“How much budget is planned for THIS calendar month”

Calculation logic:

Take all plans

Find all Plan Items whose date range overlaps with the current month

Sum their budget amounts → Monthly Budget

Sum all expenses in the current month → Monthly Spent

Remaining = Monthly Budget – Monthly Spent

This gives a realistic monthly financial picture across all plans.

5. Savings Plans (Separate Engine)

Savings plans are NOT part of budgets.

5.1 What a Savings Plan Is

A Savings Plan represents a future financial goal, calculated like a bank RD.

Example:

Goal: ₹2.5 lakh

Target date: 6 months from now

Interest rate: 6% (user-changeable)

The app calculates:

Required monthly RD amount

Maturity amount

Withdrawal date

5.2 How Savings Plans Are Created

A Savings Plan can be added from inside any plan (context)

Pressing “Add Savings Plan” opens an RD calculator

Once saved, it becomes a global savings commitment

Savings Plan fields:

Linked plan (for context only)

Goal name

Target amount

Target date

Interest rate

Monthly RD amount (calculated)

5.3 Savings Dashboard (Global)

The app maintains a global Savings Dashboard showing:

Total monthly RD required (sum of all savings plans)

Upcoming withdrawal dates

Purpose-wise savings (Trip, Tractor, etc.)

🔹 Savings rules

Savings NEVER reduce plan budgets

Expenses NEVER affect savings

Savings engine is completely independent

6. Home Dashboard (Main Screen)

The Home screen shows three major sections:

6.1 Categories Overview

List of categories

Number of plans under each

Quick access to plans

6.2 Monthly Financial Snapshot

Aggregated across all plans:

Budget planned this month

Expenses this month

Remaining planned spend

6.3 Savings Overview

Total monthly RD commitment

Next upcoming savings goal

Link to Savings Dashboard

7. App Architecture Principles
7.1 Technical Stack

Language: Kotlin

UI: Jetpack Compose

Architecture: MVVM

Database: Room (offline-first)

No backend required initially.

7.2 Design Principles

Simple, readable code

No over-engineering

Clear separation of:

Budget engine

Savings engine

Routine engine

Schema designed to evolve safely

8. Development Phasing (Recommended)
Phase 1 – Core (Week 1)

Categories

Create Plan

Plan timeline with Plan Items

Add budgets & expenses

Monthly dashboard (budget only)

Phase 2 – Routines

Plan-linked routines

Standalone routines

Notifications

Phase 3 – Savings Engine

RD calculator

Savings plans

Savings dashboard

Phase 4 – Polish & Monetization

Premium features

Backup / sync

UX improvements

9. Key Rules (Non-Negotiable)

Budget ≠ Savings (never mixed)

Budgets are event-based, not monthly

Expenses happen after time passes

Dashboard aggregates by calendar month

App works fully offline

Code must stay understandable long-term

10. Goal of the App

Help users answer three daily questions clearly:

What am I planning to spend this month?

What have I actually spent?

Am I saving enough to reach my future goals?

✅ END OF SPEC