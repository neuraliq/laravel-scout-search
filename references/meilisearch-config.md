# Meilisearch Configuration

## Docker Setup

```yaml
# docker-compose.yml
services:
  meilisearch:
    image: getmeili/meilisearch:v1.7
    ports: ['7700:7700']
    volumes:
      - meili_data:/meili_data
    environment:
      MEILI_MASTER_KEY: ${MEILISEARCH_KEY}
      MEILI_ENV: production
      MEILI_MAX_INDEXING_MEMORY: 1Gi

volumes:
  meili_data:
```

## Index Settings

```php
// config/scout.php
'meilisearch' => [
    'host' => env('MEILISEARCH_HOST', 'http://localhost:7700'),
    'key' => env('MEILISEARCH_KEY'),
    'index-settings' => [
        \App\Models\Product::class => [
            'filterableAttributes' => [
                'category', 'brand', 'in_stock',
                'price', 'rating', 'tags',
            ],
            'sortableAttributes' => [
                'price', 'rating', 'created_at', 'name',
            ],
            'searchableAttributes' => [
                'name',        // Highest priority
                'description',
                'brand',
                'category',
                'tags',        // Lowest priority
            ],
            'rankingRules' => [
                'words',
                'typo',
                'proximity',
                'attribute',
                'sort',
                'exactness',
            ],
            'stopWords' => ['the', 'a', 'an', 'is', 'at', 'of'],
            'synonyms' => [
                'phone' => ['mobile', 'cellphone', 'smartphone'],
                'laptop' => ['notebook', 'computer'],
            ],
            'typoTolerance' => [
                'minWordSizeForTypos' => [
                    'oneTypo' => 4,
                    'twoTypos' => 8,
                ],
            ],
            'pagination' => ['maxTotalHits' => 10000],
        ],
    ],
],
```

## Apply Settings

```bash
php artisan scout:sync-index-settings
```

## Faceted Search

```php
// Get facets (category counts) alongside results
$results = Product::search('shoes')
    ->options(['facets' => ['category', 'brand']])
    ->raw();

// $results['facetDistribution'] contains:
// ['category' => ['sneakers' => 15, 'boots' => 8], 'brand' => [...]]
```

## Multi-Index Search

```php
// Search across multiple models
use Meilisearch\Client;

$client = app(Client::class);
$results = $client->multiSearch([
    ['indexUid' => 'products_index', 'q' => $query, 'limit' => 5],
    ['indexUid' => 'articles_index', 'q' => $query, 'limit' => 3],
]);
```

## Production Checklist

```
[ ] Set MEILI_ENV=production (disables analytics, increases security)
[ ] Set a strong MEILI_MASTER_KEY
[ ] Use API keys with limited permissions (search-only for frontend)
[ ] Set SCOUT_QUEUE=true
[ ] Configure max indexing memory based on server RAM
[ ] Run scout:sync-index-settings after deploying index changes
[ ] Monitor index size: GET /stats
```
