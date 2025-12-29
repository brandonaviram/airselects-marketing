# CLAUDE.md - AirSelects Marketing Site

## Project Overview

This is the marketing landing page for **AirSelects** - a photo gallery sharing service designed for photographers who want to deliver their work in a more professional way than traditional file-sharing links.

**Live App**: https://app.airselects.com
**Status**: Currently in beta

## Tech Stack

- **Pure HTML/CSS/JavaScript** - No frameworks or build tools
- **Google Fonts**: DM Sans (body) and Instrument Serif (display)
- **External Services**:
  - Tally.so for early access signup forms
  - Vercel for deployment (inferred from .gitignore)

## Project Structure

```
airselects-marketing/
├── index.html          # Main landing page
├── css/
│   └── landing.css     # All styles (CSS variables, responsive design)
├── images/
│   ├── AIR-LOGO.png    # Logo/favicon
│   └── landing_image.png  # Hero section product screenshot
└── .gitignore          # Excludes .vercel directory
```

## Design System

### Color Palette (CSS Variables)
- **Background**: Dark warm palette (`#0d0c0b`, `#161514`, `#1e1d1b`)
- **Text**: Light warm tones (`#f5f3f0`, `#a8a5a0`, `#6b6966`)
- **Accent**: Golden/amber (`#e8a84c`)

### Typography
- **Display font**: `Instrument Serif` - Used for headlines
- **Body font**: `DM Sans` - Used for body text and UI

### Spacing Scale
Uses CSS custom properties: `--space-xs` through `--space-3xl`

### Responsive Breakpoints
- `900px`: Tablet - single column layouts
- `600px`: Mobile - stacked forms and trust badges

## CSS Conventions

### Naming
Uses BEM-like methodology:
- Block: `.hero`, `.compare`, `.steps`
- Element: `.hero__headline`, `.compare__card`
- Modifier: `.compare__card--before`, `.compare__card--after`

### Layout
- `.container` class for max-width centering (1200px default)
- `.container--narrow` for text-heavy sections (680px)
- CSS Grid for multi-column layouts
- Flexbox for navigation and smaller component layouts

## JavaScript

Minimal vanilla JavaScript for scroll-triggered animations using IntersectionObserver. No external dependencies.

## Page Sections

1. **Navigation** - Fixed header with logo and sign-in link
2. **Hero** - Headline, subhead, CTA button, product screenshot
3. **Compare** - Before/After cards showing value proposition
4. **Steps** - "How it works" three-step process
5. **Trust** - Security and feature badges
6. **Identity** - Emotional appeal to target audience
7. **CTA** - Final call-to-action
8. **Footer** - Logo and tagline

## External Links

- Sign In: `https://app.airselects.com/signin`
- Early Access Form: `https://tally.so/r/mZMbPo`

## Development Workflow

### Local Development
Simply open `index.html` in a browser - no build step required.

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Or just open index.html directly in browser
```

### Deployment
The site is deployed via Vercel. Push to main branch to trigger deployment.

## Key Conventions for AI Assistants

1. **Keep it simple** - This is a static site with no build tools. Don't introduce unnecessary complexity.

2. **Maintain the design system** - Use existing CSS variables for colors, spacing, and typography. Don't hardcode values.

3. **Follow BEM naming** - When adding new CSS, follow the existing `.block__element--modifier` pattern.

4. **Preserve brand voice** - Copy should be warm, confident, and speak to creative professionals who value craft.

5. **Mobile-first responsive** - Test at 600px and 900px breakpoints.

6. **No external JS dependencies** - Keep JavaScript minimal and vanilla.

7. **Image optimization** - Keep images optimized for web. Use descriptive alt text.

8. **Accessibility** - Maintain semantic HTML, proper heading hierarchy, and sufficient color contrast.

## Target Audience

Photographers and creative professionals who:
- Take pride in their craft
- Want a more professional way to share work with clients
- Currently use Dropbox/Google Drive but find it impersonal
- Value the delivery experience as part of their brand
