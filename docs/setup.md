# Import and configuration

## Prerequisites

Use a test n8n instance supporting the node types and versions in the exports, including Data Tables and LangChain nodes. A separate Telegram test bot and your own API credentials are needed. Model names in the snapshot reflect the original configuration. Select models supported by your provider after import.

## Import order

1. Import `Slideshow Research.json`.
2. Import `Build Slideshow 2.json`.
3. Import `Edit Slideshow.json`.
4. Import `Content Creator 2.json`.

All exports are inactive. Keep them inactive while configuring resources.

## Additional guide and edit worker exports

`Travel Guide.json` and `Slideshow Edit Operation.json` are later standalone snapshots selected for the portfolio. Read [their dependency and integration notes](guide-and-edit-worker.md) before importing them. Travel Guide needs the shared photo selector and compact web search helpers, whose exports are outside this selection. The edit worker expects its later calling editor's operation contract. The four-workflow import order above describes the earlier slideshow snapshot.

## Configure integrations

- Select your own Telegram, AI provider, Tavily, Pixabay and Google Sheets credentials wherever `CONFIGURE_CREDENTIAL` appears.
- Replace `YOUR_CLOUD_NAME` in Cloudinary upload endpoints and rendering code with your own cloud name.
- Configure `SLIDESHOW_TELEGRAM_TOKEN` and `SLIDESHOW_CLOUDINARY_UPLOAD_PRESET` through runtime configuration, or configure those fields privately if environment expressions are restricted in your instance.
- Replace spreadsheet and sheet resource placeholders by selecting your own documents and tabs. Check their column mappings.
- Use a suitable contact identifier in image download User-Agent headers. Public copies use `you@example.com`.
- Reconnect research, build and edit workflow selectors to the newly imported workflows.
- Review remaining `CONFIGURE_*` values, including publishing account configuration, before execution.

The orchestrator also references `Create_Content_Package`, `Hook_Writer`, `Description_Hashtags` and `Script_30_Seconds`. Their original subworkflow exports are outside this snapshot. Supply your own implementations or remove those optional tools and their agent connections before testing the slideshow path.

## Create the approval table

Create a Data Table and select it in the build and edit workflows. Add the following application columns as strings. Keep the system-generated `id`, `createdAt` and `updatedAt` columns.

| Column | Purpose |
| --- | --- |
| approval_key | Stable approval message identifier |
| chat_id | Requesting Telegram chat |
| approval_message_id | Original approval message |
| topic | Requested subject |
| caption | Saved caption |
| hashtags_json | Serialized hashtag list |
| slides_json | Ordered slide content and media metadata |
| status | Approval processing state |
| revision | Content revision, initialized to `0` |
| meta_json | Ownership, template and message metadata |
| edit_json | Current edit session |

For existing rows, initialize `revision` explicitly to `0`. Select the same table in `Insert row`, `Load Chat Rows`, `Save If Current` and `Remember Control Message`, then verify the column mappings.

## Serialize state changes

This editor snapshot assumes a single production entry point. Configure `N8N_CONCURRENCY_PRODUCTION_LIMIT=1` and route state changes through one Telegram trigger. Production concurrency settings do not coordinate manual executions or external writers. Multi-worker use requires transactional coordination beyond these exports.

## Validate in the test instance

1. Inspect every credential, workflow reference, resource placeholder and node warning.
2. Confirm the Buffer draft HTTP node remains disabled during setup.
3. Activate the configured test Telegram entry workflow and request a small slideshow.
4. Check research output, photo relevance, rendered media and Telegram preview delivery.
5. Edit one slide's text, then its photo. Preview and confirm each revision.
6. Check cancellation, repeated callbacks, stale revisions and ownership checks.
7. Inspect the prepared publishing payload before enabling any draft API call.

This repository has no preconfigured live accounts. The CV PDF, private execution data and original account identifiers are excluded from the public portfolio.
