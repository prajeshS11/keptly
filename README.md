# Keptly AI

A lightweight, AI-powered drafting web application built with a static frontend and Netlify Serverless Functions.

## Features

- **AI-Powered Drafting:** Generates content via a serverless backend (`netlify/functions/draft.js`) without exposing API keys to the client.
- **Zero-Build Frontend:** Fast, single-page interface powered by vanilla HTML/CSS/JS (`index.html`).
- **Custom Security & Caching Headers:** Configured via `_headers` for production deployment on Netlify.

## Project Structure

```text
keptly-netlify-ai/
├── index.html                   # Frontend UI and client-side logic
├── netlify.toml                 # Netlify build and functions configuration
├── _headers                     # Custom HTTP response headers
└── netlify/
    └── functions/
        └── draft.js             # Serverless function handling AI API requests
