# PoshanPlate Canteen

A canteen/cafeteria version of PoshanPlate. Customers see the menu, pick a dish, see healthier swap suggestions with price and score gain, place an order, and get a bill with the PoshanPlate feedback QR. Admins manage recipes and read feedback, with negative feedback highlighted first.

Status: planning. No app code yet. The original PoshanPlate Voice site and repo stay untouched.

## Screens

Customer UI (phone-first, QR target):

1. Menu - today's canteen menu, each dish with price and Poshan score, veg/non-veg filter
2. Dish - tap a dish, see suggested healthier swaps in the same food group, each with its price and score gain (for example +8 score, same price)
3. Order - picked items, total price, place order (no online payment, pay at the counter)
4. Bill - order summary, total, and the PoshanPlate feedback QR at the bottom

Admin UI (owner sign-in):

5. Recipes - add and remove recipes with ingredients, price, veg/non-veg tag
6. Feedback - all feedback listed, negative feedback on top and highlighted

Both UIs have a veg/non-veg filter.

## Data (Supabase free tier)

Tables: recipes, daily menu, orders, feedback. Reuse the IFCT ingredient data and the scoring model (protein, iron and fibre to a score out of 100, modelled and labelled as such).

## Reused from the current build

- Scoring engine and the 54-dish bank
- Same-group swap logic with veg/non-veg tags
- Feedback form and QR
- Overall look and layout

## New

- Order and bill flow
- Daily menu publishing
- Admin recipe add/remove
- Feedback dashboard with negative feedback first
- Per-dish prices

## Free tier only

GitHub Pages for the site, Supabase free tier for data and sign-in. No paid services. Voice assistant is left out of v1 and can come later.

## Honest limits

- The order is recorded; payment stays at the counter
- Supabase free limits are fine for a demo canteen
- All scores are modelled, not measured

## Build order

1. Data model and admin recipe manager
2. Customer menu and dish swaps
3. Order and bill with QR
4. Feedback dashboard
5. Polish and phone check

First to build: the data model and admin recipe manager, because every other screen reads from it.
