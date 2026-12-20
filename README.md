# Quiz App

An educational React and Vite application for generating practice quizzes, tracking learning progress and reviewing question explanations.

## Features

- Subject and difficulty selection
- Quiz history, progress dashboard and feedback
- Gemini and OpenAI integration code with local fallback behavior
- Tutor interface and demo user workflow

## Run locally

```bash
npm ci
npm run dev
```

The `.env.example` file lists optional configuration. Use the fallback mode for public demos. Provider credentials must be kept server-side in production, because Vite exposes `VITE_*` variables to the browser.

Read the [testing guide](TESTING_GUIDE.md) for the local workflows.

## Stack

React, Vite, Tailwind CSS and Framer Motion.
