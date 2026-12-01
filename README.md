# Codemate

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

An AI-powered developer collaboration and teammate-matching platform built to connect builders, streamline hackathon team formation, and accelerate full-stack project execution.

---

## Problem & Vision

Finding reliable teammates with complementary technical skills for hackathons, research builds, or side projects is often fragmented across scattered Discord servers and social feeds. **Codemate** solves this by combining structured developer profiles with semantic AI matching, real-time communication, and event discovery in a single workspace.

---

## Core Features

- **AI-Driven Teammate Matching:** Uses Google Gemini to analyze developer bios, primary tech stacks, experience levels, and project goals to recommend high-compatibility collaborators.
- **Real-Time Messaging & Team Coordination:** Instant 1-on-1 messaging powered by Supabase Realtime so developers can pitch ideas, align on architecture, and kick off sprints immediately.
- **Hackathon & Developer Event Discovery:** Browse upcoming hackathons, coding competitions, and tech meetups with integrated location mapping and team-building filters.
- **Technical Feed & Engineering Articles:** Publish project updates, share architectural breakdowns, and engage with a focused community of student and professional builders.
- **Structured Developer Portfolios:** Showcase core programming languages, frameworks, GitHub repositories, and current collaboration availability.

---

## Architecture & Tech Stack

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, Shadcn UI
- **Backend & Database:** Supabase (PostgreSQL, Row-Level Security, Authentication, Realtime Subscriptions)
- **AI Engine:** Google Gemini API (Semantic skill analysis & collaborator ranking)
- **Location Services:** Google Maps Integration

---

## Project Structure

```text
codemate/
├── src/               # Core React components, views, custom hooks, and state logic
├── supabase/          # PostgreSQL database schemas, migrations, and edge configurations
├── utils/             # Supabase client setup, Gemini AI helpers, and shared utilities
├── guidelines/        # UI/UX design standards and component conventions
├── index.html         # Application entry point
└── vite.config.ts     # Vite bundler and local dev server configuration
