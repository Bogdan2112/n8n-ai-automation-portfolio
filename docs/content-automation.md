# AI content and slideshow automation

## Problem

Creating a travel slideshow involves researching a topic, writing slide text, finding suitable photographs, rendering a consistent layout and reviewing the result. Revisions require keeping the text, images and saved content aligned.

## Implementation

The Telegram entry workflow routes requests to an AI orchestrator with research and slideshow tools. The research workflow queries Tavily and reduces the response to source titles, URLs and bounded text excerpts. The build workflow combines language model output with image search results from Pixabay and Wikimedia Commons, prepares the image assets through Cloudinary and sends a Telegram preview.

The editor uses persistent approval rows and edit sessions to track the selected content and proposed changes. It supports text changes, photo selection and subject replacement through research. Changes are previewed before a new revision is saved.

## Engineering decisions

| Decision | Purpose |
| --- | --- |
| Separate research, build and edit workflows | Keep responsibilities inspectable and callable from the orchestrator |
| JavaScript validation around AI output | Check structured output and constrain downstream processing |
| Store approval and session state | Preserve context across separate Telegram messages |
| Track owner and revision | Associate changes with the requesting chat and detect stale content |
| Retain source and photo metadata | Keep provenance available during selection and editing |
| Preview and confirm changes | Give the user control over generated content |

## Example scenario

A user requests a slideshow about Italian villages. The system researches the topic, generates slide text, finds photo candidates and sends the rendered slides to Telegram. The user can request a change to one slide, review the replacement and confirm the revision before approving a draft.

This is an illustrative request. Results depend on the research returned, available photographs, configured models and runtime configuration.

## Concurrency and deployment

The exported editor uses n8n Data Tables with filters containing the row ID, chat ID, revision and status. A filtered update alone does not establish transactional locking. This snapshot requires serialized entry through one Telegram trigger and a production concurrency limit of one. Manual runs or other writers need separate coordination. The example does not implement a distributed lock.

The workflow exports are an earlier available project snapshot. Later local experiments include travel guide generation, alternative layouts and additional publishing integrations. Those changes are outside these four exports.

## Verification status

The published JSON files are sanitized, inactive copies. Local checks cover JSON parsing, node counts and connection targets. A configured end-to-end run, external API responses, generated media quality and publishing behavior require validation in the target n8n instance. No measured time savings or performance results are claimed.
