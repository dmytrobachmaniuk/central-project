# Hotel Central website

The website of the Central and Mono hotels and their restaurants in Rivne, Ukraine. Live at [central-rivne.com.ua](https://www.central-rivne.com.ua/).

## What is inside

- Pages for both hotels, both restaurants, the conditions of stay and the «About» section.
- Room booking for each hotel through the Servio reservation widget.
- Two languages, Ukrainian and English, switched in the header; the choice is kept between visits.
- A responsive layout for phones, tablets and desktops.

## Stack

React 19, React Router 7, Vite, SCSS, i18next.

## Run it locally

```bash
npm install
npm run dev
```

Booking needs the hotel's Servio company key. Put it in a `.env` file in the project root:

```
VITE_SERVIO_COMPANY_KEY=<the key>
```

## Build

```bash
npm run build
```

The result goes to `dist/`.

## Structure

```
src/
  pages/       one folder per page
  sections/    the sections pages are built from
  layouts/     reusable blocks for hotels and restaurants
  components/  header, footer, room cards, popups
  i18n/        ua.json and en.json with all texts
  styles/      shared SCSS
  utils/       helpers, the language switcher
```

## Rights

The code is by Dmytro Bachmaniuk. Photos, texts and logos belong to the hotel and are not free to reuse.
