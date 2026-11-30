# n8n Automation Portfolio

API integrations · AI workflows

I build n8n automations that connect research, AI content generation, media processing and human approval.

This portfolio contains six sanitized workflow exports from my content automation project and case studies explaining the implementation. The exports are inactive configuration templates. Credentials, account resources and subworkflow references need to be configured after import.

## Featured project — AI content and slideshow automation

Turn a travel content request into a researched slideshow, send it to Telegram for review, and support edits before approval. The system combines AI agents with JavaScript validation, image APIs and persistent approval state.

```mermaid
flowchart TD
    A[Telegram request] --> B[Content Creator]
    B --> C[Research with Tavily]
    C --> B
    B --> D[Build slideshow]
    D --> E[Image search and selection]
    E --> F[Cloudinary rendering]
    F --> G[Telegram preview]
    G --> H{Review}
    H -->|Edit| I[Edit slideshow]
    I --> G
    H -->|Approve| J[Prepare publishing draft]
    H -->|Decline| K[Update approval state]
```

| Workflow | Responsibility | Export |
| --- | --- | --- |
| Content Creator | Telegram entry point, AI orchestration, Google Sheets tools, approval routing and draft preparation | [33 nodes](workflows/Content%20Creator%202.json) |
| Slideshow Research | Retrieve web sources through Tavily and prepare compact research context | [3 nodes](workflows/Slideshow%20Research.json) |
| Build Slideshow | Generate content, search images, select candidates, render slides and send previews | [67 nodes](workflows/Build%20Slideshow%202.json) |
| Edit Slideshow | Maintain edit sessions, revise text or images, preview changes and save revisions | [39 nodes](workflows/Edit%20Slideshow.json) |
| Travel Guide | Research places, cache evidence, write and review guide cards, select photos and render a travel guide | [115 nodes](workflows/Travel%20Guide.json) |
| Slideshow Edit Operation | Execute text and photo edits, plan batch changes and render previews as a callable worker | [41 nodes](workflows/Slideshow%20Edit%20Operation.json) |

Travel Guide and Slideshow Edit Operation are later project snapshots. Their original helper workflows and calling contracts require additional configuration. See [the guide and editing worker case study](docs/guide-and-edit-worker.md) for dependencies and integration limits.

### What the project demonstrates

- Modular orchestration through callable n8n subworkflows and AI tools.
- REST API integration with Tavily, Pixabay, Wikimedia Commons, Cloudinary and Telegram.
- AI agents and language model chains combined with deterministic JavaScript transformations.
- Google Sheets tools for content ideas and research records.
- Data Tables for approval records, edit sessions and revision tracking.
- Image candidate filtering, retry paths and source metadata handling.
- Human review before the publishing draft step.

[Read the project case study](docs/content-automation.md) · [Import and configuration](docs/setup.md)

## Additional automation experience

My broader automation work includes RSS/API news collection, YouTube research, Gmail and Google Sheets integrations, Gemini, Apify, scheduled runs, duplicate checks, retries and error alerts. I also migrated workflows to self-hosted n8n with Docker, an nginx reverse proxy and HTTPS webhooks.

Some earlier workflow exports have been lost. Those projects are described from my experience and CV, and their exports are currently unavailable. The six exports above cover the selected content, guide and editing workflows available for this portfolio.

[Read about the earlier projects](docs/earlier-projects.md)

## Repository contents

```text
workflows/                 Six sanitized n8n JSON exports
docs/content-automation.md Architecture and implementation decisions
docs/guide-and-edit-worker.md Travel guide and edit worker case study
docs/earlier-projects.md   Earlier automation experience and availability
docs/setup.md              Dependencies, configuration and validation steps
.env.example              Runtime configuration placeholders
```

## Running the examples

Start with [the setup guide](docs/setup.md). Import the workflows into a test n8n instance, configure your own integrations, select models available through your provider and reconnect the subworkflows. Several optional content tools referenced by the orchestrator require additional workflows that are outside this snapshot.

The public copies have been checked for JSON validity and graph references locally. End-to-end execution of these sanitized copies with newly configured accounts remains to be verified. API providers and model services may charge for execution.

## Contact

[GitHub — Bogdan2112](https://github.com/Bogdan2112)
