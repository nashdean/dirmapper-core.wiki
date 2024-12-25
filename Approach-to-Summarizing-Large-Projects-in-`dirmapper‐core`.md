# Directory Summarization Issue in `dirmapper-core`
> The following wiki was written for planning `v0.2.3`

**Summary**:  
This page documents an issue encountered when summarizing large directory structures, such as `dirmapper-core`, using the Directory Summarizer. A JSON Parse error was identified during API requests due to exceeding token limits for large inputs. This issue poses challenges for building a scalable summarization feature, especially for complex directory structures.

---

## Problem Statement

When summarizing large directory structures like the example below, the system fails to produce concise summaries due to token limitations in the API:

```
/my/project/dirmapper-core
├── .git/
├── .github/
│   └── workflows/
│       ├── publish.yml
│       └── release.yml
├── .gitignore
├── CHANGELOG.md
├── dirmapper_core/
│   ├── __init__.py
│   ├── ai/
│   │   ├── __init__.py
│   │   ├── content_generator.py
│   │   └── summarizer.py
│   ├── data/
│   │   └── .mapping-ignore
│   ├── formatter/
│   │   ├── __init__.py
│   │   ├── format_instruction.py
│   │   └── formatter.py
│   ├── generator/
│   │   ├── __init__.py
│   │   └── directory_structure_generator.py
│   ├── ignore/
│   │   ├── __init__.py
│   │   ├── ignore_list_reader.py
│   │   └── path_ignorer.py
│   ├── models/
│   │   ├── directory_item.py
│   │   └── directory_structure.py
│   ├── sort/
│   │   ├── __init__.py
│   │   └── sorting_strategy.py
│   ├── styles/
│   │   ├── __init__.py
│   │   ├── base_style.py
│   │   ├── flat_list_style.py
│   │   ├── html_style.py
│   │   ├── indentation_style.py
│   │   ├── json_style.py
│   │   ├── list_style.py
│   │   └── tree_style.py
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── constants.py
│   │   ├── logger.py
│   │   └── utils.py
│   └── writer/
│       ├── __init__.py
│       ├── structure_writer.py
│       ├── template_parser.py
│       └── template_writer.py
├── LICENSE
├── Makefile
├── pyproject.toml
├── README.md
├── requirements.txt
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── test_cli_utils.py
    ├── test_directory_structure_generator.py
    ├── test_ignore_list_reader.py
    └── test_path_ignorer.py
```

**Observed Error**: JSON Parse error when passing large structures in the summarization API request.  
**Root Cause**: Exceeding the token limit for the model's input prompt.

---

## Potential Solutions

### 1. Increase `max_tokens`

- **Description**: Adjust the `max_tokens` parameter in API calls.
- **Pros**: Simple to implement, accommodates moderately large structures.
- **Cons**: Limited by the model’s maximum token limit (e.g., 4,096 or 8,192 tokens). Not scalable for extremely large directories.

### 2. Chunk Directory Structures

- **Description**: Break the directory structure into smaller chunks and summarize each part separately.
- **Pros**: Allows handling of arbitrarily large directories.
- **Cons**: Requires more complex merging logic to combine partial summaries.

### 3. Omit Large Summaries

- **Description**: Skip detailed summaries for large files or directories during the final summarization pass.
- **Pros**: Reduces token usage, faster processing.
- **Cons**: Loss of context may reduce the accuracy of cross-file summaries.

### 4. Summarize Files Separately, Then Combine

- **Description**: Summarize each file independently, store summaries in metadata, and use only short summaries during directory-level summarization.
- **Pros**: Maintains detailed file context while keeping final directory-level summaries concise.
- **Cons**: Increases complexity, as multiple summarization steps are required.

---

## Recommended Hybrid Approach

**Goal**: Preserve context while minimizing token usage and cost.  

### Steps:
1. **File-Level Summarization**:  
   - Summarize each file individually.
   - Store the summary in `DirectoryItem.metadata['summary']`.

2. **Short Summaries**:  
   - Create concise summaries (50–100 words) for each file from the full summary.
   - Store in `DirectoryItem.metadata['short_summary']`.

3. **Directory-Level Summarization**:  
   - Construct a representation using only `short_summary`.
   - Chunk the directory if necessary to keep under token limits.

4. **Merge Partial Results**:  
   - Combine partial summaries into a single cohesive output using a `_merge_summaries` function.

---

## Implementation Example
Below is a pseudo-code implementation of the approach I plan to take:

### File Summarization:
```python
for file_item in directory_structure.items:
    file_item.metadata['summary'] = summarize_file(file_item)
```

### Short Summaries:
```python
for file_item in directory_structure.items:
    long_summary = file_item.metadata['summary']
    short_summary = truncate_summary(long_summary, max_length=100)
    file_item.metadata['short_summary'] = short_summary
```

### Directory-Level Summarization:
```python
partial_structure = directory_structure.to_dict(['type', 'short_summary'])
summarize_directory(partial_structure)
```

### Merge Results:
```python
final_summary = merge_partial_summaries(partial_results)
```

---

## Conclusion

This hybrid strategy provides a balance between accuracy, speed, and cost. By breaking the process into manageable steps, `dirmapper-core` can effectively summarize even large directory structures without hitting token limits. Future updates may include caching summaries for unchanged files and optimizing chunking strategies for better scalability.