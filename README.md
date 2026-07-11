# CareerPilot AI — Working Job Search Agent Demo

A polished, browser-based proof of concept for an AI-assisted job search and application workflow.

## Live demo

Once GitHub Pages is enabled for the `main` branch and repository root, the application will be available at:

**https://adamhumen123-blip.github.io/ai-job-search-agent-demo/**

## Demo capabilities

- Conversational preference refinement
- Editable job-search profile
- Match scoring that reacts to user preferences
- Daily scan simulation across modular job-source adapters
- Filtering, search, save and rejection feedback
- Resume and cover-letter upload workflow
- Writing-voice and career-document workspace
- Tailored cover-letter and resume-focus generation
- Downloadable application draft
- Application tracking with editable status
- Browser persistence through `localStorage`
- Responsive desktop and mobile interface

## Run locally

No build step is required.

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

You can also open `index.html` directly, although clipboard permissions work more consistently from a local server.

## Deploy to GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose the `main` branch and `/ (root)` folder.
4. Save and wait for the first deployment to complete.

## Demo versus production

This repository is intentionally a safe front-end proof of concept. It uses realistic sample jobs so a client can test the complete user experience without granting access to private accounts or violating job-board policies.

A production implementation would add:

- Supported job APIs, permitted feeds and public ATS adapters
- Server-side scheduled workflows every 24 hours
- Authentication and encrypted database storage
- Secure PDF/DOCX parsing and vector retrieval
- LLM-backed preference extraction and document generation
- Email, Slack or mobile notifications
- Deduplication, expiry checks and source attribution
- Audit logs, consent, retention and deletion controls
- Human approval before any external application action

## Important compliance position

The production system should not promise unrestricted scraping of every job board. It should use supported APIs, licensed data providers, permitted feeds, public ATS endpoints, company career pages and user-authorized alerts in accordance with each source's access rules.

## Suggested production architecture

- **Frontend:** Next.js / React
- **Backend:** FastAPI or Node.js
- **Database:** PostgreSQL + pgvector
- **Queue/scheduler:** Celery, BullMQ or managed cron
- **File storage:** Encrypted object storage
- **AI layer:** Structured preference extraction, semantic matching and retrieval-augmented document drafting
- **Notifications:** Email and optional Slack/mobile channels

## Privacy

The static demo stores changes in the browser's local storage. Uploaded text or Markdown files are read locally. PDF/DOCX files are registered for workflow demonstration but are not fully parsed in this static version.

## License

MIT License.