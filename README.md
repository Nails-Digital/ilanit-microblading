# Handoff: Ilanit Microblading Landing Page & Funnel

## Overview
Complete lead capture funnel for Ilanit microblading services. Three-page flow:
1. **Landing Page** — Hero, pain/solution, social proof, testimonials, FAQ, lead capture form
2. **Questionnaire** — 9-step diagnostic quiz to qualify leads and gather client preferences
3. **Thank You** — Final confirmation with Instagram & WhatsApp CTA

All pages are RTL Hebrew, designed for feminine, approachable tone targeting women 28–52 in central Israel.

## About the Design Files
The files in this bundle are **high-fidelity HTML prototypes** created with Design Components (streaming architecture). They show the intended look, behavior, interactions, and copy exactly as designed.

**For Claude Code:** Your task is to push these files to the GitHub repository (Nails-Digital/ilanit-microblading) and integrate them into the existing repo structure. These are production-ready Design Component files — they can be deployed as-is or integrated into a larger codebase.

## Fidelity
**High-fidelity (hifi)** — Pixel-perfect mockups with:
- Final colors, typography, spacing, and interactions
- Fully functional form validation and questionnaire logic
- Staggered animations and transitions
- RTL Hebrew support throughout

## Pages / Screens

### 1. Landing Page (landing-page.dc.html)
**Purpose:** First impression, pain-to-solution narrative, social proof, lead capture

**Sections:**
- **Nav:** Sticky navigation with logo and CTA button
- **Hero:** H1 headline, subheadline, primary CTA, reassurance micro-copy, placeholder image
- **Social Proof Bar:** 350+ clients, 4.9★ rating, 4-5 year longevity
- **Pain Section:** 3 pain points (time, inauthenticity, confidence loss) with icons
- **Solution Section:** Microblading explanation with close-up placeholder
- **Benefits:** 3 columns (natural, longevity, durability)
- **Before/After Gallery:** 4 before/after cards
- **How It Works:** 3-step process (consultation, design, results)
- **Testimonials:** 3 social-proof cards with real-looking profiles
- **FAQ:** 5 collapsible questions with accordion logic
- **Lead Capture Form:** Name + phone, success confirmation message
- **Footer:** Branding and location

**Key Interactions:**
- FAQ accordion toggle (expand/collapse with +/minus indicator)
- Form submission shows success message
- All links are smooth-scroll anchored

### 2. Questionnaire (questionnaire.dc.html)
**Purpose:** Lead qualification and preference gathering for personalized consultation

**Flow:** Step-by-step (9 questions total) with progress bar

**Questions:**
1. Current eyebrow condition (5 options)
2. Duration of condition (4 options)
3. Current workaround (5 options)
4. Previous treatments (5 options)
5. Skin type (4 options)
6. Medical conditions/sensitivities (yes/no + text field if yes)
7. Desired result style (4 options)
8. Availability for consultation (4 time slots)
9. Preferred contact method (3 options: WhatsApp, phone, flexible)

**Interactions:**
- Single question per screen (conversational feel)
- Selected option highlights with rose border and light background
- Back button available (except question 1)
- Next button disabled until selection made (opacity 0.4)
- Progress bar updates after each answer
- Final screen shows success animation with check icon
- Auto-redirect to thank-you page after 600ms delay

### 3. Thank You (thank-you.dc.html)
**Purpose:** Reassurance + engagement during 24-hour waiting period

**Content:**
- Confirmation header with animated check icon
- Reassurance text about next steps
- Two action cards:
  - **Instagram:** Links to Instagram profile with rose gradient icon
  - **WhatsApp:** Direct message link with WhatsApp green icon
- "While you wait" section: 3 before/after previews + one testimonial
- Reassurance box explaining what happens next

**Key Interactions:**
- Check icon animation (scale pop on load)
- Action cards have hover states (border/shadow highlight)
- Instagram and WhatsApp links are actionable

## Design Tokens

### Colors
- Primary Rose: #B06B58
- Accent Tan: #C4956A
- Background Cream: #FAF6F1
- Light Rose: #EDD5CC
- Medium Tan: #B8918A
- Text Dark: #2C1A14
- Text Medium: #7A5E58
- Dark Background: #2C1A14

### Typography
- Font Family: Rubik (Google Fonts)
- Weights: 300, 400, 500, 600, 700, 800
- H1: 54px, 800 weight, -1px letter-spacing
- H2: 38-40px, 700 weight, -0.5px letter-spacing
- Body: 15-18px, 400 weight, 1.7-1.8 line-height
- Small: 12-14px, 500 weight

### Spacing
- Inline padding: 14-18px
- Section padding: 36-90px vertical, 40px horizontal
- Gap between elements: 10-28px
- Border radius: 12-24px (cards), 50px (pills/buttons)

### Animations
- Check icon pop: 0.5s, scale(0) to scale(1)
- Fade up: 0.35s ease
- Smooth scroll: enabled

## State Management

### Landing Page
- Form state: name, phone, submission status
- FAQ state: which accordion is open (null or index 0-4)

### Questionnaire
- Current step: 1-10 (9 questions + final state)
- Answers: q1-q9 (various types)
- q6 special handling: text field shows only if q6 = yes
- Progress: calculated as (step minus 1) / 9 * 100

### Thank You
- Static page (no state)
- Links open in new tabs

## Copy / Content Strategy

**Tone:** Personal, warm, conversational — speaking directly to the client (feminine singular), not "we" or impersonal.

**All copy in Hebrew (RTL)** with no AI patterns, natural flow.

## Assets & Images
- Logo: "אילנדית" (text-based, embedded in nav)
- Icons: SVG inline (Instagram gradient, WhatsApp, check mark, etc.)
- Placeholder Images: Gradient backgrounds (TO BE REPLACED with real before/after photos)

## Files Included
1. landing-page.dc.html — Main landing page
2. questionnaire.dc.html — Diagnostic quiz
3. thank-you.dc.html — Final confirmation page
4. support.js — Design Component runtime (required by all pages)

## GitHub Integration

**Repository:** Nails-Digital/ilanit-microblading  
**Branch:** main  

**Next Steps:**
1. Push files to GitHub main branch
2. Update Instagram and WhatsApp links with real values
3. Replace placeholder images with actual before/after photos
4. Test all interactions and form submissions
5. Deploy to production domain

---

All interactions, animations, and logic are built into the Design Components. The HTML is production-ready.
