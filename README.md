# Website One Page SEO Application

## Project: On-Page SEO Analyzer (Powered by Gemini)

### Project Overview
This tool provides users with structured on-page SEO analytics and AI-powered improvement suggestions for any given website URL. It is powered by Google's Gemini 1.5 Pro model.

### Core Functionality

1. **Input**: A single input field for a user to paste a website URL.
2. **Web Scraping**: The backend will use `axios` to fetch the page's HTML and `cheerio` to parse it.
3. **Structured Analytics**: The application will extract the following key metrics: Word Count, Title Tag content and length, Meta Description content and length, a count of H1/H2/H3 tags, and a count of images missing `alt` attributes.
4. **AI-Powered SEO Suggestions**: After gathering the analytics, the data will be sent to the **Google Gemini 1.5 Pro API** to generate:
   - An overall **SEO Score** out of 100, with a brief explanation.
   - A **prioritized checklist** of 3–5 specific, actionable suggestions for improvement based on the provided analytics.
   - **Two new, creative blog post ideas** based on the page's topic.

### UI/UX Guidelines
- **Theme**: A professional, dark-mode design. Use a background of `#1A1A1A`, white text, and a primary accent color of a vibrant blue (`#007BFF`) for buttons, links, and highlights.
- **Layout**:
  - A clean header with the tool's name.
  - A loading indicator should appear while analysis is in progress.
  - Display results in two distinct sections: "Structured Analytics" in a two-column grid and "AI-Powered Suggestions" in a separate card.

### Technology Stack
- **Backend**: Node.js with Express (`server.js`).
- **Frontend**: A public directory containing `index.html`, `style.css`, and `script.js`.
- **Dependencies**: `express`, `axios`, `cheerio`, `dotenv`, and `@google/generative-ai`.

## Quick Start

1. **Read CLAUDE.md first** - Contains essential rules for Claude Code
2. Follow the pre-task compliance checklist before starting any work
3. Use proper module structure under `src/main/js/`
4. Commit after every completed task

## Universal Flexible Project Structure

This project uses a **Standard** structure with full application organization for scalable development.

## Development Guidelines

- **Always search first** before creating new files
- **Extend existing** functionality rather than duplicating  
- **Use Task agents** for operations >30 seconds
- **Single source of truth** for all functionality
- **Language-agnostic structure** - works with Python, JS, Java, etc.
- **Scalable** - start simple, grow as needed
- **Flexible** - choose complexity level based on project needs