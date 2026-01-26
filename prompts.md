# Image Generation Prompts for Restro FX

This document contains detailed prompts for all images needed in the Restro FX website. Generate these images and place them in the specified locations for easy replacement.

---

## 1. Logo (Main Brand Logo)

### Current Usage
- **Files using this image:**
  - `apps/web/components/ui/header-3.tsx` (line 132)
  - `apps/web/components/footer.tsx` (line 12)
  
- **Current path:** `/logo.png` (public folder)

### Detailed Prompt
Create a modern, professional forex trading broker logo for "Restro FX". The logo should feature:
- **Style:** Minimalist, modern, corporate, premium financial brand
- **Elements:** Abstract geometric shapes suggesting growth/upward movement, possibly incorporating an "R" or "RF" monogram
- **Color scheme:** Deep crimson red (#DC2626 or similar) as primary color with dark charcoal/black accents, white/light gray for contrast
- **Typography:** Bold, modern sans-serif font for "Restro FX" text
- **Composition:** Horizontal layout, icon + text combination
- **Camera/View:** Flat, 2D vector-style design
- **Background:** Transparent (PNG with alpha channel)
- **Mood:** Professional, trustworthy, sophisticated, financial excellence
- **Additional notes:** Should work well on both light and dark backgrounds, scalable for various sizes (navbar, footer, favicons)

### File Details
- **Generated filename:** `logo.png`
- **Destination path:** `C:\Users\Admin\OneDrive\Desktop\RFX\apps\web\public\logo.png`
- **Recommended dimensions:** 800x200 pixels (4:1 ratio for horizontal logo)
- **Format:** PNG with transparent background

---

## 2. Favicon

### Current Usage
- **Files using this image:**
  - `apps/web/app/layout.tsx` (line 32 - metadata icons)
  
- **Current path:** `/favicon.png` (public folder)

### Detailed Prompt
Create a favicon/app icon for "Restro FX" forex trading platform:
- **Style:** Simplified version of main logo, icon-only (no text)
- **Elements:** Abstract "R" or "RF" symbol with upward arrow/growth motif
- **Color scheme:** Deep crimson red (#DC2626) on transparent or white background
- **Composition:** Centered, square format, bold and recognizable at small sizes
- **Camera/View:** Flat, 2D icon design
- **Background:** Transparent or solid white
- **Mood:** Bold, recognizable, professional
- **Additional notes:** Must be clearly visible at 16x16px, 32x32px, and 512x512px sizes

### File Details
- **Generated filename:** `favicon.png`
- **Destination path:** `C:\Users\Admin\OneDrive\Desktop\RFX\apps\web\public\favicon.png`
- **Recommended dimensions:** 512x512 pixels (square)
- **Format:** PNG with transparent background

---

## 3. Apple Touch Icon

### Current Usage
- **Files using this image:**
  - `apps/web/app/layout.tsx` (line 33 - apple touch icon)
  
- **Current path:** `/icon.png` (app folder)

### Detailed Prompt
Create an Apple touch icon for "Restro FX" mobile app/web app:
- **Style:** iOS-style app icon, rounded square with gradient
- **Elements:** "R" or "RF" monogram with subtle growth/trading chart element
- **Color scheme:** Gradient from deep crimson red to darker red/burgundy, with white/light accents
- **Composition:** Centered icon, optimized for iOS home screen appearance
- **Camera/View:** Flat, 2D with subtle depth/shadow
- **Background:** Solid gradient background (iOS will apply rounded corners automatically)
- **Mood:** Premium, modern, financial app aesthetic
- **Additional notes:** Should look great on both light and dark iOS backgrounds

### File Details
- **Generated filename:** `icon.png`
- **Destination path:** `C:\Users\Admin\OneDrive\Desktop\RFX\apps\web\app\icon.png`
- **Recommended dimensions:** 1024x1024 pixels (square)
- **Format:** PNG (iOS will handle rounding)

---

## 4. Open Graph / Social Media Share Image

### Current Usage
- **Files using this image:**
  - `apps/web/app/layout.tsx` (line 38 - OpenGraph metadata)
  
- **Current path:** `/Logo.jpg` (public folder)

### Detailed Prompt
Create a social media share card image for "Restro FX" forex trading platform:
- **Style:** Modern, professional financial services banner
- **Elements:** 
  - Restro FX logo prominently displayed (left or center)
  - Abstract trading charts/candlesticks in background
  - Tagline: "Where Patience Meets Profit" or "Redefining Your Trading Experience"
  - Subtle geometric patterns suggesting growth and stability
- **Color scheme:** Dark background (charcoal/navy) with crimson red accents, white text, subtle blue/purple gradient overlays
- **Composition:** Landscape orientation, rule of thirds, logo and text clearly readable
- **Camera/View:** Flat graphic design with layered elements
- **Background:** Dark gradient (top to bottom: dark blue-gray to charcoal)
- **Mood:** Professional, premium, trustworthy, innovative
- **Typography:** Modern sans-serif, bold headlines
- **Additional notes:** Must look good as Facebook/Twitter/LinkedIn preview thumbnail

### File Details
- **Generated filename:** `og-image.jpg`
- **Destination path:** `C:\Users\Admin\OneDrive\Desktop\RFX\apps\web\public\og-image.jpg`
- **Recommended dimensions:** 1200x630 pixels (1.91:1 ratio - standard OG image)
- **Format:** JPG (high quality, 90% compression)

---

## 5. About Section Hero Image

### Current Usage
- **Files using this image:**
  - `apps/web/components/sections/about-section-enhanced.tsx` (line 73)
  
- **Current path:** External Unsplash URL (needs replacement with local image)

### Detailed Prompt
Create a professional hero image for the "About" section of a forex trading platform:
- **Style:** Modern, corporate, financial technology aesthetic
- **Elements:**
  - Professional trading desk/office environment OR abstract financial data visualization
  - Multiple monitors showing trading charts, candlestick patterns, forex pairs
  - Clean, organized workspace with modern technology
  - Subtle bokeh effect in background
- **Color scheme:** Cool tones (blues, grays) with warm accent lighting, crimson red highlights on key screens
- **Composition:** Wide landscape shot, 2.5:1 aspect ratio, shallow depth of field
- **Camera shot:** Wide angle, eye-level or slightly elevated perspective
- **Lighting:** Professional office lighting, soft and even, with screen glow
- **Mood:** Professional, sophisticated, high-tech, trustworthy, success-oriented
- **Additional notes:** Should convey expertise and cutting-edge technology without being too busy

### File Details
- **Generated filename:** `about-hero.jpg`
- **Destination path:** `C:\Users\Admin\OneDrive\Desktop\RFX\apps\web\public\images\about-hero.jpg`
- **Recommended dimensions:** 1200x480 pixels (2.5:1 ratio)
- **Format:** JPG (high quality, optimized for web)

---

## 6. Onboarding Steps Images (3 images needed)

### Current Usage
- **Files using this image:**
  - `apps/web/components/sections/onboarding-steps-section.tsx` (lines 10, 16, 22)
  
- **Current paths:** All using `/Logo.jpg` as placeholder

### Detailed Prompts

#### Step 1: Discovery
Create an illustration representing "Discovery" in forex trading:
- **Style:** Modern, minimalist illustration, slightly abstract
- **Elements:** Magnifying glass over forex charts, globe with currency symbols, lightbulb moment, person analyzing data
- **Color scheme:** Crimson red primary, white/light gray background, dark accents
- **Composition:** Square format, centered focal point
- **Camera/View:** Isometric or flat illustration style
- **Mood:** Curious, educational, beginning of journey
- **Additional notes:** Should feel approachable and informative

**Generated filename:** `onboarding-discovery.jpg`  
**Destination path:** `C:\Users\Admin\OneDrive\Desktop\RFX\apps\web\public\images\onboarding-discovery.jpg`  
**Dimensions:** 800x800 pixels (square)

#### Step 2: Strategy Design
Create an illustration representing "Strategy Design" in trading:
- **Style:** Modern, technical illustration
- **Elements:** Blueprint/schematic of trading strategy, flowchart, chess pieces, strategic planning board, analytical tools
- **Color scheme:** Crimson red primary, white/light gray background, blue accents for technical elements
- **Composition:** Square format, organized and structured layout
- **Camera/View:** Isometric or flat illustration style
- **Mood:** Strategic, intelligent, methodical, professional
- **Additional notes:** Should convey planning and precision

**Generated filename:** `onboarding-strategy.jpg`  
**Destination path:** `C:\Users\Admin\OneDrive\Desktop\RFX\apps\web\public\images\onboarding-strategy.jpg`  
**Dimensions:** 800x800 pixels (square)

#### Step 3: Transformation
Create an illustration representing "Transformation" in trading success:
- **Style:** Modern, dynamic illustration
- **Elements:** Upward trending arrow/graph, transformation from seed to tree, rocket launch, success celebration, achievement badge
- **Color scheme:** Crimson red primary, gold/yellow accents for success, white background
- **Composition:** Square format, upward movement emphasis
- **Camera/View:** Isometric or flat illustration style
- **Mood:** Successful, transformative, rewarding, accomplished
- **Additional notes:** Should convey growth and positive outcomes

**Generated filename:** `onboarding-transformation.jpg`  
**Destination path:** `C:\Users\Admin\OneDrive\Desktop\RFX\apps\web\public\images\onboarding-transformation.jpg`  
**Dimensions:** 800x800 pixels (square)

---

## Summary of All Images Needed

| # | Image Name | Destination Path | Dimensions | Format |
|---|------------|------------------|------------|--------|
| 1 | `logo.png` | `public/logo.png` | 800x200px | PNG (transparent) |
| 2 | `favicon.png` | `public/favicon.png` | 512x512px | PNG (transparent) |
| 3 | `icon.png` | `app/icon.png` | 1024x1024px | PNG |
| 4 | `og-image.jpg` | `public/og-image.jpg` | 1200x630px | JPG |
| 5 | `about-hero.jpg` | `public/images/about-hero.jpg` | 1200x480px | JPG |
| 6 | `onboarding-discovery.jpg` | `public/images/onboarding-discovery.jpg` | 800x800px | JPG |
| 7 | `onboarding-strategy.jpg` | `public/images/onboarding-strategy.jpg` | 800x800px | JPG |
| 8 | `onboarding-transformation.jpg` | `public/images/onboarding-transformation.jpg` | 800x800px | JPG |

---

## Brand Guidelines for All Images

### Color Palette
- **Primary:** Crimson Red `#DC2626`
- **Secondary:** Dark Charcoal `#1F2937`
- **Accent:** White/Light Gray `#F9FAFB`
- **Supporting:** Navy Blue `#1E3A8A`, Gold `#F59E0B`

### Typography (for images with text)
- **Headings:** Bold, modern sans-serif (similar to Archivo)
- **Body:** Clean sans-serif (similar to Inter)

### Overall Aesthetic
- Modern, professional, premium
- Financial technology focused
- Trustworthy and sophisticated
- Clean and minimalist
- Growth and success oriented

---

## Notes for Image Generation
1. Create a `public/images/` folder if it doesn't exist
2. All images should be optimized for web (compressed but high quality)
3. Maintain consistent visual style across all images
4. Ensure images work well on both light and dark backgrounds where applicable
5. Test images at various sizes to ensure clarity and readability
