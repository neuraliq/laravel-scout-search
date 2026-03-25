# Search Autocomplete & UI Patterns

## Autocomplete API Endpoint

```php
Route::get('/api/search/suggest', function (Request $request) {
    $request->validate(['q' => 'required|string|min:2|max:100']);

    $results = Product::search($request->q)
        ->query(fn ($q) => $q->select(['id', 'name', 'slug', 'price']))
        ->take(5)
        ->get()
        ->map(fn ($product) => [
            'id' => $product->id,
            'name' => $product->name,
            'url' => "/products/{$product->slug}",
            'price' => '$' . number_format($product->price, 2),
        ]);

    return response()->json($results);
})->middleware('throttle:60,1');
```

## Vue Autocomplete Component

```vue
<script setup lang="ts">
import { ref, watch } from 'vue'
import { useDebounceFn } from '@vueuse/core'

const query = ref('')
const suggestions = ref([])
const isOpen = ref(false)

const search = useDebounceFn(async (q: string) => {
    if (q.length < 2) {
        suggestions.value = []
        return
    }

    const { data } = await axios.get('/api/search/suggest', { params: { q } })
    suggestions.value = data
    isOpen.value = data.length > 0
}, 300)

watch(query, (val) => search(val))
</script>

<template>
    <div class="relative">
        <input
            v-model="query"
            type="search"
            placeholder="Search products..."
            @focus="isOpen = suggestions.length > 0"
            @blur="setTimeout(() => isOpen = false, 200)"
        />
        <ul v-if="isOpen" class="absolute w-full bg-white shadow-lg rounded-b-lg z-50">
            <li v-for="item in suggestions" :key="item.id">
                <a :href="item.url" class="flex justify-between p-3 hover:bg-gray-50">
                    <span>{{ item.name }}</span>
                    <span class="text-gray-500">{{ item.price }}</span>
                </a>
            </li>
        </ul>
    </div>
</template>
```

## Livewire Search Component

```php
class SearchBar extends Component
{
    #[Url]
    public string $q = '';

    #[Computed]
    public function results()
    {
        if (strlen($this->q) < 2) return collect();

        return Product::search($this->q)
            ->query(fn ($query) => $query->select(['id', 'name', 'slug', 'price']))
            ->take(5)
            ->get();
    }

    public function render()
    {
        return view('livewire.search-bar');
    }
}
```

```blade
<div>
    <input wire:model.live.debounce.300ms="q" placeholder="Search..." />

    @if($this->results->isNotEmpty())
        <ul class="absolute bg-white shadow-lg rounded">
            @foreach($this->results as $product)
                <li wire:key="{{ $product->id }}">
                    <a href="/products/{{ $product->slug }}">
                        {{ $product->name }} — ${{ number_format($product->price, 2) }}
                    </a>
                </li>
            @endforeach
        </ul>
    @endif
</div>
```
