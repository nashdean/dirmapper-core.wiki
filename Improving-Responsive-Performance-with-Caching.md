# Improving Performance with API Caching
> The following wiki was written for the release of `v0.2.4`

## Introduction
The caching logic in the dirmapper-core library is designed to optimize the summarization process by storing and retrieving summaries of directory structures and files. This helps avoid redundant API calls, improving performance and reducing costs. The caching logic is implemented using the SummaryCache class and the cached_api_call decorator.

## SummaryCache Class
The SummaryCache class is responsible for managing the cache. It uses the diskcache library to store cache entries on disk. Here are the key components and methods of the SummaryCache class:
1. **Initialization**
```python
def __init__(self, cache_dir: str = ".summary_cache", ttl_days: int = 30):
    self.cache = diskcache.Cache(cache_dir)
    self.ttl = ttl_days * 24 * 60 * 60  # Convert days to seconds
    self.hits = 0
    self.misses = 0
```
* Initializes the cache directory and sets the time-to-live (TTL) for cache entries.
* Tracks cache hits and misses for performance monitoring.

2. **Generating Cache Keys**:
* **get_directory_key**: Generates a cache key for directory summaries based on the directory path, contents hash, and level.
* **get_parent_context_key**: Generates a cache key for parent directory context based on the directory path and parent level.
* **get_cache_key**: Generates a cache key from normalized content and context.
* **get_chunk_key**: Generates a cache key for file chunks based on the file name, chunk index, and total chunks.

3. **Normalization Methods**:
* **_normalize_content**: Normalizes content by removing whitespace variations and common variable content like timestamps.
* **_normalize_context**: Normalizes context information by removing path variations and user-specific paths.

4. **Cache Operations**:
**get**: Retrieves a cached summary if it exists and is not expired.
```python
def get(self, key: str) -> Optional[Dict]:
    try:
        result = self.cache.get(key)
        if result is not None:
            self.hits += 1
            logger.debug(f"Cache hit [{self.hits} hits, {self.misses} misses]")
        else:
            self.misses += 1
            logger.debug(f"Cache miss [{self.hits} hits, {self.misses} misses]")
        return result
    except Exception as e:
        logger.error(f"Cache retrieval error: {str(e)}")
        return None
```

* **set**: Stores a summary in the cache with a TTL.
```python
def set(self, key: str, value: Dict):
    try:
        self.cache.set(key, value, expire=self.ttl)
    except Exception as e:
        logger.error(f"Cache storage error: {str(e)}")
```

* **get_stats**: Retrieves cache performance statistics (hits, misses, hit rate).

## cached_api_call Decorator
The cached_api_call decorator is used to cache the results of API calls. It wraps a function and checks the cache before making the API call. If a cached result is found, it is returned; otherwise, the API call is made, and the result is cached.
```python
def cached_api_call(func):
    @functools.wraps(func)
    def wrapper(self, *args, **kwargs):
        if not hasattr(self, 'cache'):
            return func(self, *args, **kwargs)

        try:
            # Get the DirectoryStructure object and file name from args
            directory_structure = args[0] if args and isinstance(args[0], DirectoryStructure) else None
            file_name = args[0] if args and isinstance(args[0], str) else "unknown"
            if directory_structure:
                if directory_structure.items:
                    file_name = "DirectoryStructure @"+directory_structure.items[0].path.split('/')[-1]
                else:
                    file_name = directory_structure.content_hash
            
            # Generate cache key components
            components = [
                func.__name__,
                directory_structure.content_hash if directory_structure else '',
                str(kwargs)
            ]
            
            cache_key = self.cache.get_cache_key(
                '_'.join(components),
                getattr(self, 'cache_context', '')
            )
            
            cached_result = self.cache.get(cache_key)
            if cached_result is not None:
                logger.info(f"🔵 Using cached summary for {file_name}")
                return cached_result
            
            logger.info(f"🔴 Cache miss - sending API request for {file_name}")
            result = func(self, *args, **kwargs)
            
            # Store in cache if result is valid
            if result and (isinstance(result, dict) and any(result.values())):
                self.cache.set(cache_key, result)
            
            stats = self.cache.get_stats()
            logger.info(f"Cache stats: {stats['hits']} hits, {stats['misses']} misses "
                       f"({stats['hit_rate']:.1f}% hit rate)")
            
            return result
            
        except Exception as e:
            logger.error(f"Cache operation failed for {file_name}: {str(e)}")
            return func(self, *args, **kwargs)
            
    return wrapper
```

## How Caching Works in Summarizer
### Initialization:

* The SummaryCache instance is initialized in the DirectorySummarizer and FileSummarizer classes.
* The cache directory and TTL are configured based on the provided configuration.

### Generating Cache Keys:

* Cache keys are generated based on the directory path, contents hash, and level for directory summaries.
* For file chunks, cache keys are generated based on the file name, chunk index, and total chunks.

### Caching API Calls:

* The cached_api_call decorator is used to cache the results of API calls in the _summarize_directory_structure_api and _summarize_purpose_api methods.
* Before making an API call, the decorator checks the cache for an existing result.
* If a cached result is found, it is returned; otherwise, the API call is made, and the result is cached.

### Cache Operations:

* The `get` method retrieves cached summaries if they exist and are not expired.
* The `set` method stores summaries in the cache with a TTL.
* Cache `hits` and `misses` are logged for performance monitoring.
* By using the `SummaryCache` class and the `cached_api_call` decorator, the dirmapper-core library efficiently caches and retrieves summaries, reducing redundant API calls and improving performance.