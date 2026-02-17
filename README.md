# Gymshark Home Page Recreation

A Next.js application that recreates the Gymshark.com home page with all UI components, sections, and styling.

## Features

- **USP Banner**: Auto-rotating promotional messages at the top
- **Header**: Navigation with logo, menu, search, wishlist, and cart icons
- **Hero Section**: Large video/image banner with call-to-action
- **Product Carousel**: Horizontal scrolling product cards
- **Video Banner**: Video section with overlay content
- **Footer**: Links, store selector, and social media icons

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
gymshark/
├── app/
│   ├── layout.tsx       # Root layout
│   ├── page.tsx         # Home page
│   └── globals.css      # Global styles
├── components/
│   ├── USPBanner.tsx
│   ├── Header.tsx
│   ├── HeroSection.tsx
│   ├── ProductCard.tsx
│   ├── ProductCarousel.tsx
│   ├── VideoBanner.tsx
│   └── Footer.tsx
├── types/
│   └── index.ts         # TypeScript interfaces
├── public/
│   ├── css/             # Extracted CSS files
│   └── media/           # Static assets (SVGs, fonts)
└── assets/              # Original Gymshark assets
```

## Components

All components are built with:
- TypeScript for type safety
- CSS Modules for scoped styling
- Next.js Image optimization
- Responsive design (mobile/tablet/desktop)

## Data Structure

The home page uses mock data extracted from the original HTML. To connect to a real API, update the data in `app/page.tsx`.

## Styling

Styles are extracted from the original Gymshark CSS files and organized into:
- Global styles in `app/globals.css`
- Component-specific styles in CSS Modules
- CSS variables for theming

## Build for Production

```bash
npm run build
npm start
```

## Notes

- Images and videos are loaded from external CDNs (cdn.shopify.com, assets.gymshark.com)
- The original CSS files are preserved in `public/css/` for reference
- All components are client-side rendered for interactivity
- The design matches the original Gymshark.com home page structure
