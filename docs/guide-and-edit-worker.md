# Travel Guide and Slideshow Edit Operation

## Travel Guide

[Travel Guide](../workflows/Travel%20Guide.json) is a 115-node snapshot of the travel guide generation pipeline. It researches places before selecting photographs, caches research context within the execution, prepares source evidence, writes guide cards and runs an editorial review before assembling rendered output.

The workflow includes source reporting, image searches through Pixabay, Wikimedia Commons and Unsplash, Cloudinary media handling, Telegram delivery and persistent approval records. It contains paths for researching replacement subjects, correcting guide content and reporting failures.

The declared inputs are `topic`, `slides`, `caption`, `hashtags`, `template_id`, `chat_id` and `fallback_plan`. Inspect the input validation node for the structured slide and fallback contracts before constructing a request.

### Dependencies

- `Guide Photo Selector — SHARED` is called for content, cover, closing and retry photo selection.
- `Guide Web Search — COMPACT` is used by the research agent.
- The approval Data Table and integration credentials must be configured in the target instance.
- Cloudinary cloud, upload preset and any account-specific design assets referenced by the rendering code need configuration or replacement.

The two helper workflow exports are outside this selected portfolio. Implement compatible helpers or obtain the matching original exports before attempting an end-to-end run. The original Cloudinary account name has been replaced with `YOUR_CLOUD_NAME` and the Telegram token with a runtime expression.

## Slideshow Edit Operation

[Slideshow Edit Operation](../workflows/Slideshow%20Edit%20Operation.json) is a 41-node callable editing worker from the guide-ready version of the project. Its entry node accepts the caller's input object. It routes edit operations, prepares and validates AI-generated text variants, searches for replacement photographs, handles original image uploads and renders a preview.

The worker also includes batch planning and contextual photo search. Its research call needs to be connected to the imported Slideshow Research workflow. Image-related paths integrate Wikimedia Commons, Unsplash and Cloudinary.

### Integration

The original caller is the later guide-ready editor. Its worker invocation and state contract differ from the earlier self-contained `Edit Slideshow.json` snapshot in this repository. Connecting the two versions requires adapting the caller to the worker's `Route Edit` contract and the preview result structure.

This worker handles edit computation and preview preparation. The calling editor manages the conversation, approval state and final persistence. Review the appropriate route and calling data before executing a test operation.

## Validation status

Both exports are inactive sanitized copies. Local validation covers JSON parsing, unique node names, connection targets, removal of embedded Telegram tokens and credential placeholders. External API calls, helper compatibility and rendering with replacement account resources remain unverified in the public copies.
