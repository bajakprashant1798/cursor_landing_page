# Cursor Landing Page Clone

This is a recreation of the Cursor IDE landing page. It's basically just HTML and CSS, no fancy frameworks needed. Just thought it would be cool to rebuild the design from scratch.

## What I rebuilt

Here are all the sections that are on the page:

- Header - Navigation bar with logo and buttons
- Hero Section - The big headline with download button and hero image
<img width="1512" height="906" alt="Screenshot 2026-02-07 at 12 58 02 PM" src="https://github.com/user-attachments/assets/0df68975-96c8-4be9-a2ec-870746294b3f" />

- Trusted By - Shows logos of companies using Cursor
- Agents Section - Three sections talking about agents, autocomplete
, and integration features
<img width="1512" height="906" alt="Screenshot 2026-02-07 at 12 58 57 PM" src="https://github.com/user-attachments/assets/388fc08d-f63d-4073-a654-cdfd7078d960" />

- Testimonials - Cards with quotes from people like Jensen Huang, shadcn, etc
<img width="1512" height="906" alt="Screenshot 2026-02-07 at 12 59 28 PM" src="https://github.com/user-attachments/assets/95756bc6-fe51-4543-bb9c-4d45d8ad1929" />

- Frontier Section - Three cards showing different AI models and features
<img width="1512" height="906" alt="Screenshot 2026-02-07 at 12 59 44 PM" src="https://github.com/user-attachments/assets/e5bf8a16-f9a3-4bd1-b3a4-9bdfeeae61f0" />

- Changelog - Mini changelog showing recent updates
<img width="1512" height="906" alt="Screenshot 2026-02-07 at 1 00 01 PM" src="https://github.com/user-attachments/assets/ed73d8c7-87db-4676-985a-eab22b998673" />

- Team Section - About the Cursor research team
- Recent Highlights - Blog post previews section
<img width="1512" height="906" alt="Screenshot 2026-02-07 at 1 00 16 PM" src="https://github.com/user-attachments/assets/c0460acb-bfbc-4846-acae-b8141ac81451" />

- Call to Action - Download button at the bottom
- Footer - Links organized in columns
<img width="1512" height="906" alt="Screenshot 2026-02-07 at 1 00 29 PM" src="https://github.com/user-attachments/assets/448648a8-526f-426e-927a-1d4fe3c7d131" />


## Fonts and Colors

### Font

The main font used throughout the page is GeistSans with fallbacks to system fonts:

```
GeistSans, -apple-system, BlinkMacSystemFont, sans-serif
```

It basically tries to use GeistSans first, then falls back to whatever system font the device has.

### Colors

Here's the color palette used:

- Background: `#14120b` (dark brown-ish black)
- Text: `rgba(255, 255, 255, 0.87)` (off-white)
- Accent/Red: `#f54e00` (orange-red, used for links and highlights)
- Secondary Background: `#1b1913` (slightly lighter than main background, used for cards)
- Footer Background: `#1b1912` (dark background for footer)
- Faded Text: `rgba(237, 236, 236, 0.6)` (lighter gray for smaller text)
- Button Default: `#edecec` (light)

The overall vibe is dark mode with high contrast. The red accent color pops out nicely against the dark background.

## Quick Overview

The page uses CSS Grid for layouts and Flexbox for alignment.

All the styling is in `src/style.css` and that's it. No Tailwind, no SCSS, just vanilla CSS.

## How to run

You can either:

1. Just open `index.html` directly in your browser
2. Or if you have Node installed, run:
   ```
   npm install
   npm run dev
   ```

## View it live

You can check out the live version here: https://cursor-landing-page-kappa.vercel.app

