# Mintlify Landing Page Recreation

A pixel-perfect recreation of the Mintlify homepage, showcasing modern web design principles with clean HTML and CSS.

##  Project Overview

This project recreates the Mintlify landing page (https://mintile.netlify.app/) using vanilla HTML and CSS.

##  Sections Recreated

### 1. **Navigation Bar**
- Logo with brand name
- Navigation links (Resources, Documentation, Customers, Blog, Pricing)
- Action buttons (Contact sales, Start for free)
- Fully responsive with hover effects

### 2. **Hero Section**
- Prominent badge with "NEW" indicator
- Main headline and subheading
- Email capture form with call-to-action button
- Dashboard preview image with glassmorphic styling

### 3. **Company Logos Section**
- Grid layout displaying partner/customer logos
- 4-column responsive grid
- Hover effects on logo elements

### 4. **Features Section**
- "Built for the intelligence age" header
- 2-column grid layout showcasing key features:
  - LLMS.TXT & MCP
  - Agent (Self-updating knowledge)
  - Assistant (Intelligent assistance)
  - Enterprise Reinvention
- Feature tags and descriptions

### 5. **Assistant Showcase**
- Dedicated section for AI assistant feature
- Visual demonstration with product screenshot
- Centered layout with descriptive content

### 6. **Enterprise Section**
- Split layout (content + features)
- Two-column grid for enterprise features:
  - Build with partnership
  - Compliance and access control
- Call-to-action button

### 7. **Customer Story**
- Background image with overlay gradient
- Statistics display (2M+ developers, 3+ products)
- Link to full case study
- Anthropic customer spotlight

### 8. **Customers Showcase**
- Horizontal scrolling carousel
- Customer testimonial cards
- Navigation controls
- Links to individual case studies

### 9. **Call-to-Action Section**
- Final conversion section
- Three feature highlights with icons:
  - Pricing on your terms
  - Start building
  - Documentation
- Dual CTA buttons (Free trial + Demo)

### 10. **Footer**
- Five-column link structure:
  - Explore
  - Resources
  - Documentation
  - Company
  - Legal
- Social media links
- Security badges (SOC II certification)
- System status indicator
- Copyright information
- Theme toggle icons

##  Design Elements

### Colors Used

```css
/* Primary Colors */
--background-dark: #020617
--background-secondary: #000000
--background-card: #121212

/* Text Colors */
--text-primary: #ffffff
--text-secondary: #E6EDF3
--text-muted: #9BA6B2
--text-subtle: #94a3b8

/* Accent Colors */
--accent-green: #22c55e
--accent-green-bright: #18e6a5
--accent-green-tag: rgb(44, 212, 44)

/* UI Elements */
--border-subtle: rgba(255, 255, 255, 0.08)
--overlay-light: rgba(255, 255, 255, 0.1)
```

### Typography

**Font Family:** 
- Primary: `'Inter', sans-serif`

**Font Sizes:**
- Hero Heading: 48px
- Section Headings: 38px - 48px
- Subheadings: 20px - 28px
- Body Text: 14px - 18px
- Small Text: 12px - 13px

**Font Weights:**
- Regular: 400-500
- Semibold: 600
- Bold: 800

##  Technical Implementation

### Key Features

1. **Responsive Grid Layouts**
   - CSS Grid for features, logos, and enterprise sections
   - Flexible column layouts that adapt to content

2. **Gradient Overlays**
   - Linear gradients for background effects
   - Pseudo-elements for layered visual depth

3. **Hover Effects**
   - Smooth transitions on buttons and links
   - Transform animations on cards
   - Opacity changes on interactive elements

4. **Glassmorphism**
   - Semi-transparent backgrounds
   - Backdrop blur effects (simulated with styling)

5. **Border Radius System**
   - Pill-shaped buttons (999px)
   - Card borders (16px - 28px)
   - Consistent rounded corners throughout

##  File Structure

```
project/
│
├── index.html          # Main HTML structure
├── index.css          # Embedded in HTML (can be extracted)
├── README.md          # This file
└── assets/            # Image assets (referenced via URLs)
```

##  How to Run

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd mintlify-landing-page
   ```

2. **Open in browser:**
   ```bash
   # Simply open the HTML file
   open index.html
   

   ```



##  Live Demo



Example: `https://mintile.netlify.app/`




## 👨‍💻 Development

Built with:
- HTML5
- CSS3
- No JavaScript dependencies (pure CSS implementation)

## 📄 License

This is a recreation project for educational purposes. All design rights belong to Mintlify, Inc.

## 🙏 Acknowledgments

- Original design by [Mintlify](https://mintlify.com)
- Inter font by Rasmus Andersson
- Icons from the original Mintlify website

---

