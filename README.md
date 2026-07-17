# n8n IG Carousel Automation

Automated Instagram carousel post generator using n8n workflow. Generates text-based carousel images from persona-driven content with daily scheduling.

## Features

- **Daily automated posting** via cron schedule (8:00 AM)
- **Persona system** — configurable character personas with unique tones and styles
- **Carousel template** — 1080x1080 dark-themed HTML template with dynamic `{{TAG}}`, `{{HOOK}}`, `{{BODY}}` placeholders
- **Multi-stage pipeline** — content generation, image rendering, and Instagram posting

## Workflow Stages

| Stage | File | Description |
|-------|------|-------------|
| Stage 1 | `ig-fixed-stage1.json` | Core workflow — schedule trigger, persona selection, content generation |
| Stage 2 | `ig-fixed-stage2.json` | Extended pipeline — image rendering and IG posting |

## Template

`templates/karsa-default.html` — A dark gradient carousel template with:
- Inter + Space Grotesk typography
- Indigo accent glow effect
- Responsive 1080x1080 layout
- Dynamic placeholders: `{{TAG}}`, `{{HOOK}}`, `{{BODY}}`

## Import to n8n

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select the JSON file from `workflows/`
4. Configure your Instagram credentials in the HTTP Request nodes
5. Activate the workflow

## Requirements

- n8n (self-hosted or cloud)
- Instagram Graph API credentials
- OpenAI API key (for content generation)
