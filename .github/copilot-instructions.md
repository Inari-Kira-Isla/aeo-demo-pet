# aeo-demo-pet

## Project

AEO Demo for pet industry template using HTML with Schema.org, llms.txt, FAQ, and AI-friendly markup.

## Conventions

- Use semantic HTML5 elements
- Include Schema.org JSON-LD structured data
- Generate llms.txt for AI crawler compatibility
- Add FAQ schema for rich search results
- Keep all markup lowercase and indented with 2 spaces

## Naming

- Use lowercase kebab-case for file names: `pet-care-tips.html`
- Use descriptive, SEO-friendly titles
- Schema types: PascalCase (e.g., `PetStore`, `FAQPage`)

## Architecture

- Single HTML files with embedded or linked Schema.org data
- JSON-LD script blocks for structured data
- AI-friendly metadata in `<meta>` tags for llms.txt compatibility

## Commands

- No build commands — pure static HTML files
- Validate structured data at schema.org validator

## Do Not

- Do not use client-side JavaScript for core content
- Do not omit Schema.org markup on informational pages
- Do not use non-semantic `<div>` wrappers where semantic elements exist