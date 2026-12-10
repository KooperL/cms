# CMS

A JSON-based content management system built with SvelteKit. Define your website structure as a document tree, then render it with custom components.

## What This CMS Enables

**Multi-page websites**
- Define multiple pages with slugs, titles, and descriptions
- Each page has its own content tree

**Component-based content**
- Built-in component types: `textarea`, `container`, `title`, `card`, `image`, `input`, `table`
- Nested component hierarchies (containers can hold any components)
- Reusable styling via CSS class references

**Internationalization**
- Centralized text strings in `_definitions.i18n`
- Reference strings with `@i18n:key.name` syntax
- Easy to swap languages by changing the definitions block

**Media management**
- Define media assets in `_definitions.media`
- Support for bundled and remote sources
- Reference with `@media:key` syntax

**Dynamic content**
- Variable substitution with `{{varName}}` syntax
- Repeat/iterate over data arrays to generate multiple instances
- Event handling for interactive components

**Structured content**
- Tables with column definitions
- Cards with mixed content (images + text)
- Forms with input fields and event bindings

## What This CMS Cannot Do

- **No backend/database** - This is a pure JSON structure. You need to provide your own storage, API, and data fetching layer
- **No authentication** - No built-in user management or access control
- **No real-time collaboration** - No conflict resolution or live editing
- **Limited component types** - Only the defined types work. Adding new types requires custom component implementations
- **No media upload UI** - Media references point to existing URLs; no built-in upload/management interface
- **No form submission handling** - Events are defined but you must implement the actual handlers
- **No search/indexing** - No built-in content search
- **Static routing** - Pages have fixed slugs; no dynamic route parameters

## Understanding the Structure

The CMS document is a JSON object with three top-level sections:

### `_meta`
Document metadata:
```json
{
  "id": "unique-id",
  "author": "author-name",
  "description": "Document description",
  "revisions": {
    "major": "1",
    "minor": "0"
  }
}
```

### `_definitions`
Shared resources used across the document:
- `tokens`: Design tokens (colors, spacing, etc.)
- `i18n`: Internationalized text strings
- `media`: Media asset references (images, icons)
- `styleClasses`: Reusable CSS class definitions

### `root`
Array of pages. Each page has:
- `page`: Metadata (slug, id, title, description)
- `children`: Array of content nodes

Each node has:
- `id`: Unique identifier
- `type`: Component type (textarea, container, title, etc.)
- `props`: Component-specific properties
- `styling`: CSS class reference (optional)
- `events`: Event handlers (optional)
- `children`: Nested nodes (for containers)
- `repeat`: Iteration config for generating multiple instances (optional)

### Reference Syntax

- `@i18n:key.name` - Look up text in `_definitions.i18n`
- `@media:key` - Look up media in `_definitions.media`
- `@styling:key` - Look up CSS class in `_definitions.styleClasses`
- `{{varName}}` - Substitute with runtime variable value

### Example

See `src/routes/demo/demo.json` for a working example with:
- Multi-page structure (About page, Form page)
- i18n text references
- Media references
- Variable substitution
- Repeat/iteration over data
- Event bindings

## The Parser is DIY

This CMS includes a custom TypeScript parser (`src/lib/parser.ts`) that:

1. Takes a CMS document and a variables context
2. Resolves all `@i18n:`, `@media:`, and `@styling:` references
3. Substitutes `{{varName}}` patterns with actual values
4. Expands `repeat` nodes into multiple instances
5. Returns a tree of `ResolvedNode` objects ready for rendering

The parser is intentionally simple and transparent. It doesn't use a template engine or complex abstraction. You can read the entire implementation in ~170 lines and modify it to fit your needs.

To render a document:
```typescript
import { resolveDocument } from './lib/parser';

const resolved = resolveDocument(cmsDocument, {
  randomNumber: 42,
  tableOfNumbersAndTheirSquares: [
    { number: 1, square: 1 },
    { number: 2, square: 4 }
  ]
});

// resolved.pages contains the fully-resolved content trees
```

## Development

```bash
npm install
npm run dev
```

Build:
```bash
npm run build
```

Type check:
```bash
npm run check
```

## Tech Stack

- SvelteKit 3.5
- Svelte 5
- TailwindCSS 4
- Flowbite (component library)
- TypeScript
