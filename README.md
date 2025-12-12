# The Sports Hub v1.0

A Frontend Take-Home Assessment Implementation

A production-quality, pixel-perfect React application built as part of the Senior Frontend Developer assessment. The project implements the full UI and functionality for "The Sports Hub" based on the provided Figma design and the public SportsDB API.

---

## Table of Contents

- Overview
- Features
- Tech Stack
- Architecture
- API Usage
- Installation
- Running the Project
- Project Structure
- Deployment
- Notes and Considerations

---

## Overview

The Sports Hub is a standalone frontend client that reproduces the provided Figma design with pixel-perfect accuracy. It provides real-time-like match updates, a fixtures dashboard, and a detailed match view powered by TheSportsDB API.

The project was implemented with attention to UI fidelity, code structure, component reusability, and best practices such as separation of concerns and reusable hooks.

---

## Features

### 1. Fixtures Dashboard

- Live and upcoming fixtures fetched from TheSportsDB API
- Dynamic scoreboard layout fully matching the Figma design
- Sidebar navigation and top tabs (Live, Matches, Standings)
- 15–20 second polling mechanism for simulated live updates
- Clean unmount cleanup for polling intervals
- Fully responsive Tailwind-based layout according to the design system

### 2. Match Details Page

- Dynamic routing: `/match/:eventId`
- Detailed match data fetched via event lookup endpoint
- Head-to-head score header matching Figma spacing, typography, and layout
- Vertical events timeline (goals, cards, substitutions)
- Componentized event blocks mirroring Figma design patterns

### 3. UX & Styling

- 100% Figma-accurate dark theme
- Tailwind CSS utility-first styling
- Customized components, spacing, and typography from Figma
- SVG icons handled cleanly (React components)
- Modular and scalable component architecture

---

## Tech Stack

- **Framework**: React + Vite
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Routing**: React Router v6
- **Data Fetching**: Custom hooks + fetch/async-await
- **State Management**: React state + hooks
- **Build**: Vite

---

## API Usage

### Fixtures / Upcoming Matches
