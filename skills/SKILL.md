---
name: laravel-scout-search
description: "Laravel Scout full-text search with Meilisearch, Algolia, or Typesense. Use when implementing search functionality, configuring search engines, defining searchable models, customizing search indexes, filtering/sorting search results, or building autocomplete. Triggers on tasks involving Scout setup, toSearchableArray, search queries, faceted search, geo search, index settings, or any full-text search implementation. Use PROACTIVELY whenever search, full-text search, Meilisearch, Algolia, or Typesense is mentioned."
compatible_agents:
  - Claude Code
  - Cursor
  - Windsurf
  - Copilot
tags:
  - laravel
  - scout
  - search
  - meilisearch
  - algolia
  - typesense
  - full-text
  - php
---

# Laravel Scout Full-Text Search

Add powerful full-text search to Eloquent models using Meilisearch, Algolia, or Typesense as the search engine.

## Setup (Meilisearch)

```bash
composer require laravel/scout
composer require meilisearch/meilisearch-php
php artisan vendor:publish --provider="Laravel\Scout\ScoutServiceProvider"
```

```env
SCOUT_DRIVER=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=masterKey
SCOUT_QUEUE=true
```

## Searchable Models

```php
namespace App\Models;

use Laravel\Scout\Searchable;
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;

class Product extends Model
{
    use Searchable;

    // Define what data gets indexed
    public function toSearchableArray(): array
    {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'description' => $this->description,
            'category' => $this->category?->name,
            'brand' => $this->brand,
            'price' => (float) $this->price,
            'rating' => (float) $this->avg_rating,
            'in_stock' => $this->stock > 0,
            'created_at' => $this->created_at->timestamp,
        ];
    }

    // Customize index name
    public function searchableAs(): string
    {
        return 'products_index';
    }

    // Only index published products
    public function shouldBeSearchable(): bool
    {
        return $this->is_published && $this->is_active;
    }
}
```

## Index Settings (Meilisearch)

```php
// config/scout.php
'meilisearch' => [
    'host' => env('MEILISEARCH_HOST', 'http://localhost:7700'),
    'key' => env('MEILISEARCH_KEY'),
    'index-settings' => [
        Product::class => [
            'filterableAttributes' => ['category', 'brand', 'in_stock', 'price', 'rating'],
            'sortableAttributes' => ['price', 'rating', 'created_at'],
            'searchableAttributes' => ['name', 'description', 'brand', 'category'],
            'rankingRules' => ['words', 'typo', 'proximity', 'attribute', 'sort', 'exactness'],
        ],
    ],
],
```

```bash
# Apply index settings
php artisan scout:sync-index-settings

# Import existing records
php artisan scout:import "App\Models\Product"
```

## Searching

```php
// Basic search
$products = Product::search('wireless headphones')->get();

// With pagination
$products = Product::search('laptop')->paginate(15);

// With Eloquent constraints (applied AFTER search)
$products = Product::search('phone')
    ->query(fn ($q) => $q->with(['category', 'brand']))
    ->get();

// Filtering (applied in search engine — fast)
$products = Product::search('shoes')
    ->where('category', 'footwear')
    ->where('in_stock', true)
    ->get();

// Range filters (Meilisearch)
$products = Product::search('camera')
    ->where('price', '>', 100)
    ->where('price', '<', 500)
    ->where('rating', '>=', 4)
    ->get();

// Sorting
$products = Product::search('desk')
    ->orderBy('price', 'asc')
    ->get();

// Empty search with filters (browse mode)
$products = Product::search('')
    ->where('category', 'electronics')
    ->orderBy('rating', 'desc')
    ->paginate(20);
```

## Controller Pattern

```php
class SearchController extends Controller
{
    public function __invoke(Request $request)
    {
        $request->validate([
            'q' => 'nullable|string|max:200',
            'category' => 'nullable|string',
            'min_price' => 'nullable|numeric|min:0',
            'max_price' => 'nullable|numeric|min:0',
            'sort' => 'nullable|in:price_asc,price_desc,rating,newest',
        ]);

        $query = Product::search($request->q ?? '');

        if ($request->category) {
            $query->where('category', $request->category);
        }
        if ($request->min_price) {
            $query->where('price', '>=', (float) $request->min_price);
        }
        if ($request->max_price) {
            $query->where('price', '<=', (float) $request->max_price);
        }

        $query = match ($request->sort) {
            'price_asc' => $query->orderBy('price', 'asc'),
            'price_desc' => $query->orderBy('price', 'desc'),
            'rating' => $query->orderBy('rating', 'desc'),
            'newest' => $query->orderBy('created_at', 'desc'),
            default => $query,
        };

        return $query
            ->query(fn ($q) => $q->with('category'))
            ->paginate(20)
            ->appends($request->query());
    }
}
```

## Key Rules

1. Always set `SCOUT_QUEUE=true` in production — indexing should not block requests
2. Always define `toSearchableArray()` explicitly — never index sensitive data (passwords, tokens)
3. Always configure `filterableAttributes` before filtering — Meilisearch requires pre-declaration
4. Always use `shouldBeSearchable()` to exclude draft/deleted records from the index
5. Always run `scout:sync-index-settings` after changing index config — settings don't auto-apply
6. Use `->query()` for Eloquent eager loading — search engines don't know about relationships
7. Always use `->where()` for engine-level filters — faster than `->query()` post-filters
8. Always use `scout:import` for initial data — then rely on model observers for updates
9. Handle empty queries gracefully — `search('')` with filters works as browse/filter mode
10. Always paginate search results — never `->get()` unbounded searches in production
