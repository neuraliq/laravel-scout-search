# Laravel Scout Full-Text Search Skill

An AI agent skill for implementing full-text search with Laravel Scout and Meilisearch/Algolia/Typesense.

## Topics Covered

- Scout setup with Meilisearch
- Searchable models with custom `toSearchableArray()`
- Index settings (filterable, sortable, searchable attributes)
- Search with filters, sorting, and pagination
- Controller pattern for search endpoints
- Browse mode with empty query + filters

## Installation

```bash
npx skills add neuraliq/laravel-scout-search
# or
php artisan boost:add-skill neuraliq/laravel-scout-search
```

## Compatibility

Claude Code, Cursor, Windsurf, GitHub Copilot

## Requirements

Laravel 11+, Laravel Scout, Meilisearch/Algolia/Typesense

## License

MIT
