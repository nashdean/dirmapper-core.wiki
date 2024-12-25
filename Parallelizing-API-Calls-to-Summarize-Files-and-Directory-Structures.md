# Improving the Performance with Parallelization
> This wiki was written for `v0.2.4`

## Introduction
In the **dirmapper-core** library, parallelization is used to speed up the processing of large files and multiple file summaries. This is achieved using Python's [concurrent.futures.ThreadPoolExecutor](vscode-file://vscode-app/Applications/Visual%20Studio%20Code%202.app/Contents/Resources/app/out/vs/code/electron-sandbox/workbench/workbench.html) to run tasks concurrently. Here’s a detailed explanation of how parallelization is implemented for chunking and file summaries:

## Parallelization in File Summarization
1. **Summarizing Multiple Files in Parallel**
The `summarize_items_parallel` method in the `FileSummarizer` class processes multiple `DirectoryItem` objects concurrently. This method uses a thread pool to distribute the summarization tasks across multiple threads.
```python
def summarize_items_parallel(self, items: List[DirectoryItem], max_words: int = 100) -> Dict[str, Dict]:
    """
    Summarize multiple DirectoryItems in parallel.

    Args:
        items (List[DirectoryItem]): List of DirectoryItems to summarize
        max_words (int): Maximum words per summary

    Returns:
        Dict[str, Dict]: Dictionary mapping file paths to their summaries
    """
    if self.is_local:
        logger.warning('Local summarization is not implemented yet.')
        return {item.path: {"summary": "", "short_summary": ""} for item in items}

    # Filter out items that don't need summarization
    items_to_summarize = [
        item for item in items 
        if item.metadata.get('type') == 'file' 
        and (not item.summary or item.content_hash != item.metadata.get('content_hash'))
    ]

    if not items_to_summarize:
        return {}

    # Process items in batches to avoid overwhelming the API
    results = {}
    for i in range(0, len(items_to_summarize), self.batch_size):
        batch = items_to_summarize[i:i + self.batch_size]
        batch_results = self._process_batch(batch, max_words)
        results.update(batch_results)
        
        # Small delay between batches to help with rate limiting
        if i + self.batch_size < len(items_to_summarize):
            time.sleep(1)

    return results
```
2. **Processing a Batch of Files**
The `_process_batch` method processes a batch of `DirectoryItem` objects using a thread pool. Each file is summarized in a separate thread.
```python
def _process_batch(self, items: List[DirectoryItem], max_words: int) -> Dict[str, Dict]:
    """
    Process a batch of items using a thread pool.

    Args:
        items (List[DirectoryItem]): Batch of items to process
        max_words (int): Maximum words per summary

    Returns:
        Dict[str, Dict]: Dictionary mapping file paths to their summaries
    """
    results = {}
    with ThreadPoolExecutor(max_workers=self.max_workers) as executor:
        future_to_item = {
            executor.submit(self._summarize_item, item, max_words): item
            for item in items
        }

        for future in as_completed(future_to_item):
            item = future_to_item[future]
            try:
                summary_result = future.result()
                if summary_result:
                    results[item.path] = summary_result
                    # Update the item with new summaries
                    item.summary = summary_result.get('summary', '')
                    item.short_summary = summary_result.get('short_summary', '')
                    item.metadata['content_hash'] = item.content_hash
            except Exception as e:
                logger.error(f"Error processing {item.path}: {str(e)}")
                results[item.path] = {"summary": "", "short_summary": ""}

    return results
```
## Parallelization in Chunking Large Files
1. **Summarizing Large Content by Splitting into Chunks**
The `_summarize_large_content` method splits large content into smaller chunks and processes each chunk in parallel using a thread pool.
```
def _summarize_large_content(self, file_name: str, content: str, max_words: int) -> dict:
    """
    Summarizes large content by splitting it into chunks.

    Args:
        file_name (str): The name of the file.
        content (str): The content to summarize.
        max_words (int): The maximum number of words for the summary.

    Returns:
        dict: The combined summary of all chunks and a short summary.
    """
    chunks = [content[i:i + self.chunk_size] for i in range(0, len(content), self.chunk_size)]
    total_chunks = len(chunks)
    summaries = []

    with ThreadPoolExecutor(max_workers=self.concurrent_chunks) as executor:
        futures = []
        for idx, chunk in enumerate(chunks):
            chunk_key = self.cache.get_chunk_key(file_name, idx, total_chunks)
            cached_result = self.cache.get(chunk_key)
            
            if cached_result:
                logger.info(f"🔵 Using cached chunk {idx + 1}/{total_chunks} for {file_name}")
                summaries.append(cached_result.get('summary', ''))
                continue

            future = executor.submit(
                self._summarize_chunk,
                chunk_key,
                file_name,
                chunk,
                max_words,
                idx,
                total_chunks
            )
            futures.append(future)

        for future in as_completed(futures):
            try:
                result = future.result()
                if result and result.get('summary'):
                    summaries.append(result['summary'])
            except Exception as e:
                logger.error(f"Error processing chunk: {str(e)}")

    # Combine and summarize
    if not summaries:
        return {"summary": "", "short_summary": ""}

    combined_summary = "\n".join(summaries)
    final_key = self.cache.get_chunk_key(file_name, -1, total_chunks)  # Special key for final summary
    
    cached_final = self.cache.get(final_key)
    if cached_final:
        logger.info(f"🔵 Using cached final summary for {file_name}")
        return cached_final

    # Generate final summaries
    final_result = self._summarize_purpose_api(file_name, combined_summary, max_words)
    if final_result:
        self.cache.set(final_key, final_result)

    return final_result
```
2. **Summarizing a Single Chunk**
The `_summarize_chunk` method processes a single chunk of content. It uses caching to avoid redundant API calls.
```python
def _summarize_chunk(self, chunk_key: str, file_name: str, chunk: str, 
                    max_words: int, chunk_idx: int, total_chunks: int) -> Dict[str, str]:
    """Summarize a single chunk with caching."""
    try:
        cached_result = self.cache.get(chunk_key)
        if cached_result:
            logger.info(f"🔵 Using cached chunk {chunk_idx + 1}/{total_chunks} for {file_name}")
            return cached_result

        logger.info(f"🔄 Processing chunk {chunk_idx + 1}/{total_chunks} for {file_name}")
        result = self._summarize_purpose_api(
            f"{file_name}_chunk_{chunk_idx}",
            chunk,
            max_words
        )
        
        if result and result.get('summary'):
            self.cache.set(chunk_key, result)
        
        return result
    except Exception as e:
        logger.error(f"Error processing chunk {chunk_idx + 1}/{total_chunks}: {str(e)}")
        return {"summary": "", "short_summary": ""}
```
## Summary
1. **Summarizing Multiple Files in Parallel**: The `summarize_items_parallel` method processes multiple `DirectoryItem` objects concurrently using a thread pool. This speeds up the summarization process by distributing tasks across multiple threads.
1. **Processing a Batch of Files**: The `_process_batch` method processes a batch of files using a thread pool, where each file is summarized in a separate thread.
1. **Summarizing Large Content by Splitting into Chunks**: The `_summarize_large_content` method splits large content into smaller chunks and processes each chunk in parallel using a thread pool. This ensures that large files are summarized efficiently.
1. **Summarizing a Single Chunk**: The `_summarize_chunk` method processes a single chunk of content and uses caching to avoid redundant API calls.

By using parallelization, the **dirmapper-core** library efficiently handles large files and multiple file summaries, significantly improving performance and reducing the time required for summarization tasks.
