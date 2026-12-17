# Bestwork.ai Platform

The web dashboard for Bestwork.ai, a productivity tool that connects to a team's Gmail and Google Calendar and runs AI agents on their inbox: sorting mail, drafting replies in the right tone and turning messages into tasks.

## Features

- **Agent builder:** a step-by-step wizard to create an email agent: what it handles, scenarios, tone of reply, extra context, signature and reference documents, then a review page
- **Templates:** start from ready-made workflow templates or build your own; edit the system prompt behind each agent
- **Workflows:** a visual diagram of each automation and a list of active workflows
- **Team view:** "AI employee" cards with per-agent detail pages
- **Analytics:** charts of each agent's activity on its detail page (Chart.js)
- **Accounts:** sign-up, sign-in and password reset with AWS Cognito (Amplify), onboarding, settings and pricing plans
- **Google integration:** OAuth access to Gmail and Calendar, with an in-app page that explains exactly which Google scopes are used and why

## Tech stack

React, Vite, Zustand, AWS Amplify (Cognito auth), Chart.js, Font Awesome. The app talks to a serverless backend on AWS API Gateway; Slack can be connected through OAuth.

## Project layout

```
src/components/   Screens: dashboard, agent and template creators, workflows, auth, settings
src/services/     API client for the backend
src/store.js      App state (Zustand)
src/amplify-config.js, src/aws-exports.js   Cognito configuration
```

## Running locally

```bash
cp .env.example .env     # set VITE_PROXY_API_URL to your API Gateway stage
npm install
npm run dev              # http://localhost:5173
```
