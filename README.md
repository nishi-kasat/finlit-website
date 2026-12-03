# Finlit — Finance for Women Workshop

A single-page landing site for "Finance for Women," a one-day financial literacy workshop aimed at helping women build confidence around money, investing, and financial independence.

## Technical overview

The entire site is a single static `index.html` file — no build tooling, package manager, or framework. All styling is inline `<style>` CSS and all interactivity is inline vanilla JavaScript at the bottom of the page.

## Purpose

The page promotes and sells seats to an in-person workshop. It communicates what the workshop covers, who it's for, and lets a visitor book a seat and pay for it.

## Core functionality / sections

- **Nav bar** with sticky positioning, a mobile hamburger menu toggle, and anchor links to on-page sections.
- **Hero section** stating the workshop's date, time, venue, and price, with a "Book Your Seat" call to action.
- **Why This Workshop** section listing the motivations/benefits (e.g. "Manage Money Confidently," "Create a budget without sacrificing your lifestyle," "Build an Emergency Fund," "Understand investments without complicated jargons," "Avoid financial mistakes and scams," "Plan for retirement and long term goals," "Become financially independent," "Ways to create Passive income"), alongside a booking card.
- **Booking/payment card** embedded directly in the page, which loads the Razorpay payment button script (https://checkout.razorpay.com/v1/payment-button.js) with a data-payment_button_id to handle payment.
- **What You'll Learn** section with six curriculum modules: Money Mindset & Financial Independence, Savings & Emergency Planning, Understanding Investments, Insurance & Retirement Planning, Debt Management & Fraud Prevention, and Bonus Insights.
- **Who Should Attend** section listing target audiences: Homemakers, Working Professionals, Entrepreneurs & Business Owners, Young Women Starting Their Careers, Mothers Planning Their Family's Future, and Women Seeking Financial Independence.
- **Trust bar** highlighting secure payment, instant confirmation, limited seats, and lifetime value.
- **Final call-to-action** section repeating date/venue/price with another booking link.
- **Footer** with brand blurb, quick links, contact details (phone and email), and social links (Facebook, Instagram, website).

A small inline script also handles the mobile menu toggle and a scroll-reveal animation (via `IntersectionObserver`) for cards and list items as they enter the viewport.

## Technology stack

- Plain HTML5, CSS3 (custom properties, flexbox, CSS grid), and vanilla JavaScript — no frameworks or bundlers.
- Google Fonts (Poppins, Manrope, Caveat), loaded via `<link>` tags.
- Razorpay Payment Button script for checkout.
- Google Tag Manager and Meta (Facebook) Pixel snippets for analytics/tracking.
- Images hosted externally on ibb.co.

## Project structure

```
finlit-workshop-website/
└── index.html   # The entire site: markup, styles, and scripts
```

## Running locally

Since this is a static single-file site with no dependencies, you can view it by simply opening the file in a browser:

```bash
git clone https://github.com/nishi-kasat/finlit-workshop-website.git
cd finlit-workshop-website
open index.html   # macOS; use `xdg-open` on Linux or just double-click on Windows
```

Or serve it with any static file server, e.g.:

```bash
python3 -m http.server 8000
```

then visit `http://localhost:8000`.

## Deployment

The site is deployed on [Vercel](https://vercel.com) as a static site. Live URL: [finance-for-women-psi.vercel.app](https://finance-for-women-psi.vercel.app).
