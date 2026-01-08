# Design Guidelines: Parkinson's Disease Prediction Platform

## Design Approach
**Reference-Based Healthcare Tech**: Drawing inspiration from IBM Watson Health, Epic Systems, and modern health tech platforms that balance clinical professionalism with approachable design. Focus on data clarity, trust-building, and scientific credibility.

## Typography
- **Primary Font**: Inter or DM Sans (Google Fonts) - clean, highly legible
- **Accent Font**: Space Grono (for headings) or stick with primary
- **Hierarchy**: 
  - Hero headlines: text-5xl to text-6xl, font-bold
  - Section titles: text-3xl to text-4xl, font-semibold
  - Body text: text-base to text-lg, font-normal
  - Data labels: text-sm, font-medium
  - Captions/metadata: text-xs, font-normal

## Layout System
**Spacing primitives**: Tailwind units of 4, 6, 8, 12, 16 (p-4, mt-8, space-y-12, etc.)
- Section padding: py-16 md:py-24
- Component spacing: space-y-6 to space-y-8
- Container: max-w-7xl with px-4 to px-8

## Core Sections

### Hero Section
Full-width impactful section (min-h-[85vh]) with medical/brain imagery background (subtle, professional). Two-column layout on desktop:
- Left: Headline ("Early Detection Saves Lives"), subheading about ML-powered Parkinson's prediction, dual CTA buttons (blurred backgrounds: "Try Prediction Tool" + "View Research")
- Right: Floating card preview showing sample prediction interface or brain scan visualization
Include trust indicators below fold: "Validated on 5,000+ patient records" + accuracy metrics

### Model Performance Dashboard
Multi-column grid (2-3 cards) showcasing ML models:
- Each card: Model name, accuracy percentage (large), precision/recall metrics, visual indicator (progress bars or radial charts)
- Comparison table below showing all models side-by-side
- Use Chart.js or similar for clean data visualization

### How It Works
Three-step process with numbered icons:
1. Input Patient Data (illustration: form/data entry)
2. ML Analysis (illustration: neural network processing)
3. Risk Assessment (illustration: results dashboard)
Arrange in horizontal flow on desktop, vertical on mobile

### Interactive Prediction Tool
Featured section with form inputs (left) and live results visualization (right):
- Input fields: Age, tremor severity, gait measurements, voice metrics (using medical form patterns)
- Results panel: Risk percentage, confidence intervals, recommended actions
- Clear "This is for educational purposes" disclaimer

### Research & Methodology
Two-column layout:
- Dataset information card
- Model architecture explanation with simple neural network diagram
- Training metrics and validation approach
- Academic rigor indicators (citations, methodology notes)

### About the Research
Grid layout with researcher info (if applicable), tech stack icons (PyTorch, TensorFlow, NumPy), GitHub link, publication references

### Footer
Rich footer with newsletter signup for research updates, quick links (Methodology, Dataset, Contact), social proof (university affiliation), disclaimer about medical advice

## Component Library

### Cards
- Elevated style: shadow-lg, rounded-xl, border treatment
- Padding: p-6 to p-8
- Hover state: subtle lift (transform transition)

### Buttons
- Primary: Large, rounded-lg, font-semibold
- Secondary: Outlined variant
- Icon buttons for data interactions

### Data Displays
- Progress bars: Rounded, gradient fills
- Metric cards: Large numbers with labels
- Charts: Clean, accessible with Chart.js
- Tables: Striped rows, sticky headers for model comparisons

### Forms
- Floating labels for medical inputs
- Clear validation states
- Helper text for measurement units
- Accessible error messaging

### Navigation
Fixed header with logo, main links (Home, Models, Research, Try Tool), CTA button

## Images

### Hero Image
Large background image showing: Brain MRI scan or neural pathways visualization (semi-transparent overlay, professional medical imaging aesthetic). Position: full-width background with gradient overlay for text readability.

### Section Images
- Model Performance: Abstract data visualization or neural network diagram
- How It Works: Clean illustrations for each step (custom iconography style)
- Research section: Lab/research environment or data analysis workspace

## Interactions
Minimal animations:
- Smooth scroll to sections
- Fade-in on scroll for cards
- Number counter animation for metrics on viewport entry
- Chart animations on load (subtle, professional)

## Key Principles
1. **Clinical Trust**: Professional aesthetic that doesn't sacrifice modern appeal
2. **Data Clarity**: Information hierarchy that makes complex ML metrics understandable
3. **Scientific Rigor**: Design signals credibility through structured layouts and proper citations
4. **Accessibility**: WCAG AA compliance for medical information
5. **Educational Focus**: Balance between showcase and learning tool