# aeo-demo-pet

## Overview
AEO (Artificial Intelligence Engine Optimization) demo project tailored for the pet industry. It demonstrates how to use Schema.org structured data, generate `llms.txt` for LLM consumption, and implement FAQ sections with AI-friendly markup to enhance visibility in AI search results.

## Tech Stack
- HTML5
- CSS3
- JavaScript (for JSON-LD injection)
- JSON-LD (Schema.org Vocabulary)

## Architecture
- Root directory: Contains static files.
- `index.html`: Main entry point with Schema.org markup.
- `llms.txt`: Text file optimized for Large Language Models.
- `faq.html`: Dedicated FAQ page demonstrating Q&A Schema.

## Commands
- **Preview:** Open `index.html` in any modern browser.
- **Validation:** Use [Google Rich Results Test](https://search.google.com/test/rich-results) to verify Schema.org implementation.
- **Linting:** Ensure HTML syntax is valid; JSON-LD must be strict JSON.

## Coding Style
- Use semantic HTML5 tags (`<main>`, `<article>`, `<section>`).
- Embed JSON-LD scripts cleanly within the `<head>` or body.
- Maintain readable indentation in HTML and JSON files.

## Important Rules
- **Mandatory:** All AI-friendly tags (Schema.org, llms.txt) must be preserved.
- **Constraint:** Do not break the JSON-LD structure when modifying content.
- **Content:** Keep `llms.txt` updated with the latest page content summaries.