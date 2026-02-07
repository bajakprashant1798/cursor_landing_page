# Cursor Landing Page Clone

This is a recreation of the Cursor IDE landing page. It's basically just HTML and CSS, no fancy frameworks needed. Just thought it would be cool to rebuild the design from scratch.

## What I rebuilt

Here are all the sections that are on the page:

- Header - Navigation bar with logo and buttons
- Hero Section - The big headline with download button and hero image
- Trusted By - Shows logos of companies using Cursor
- Agents Section - Three sections talking about agents, autocomplete, and integration features
- Testimonials - Cards with quotes from people like Jensen Huang, shadcn, etc
- Frontier Section - Three cards showing different AI models and features
- Changelog - Mini changelog showing recent updates
- Team Section - About the Cursor research team
- Recent Highlights - Blog post previews section
- Call to Action - Download button at the bottom
- Footer - Links organized in columns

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
