# MedCheck - Safe Medical Expert System

## Overview
MedCheck is a safe, AI-powered medical symptom checker that helps users understand their symptoms without providing medical diagnoses. Built with React, Express, and Gemini AI.

## Project Structure
```
├── client/                    # Frontend React application
│   ├── src/
│   │   ├── components/        # Reusable UI components
│   │   │   ├── header.tsx           # App header with nav
│   │   │   ├── history-panel.tsx    # Symptom history sidebar
│   │   │   ├── medical-disclaimer.tsx # Medical disclaimer variants
│   │   │   ├── results-display.tsx  # Analysis results components
│   │   │   ├── symptom-input.tsx    # Symptom input with autocomplete
│   │   │   ├── theme-provider.tsx   # Dark/light theme context
│   │   │   ├── theme-toggle.tsx     # Theme switch button
│   │   │   └── ui/                  # Shadcn UI components
│   │   ├── pages/
│   │   │   └── home.tsx            # Main symptom checker page
│   │   ├── App.tsx                 # Root component with routing
│   │   └── index.css               # Global styles
│   └── index.html
├── server/                    # Backend Express server
│   ├── gemini.ts             # Gemini AI integration
│   ├── expert-system.ts      # Rule-based fallback system
│   ├── routes.ts             # API endpoints
│   └── index.ts              # Server entry point
├── shared/
│   └── schema.ts             # Shared TypeScript types & schemas
└── design_guidelines.md      # UI/UX design specifications
```

## Key Features
- **AI-Powered Symptom Analysis**: Uses Google Gemini AI for intelligent symptom analysis
- **Rule-Based Fallback**: Expert system with medical knowledge patterns when AI unavailable
- **Safety-First Design**: Never diagnoses, only suggests possible conditions
- **OTC Category Suggestions**: General medication categories without specific drugs/dosages
- **Red Flag Detection**: Identifies symptoms requiring immediate medical attention
- **Home Remedies**: Natural approaches that may provide relief
- **Follow-up Questions**: Gathers additional information for better analysis
- **Symptom History**: Local storage of previous symptom checks
- **Dark/Light Mode**: Theme toggle for user preference
- **Medical Disclaimer**: Prominent disclaimers on all results

## API Endpoints

### POST /api/analyze
Analyzes symptoms and returns structured health information.

**Request:**
```json
{
  "symptoms": "headache and fever for 2 days"
}
```

**Response:**
```json
{
  "id": "uuid",
  "timestamp": "ISO date",
  "inputSymptoms": "string",
  "conditions": [...],
  "reasoning": [...],
  "otcCategories": [...],
  "homeRemedies": [...],
  "followUpQuestions": [...],
  "redFlags": [...],
  "disclaimer": "string"
}
```

### GET /api/health
Health check endpoint returning server status.

## Environment Variables
- `GEMINI_API_KEY`: Google Gemini API key for AI-powered analysis (optional, falls back to rule-based system)

## Running the Project
```bash
npm run dev
```
The application runs on port 5000.

## Safety Rules (MANDATORY)
1. NO prescription drugs or specific dosages
2. NO medical certainty or diagnoses
3. ALWAYS use probability language ("may indicate", "possibly")
4. ALWAYS recommend consulting healthcare providers
5. ALWAYS display medical disclaimer
6. ALWAYS highlight red-flag emergency symptoms

## Technology Stack
- Frontend: React, TypeScript, Tailwind CSS, Shadcn UI, TanStack Query
- Backend: Express.js, TypeScript
- AI: Google Gemini AI
- Routing: Wouter
- Styling: Tailwind CSS with custom design system
