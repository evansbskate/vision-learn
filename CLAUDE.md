# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains specifications for **VisionLearn**, a web-based visual learning assistant application that uses Google's Gemini API for real-time camera vision and educational insights.

## Key Documents

### Design System
- **mono-ui-style-guide.md**: Contains the monochromatic UI design system based on Shadcn principles. This guide should be followed for all UI implementation:
  - Color palette: Black (#000000) to White (#FFFFFF) with specific grayscale values
  - Typography: JetBrains Mono as primary font
  - Spacing: 4px base unit system
  - Components: Minimalist button, card, input, and navigation specifications
  - Accessibility: WCAG 2.1 AA compliance requirements

### Product Requirements
- **README.md**: Contains the complete Product Requirements Document for VisionLearn including:
  - Core features: Visual recognition, AI learning assistant, study tools, multilingual support
  - Technical stack: React 18+ with TypeScript, Tailwind CSS, WebRTC, Google Gemini API
  - User experience: Camera-first interface with AR-style annotations
  - Launch phases: MVP → Beta → Public Launch

## Technical Architecture

### Frontend Stack (Planned)
- **Framework**: React 18+ with TypeScript
- **Styling**: Tailwind CSS (following mono-ui-style-guide.md principles)
- **State Management**: Zustand or Redux Toolkit
- **Camera Integration**: WebRTC API with MediaStream
- **Build Tool**: To be determined (likely Vite or Next.js)

### API Integrations
- **Primary AI**: Google Gemini API with vision capabilities
- **Supplementary**: Google Cloud Vision API
- **Authentication**: Auth0 or Firebase Auth (TBD)

## Development Guidelines

### UI Implementation
When implementing any UI components:
1. Strictly follow the monochromatic design system in mono-ui-style-guide.md
2. Use only the defined color palette (#000000, #0A0A0A, #1A1A1A, #404040, #A0A0A0, #F5F5F5, #FFFFFF)
3. Apply the 4px spacing system consistently
4. Ensure all interactive elements have proper state transitions (0.2s ease-in-out)
5. Maintain monospace font usage (JetBrains Mono preferred)

### Feature Development Priority
Based on the PRD, implement features in this order:
1. **P0 (Must Have)**: Visual recognition, AI learning assistant, accessibility features
2. **P1 (Should Have)**: Study tools, multilingual support
3. **P2 (Nice to Have)**: Advanced features listed in "Future Enhancements"

### Performance Requirements
- Response time: < 2 seconds for visual analysis
- Camera feed: Minimum 30 FPS, target 60 FPS
- Mobile optimization: Support devices with 2GB+ RAM
- Browser support: Chrome 90+, Safari 14+, Firefox 88+, Edge 90+

## Project Status

**Current Phase**: Pre-development
- Design system documented
- Product requirements defined
- No code implementation yet
- Awaiting technical setup and MVP development

## Key Decisions Pending

1. Build tool selection (Vite vs Next.js)
2. State management library (Zustand vs Redux Toolkit)
3. Authentication provider (Auth0 vs Firebase Auth)
4. Testing framework selection
5. CI/CD pipeline setup