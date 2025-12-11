SmartSpend — Personal Finance & Budgeting Dashboard

A modern, AI-powered personal finance dashboard that helps users automatically track expenses, categorize spending, understand their budget, and stay financially healthy — built using v0.dev and deployed on Vercel.

🔗 Live Dashboard:
https://v0-new-chat-delta-eight-47.vercel.app/dashboard

🚀 Overview

SmartSpend is designed to help users understand their real financial habits by showing:

How much they spend

Where they spend

Whether they are on track with their monthly budget

What categories they are overspending in

How overspending in one area affects the rest of their budget

The UI is clean, intuitive, and built from the ground up using v0.dev, with customizable cards, charts, and categories.

🎯 Core Features
1. Monthly Budget Overview

Shows user’s total budget vs total spending.

Simple bar/line charts that clearly show:

Allocated budget

Actual spend

Remaining budget

2. Category-Wise Spend Tracking

Displays budget allocation across categories (Food, Rent, Travel, etc.).

Visual indicators for:

Overspending (graph turns red)

Staying within budget (graph turns green)

3. Dynamic Budget Rebalancing (Inspired by Stock Charts)

When a user overspends in one category, all other categories automatically rebalance.

Users can see how overspending affects their entire month’s budget.

4. User-friendly Graphs

The graphs are designed to be simple and easy to understand, inspired by stock charts:

Clear "Allocated Budget" vs "Actual Spend"

Visual overspending warnings

Clean category bars

5. Fully Responsive UI

Works seamlessly on desktop, tablet, and mobile.

🛠️ Tech Stack
Frontend

v0.dev

React / Next.js (via Vercel export)

TailwindCSS

Recharts (for graphs & visualizations)

Backend (Upcoming)

Planned backend tech:

Node.js + Express / FastAPI

PostgreSQL / Supabase

Account Aggregator (AA) integration for bank statements

ML Models for:

Transaction categorization

Spend prediction

Budget rebalancing

Behavioral spending pattern analysis

🧠 AI & ML Components (In Development)
1. Transaction Categorization Model

Classifies UPI/card transactions into categories using:

VPA patterns

SMS transaction messages

Merchant names

Recurrence patterns

MCC codes

Past user behavior

Models:

Logistic Regression

Random Forest

BERT embeddings (future version)

2. Budget Prediction & Rebalancing Model

Forecasts monthly spending and adjusts category budgets dynamically.

3. User Spend Pattern Model

Learns user habits using:

Past AA statements

Recurrence

Daily/weekly cycles

This enables features like:

“You are likely to overspend on Food this month”

“Reduce Shopping by ₹500 to stay on track”

Upcoming Features

Full backend integration

Plaid-like Account Aggregator onboarding

ML-powered expense classification

Smart alerts for upcoming overspend

Goal tracking (e.g., saving for trips)

More intuitive graph styles

🤝 Contributions

Contributions are welcome!
Feel free to open an issue or submit a PR.

🧑‍🎨 Credits

Designed with v0.dev

Developed & maintained by Aryaman Dubey
