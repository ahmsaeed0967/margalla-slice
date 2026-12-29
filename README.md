# Margalla Slice

A small React website for a made-up pizza place near FAST-NUCES Islamabad. It was made for a web programming assignment. It is a demo only: no real order is sent and no payment is taken.

![Home page](docs/home.jpg)

## What it does

- Menu with search, category filter, sorting and "available now only". The choices stay in the address bar, so Back and refresh keep them.
- A page for each item
- Basket saved in the browser, so it is still there after a refresh
- Delivery or pick-up, with a flat fee for each area and a minimum of Rs. 800 for delivery
- Checkout form with checks, then a confirmation page
- Demo controls to test a loading failure, changed stock and an empty menu

![Menu page](docs/menu.jpg)

## Built with

React 19, React Router, Vite and plain CSS.

## Run it

```bash
npm install
npm run dev
```

Run the tests for the delivery rule with `npm test`.

## Folders

| Folder | What is inside |
|---|---|
| `src/pages` | Home, Menu, Item, Basket, Checkout, Confirmation, About |
| `src/components` | Shared parts such as cards, filters and the order summary |
| `src/rules` | Basket, delivery minimum, size and stock rules |
| `src/context` | Menu and basket state |
| `src/data` | Menu items and delivery areas |

## Photos

Most photos are from Unsplash. The links are in [PHOTO-SOURCES.txt](src/assets/menu/PHOTO-SOURCES.txt).
