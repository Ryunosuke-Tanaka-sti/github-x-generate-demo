# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an automated X (Twitter) post generation system that analyzes SIOS Tech Lab blog articles and generates three differentiated patterns of social media posts using Claude API. The system emphasizes accuracy by avoiding exaggerated claims and ensuring link card display optimization.

## Architecture

The system follows a pipeline architecture:
1. HTML fetching from tech-lab.sios.com articles (`scripts/fetch_html_from_techlab.py`)
2. Content analysis using Claude API with custom prompts (`prompts/system_prompt.md`)
3. Generation of 3 distinct post patterns (`scripts/generate_posts_with_cache.py`)
4. Output to Markdown files in `posts/` directory

Key components:
- **Claude API Integration**: `scripts/simple_claude_api.py` handles API communication with prompt caching for efficiency
- **Post Generation**: `scripts/generate_posts_with_cache.py` orchestrates the entire generation process including technical analysis and validation
- **System Prompt**: `prompts/system_prompt.md` contains the core logic for content analysis and post generation patterns
- **GitHub Actions**: `.github/workflows/generate_PR_from_issue.yaml` automates the entire workflow from issue creation to PR generation

## Commands

### Python Environment Setup
```bash
pip install -r requirements.txt
```

### Fetch HTML from Tech Lab Article
```bash
export URL="https://tech-lab.sios.com/archives/48173"
python scripts/fetch_html_from_techlab.py
```

### Generate X Posts
```bash
export ANTHROPIC_API_KEY="your-api-key"
export HTML_FILE="html_cache/sample.html"
python scripts/generate_posts_with_cache.py

# With custom output
export FILENAME="posts/my-output.md"
python scripts/generate_posts_with_cache.py

# Debug mode
export DEBUG_MODE="true"
python scripts/generate_posts_with_cache.py
```

### Code Formatting
```bash
black scripts/ --line-length 88
```

### Running Tests
```bash
# Run dummy test script
python scripts/dummy.py

# Test with sample HTML
export HTML_FILE="html_cache/sample.html"
export DEBUG_MODE="true"
python scripts/generate_posts_with_cache.py
```

## Environment Variables

Required:
- `ANTHROPIC_API_KEY`: Claude API key for content generation

For post generation:
- `HTML_FILE`: Path to input HTML file (required)
- `FILENAME`: Output file path (optional, auto-generated if not specified)
- `DEBUG_MODE`: Enable debug output (optional, default: false)
- `CACHE_ENABLED`: Enable prompt caching (optional, default: true)

For HTML fetching:
- `URL`: Target article URL from tech-lab.sios.com (must match pattern: `https://tech-lab.sios.jp/archives/{数字}`)

## Post Generation Patterns

The system generates three distinct patterns optimized for 260 characters maximum:
- **Pattern A**: Effect-focused with numerical appeals (Before/After improvements)
- **Pattern B**: Problem empathy and solution proposals (reader pain points)
- **Pattern C**: Technology trends and learning promotion (skill development focus)

## Automated Workflow

The repository uses GitHub Issues and Actions for fully automated operation:

1. **Create Issue**: Title must be a tech-lab.sios.jp article URL
2. **Automatic Processing**: 
   - Validates URL format and dependencies
   - Fetches HTML content
   - Generates 3 post patterns with Claude API
   - Creates PR with generated content
3. **Review & Merge**: Review generated posts in PR before merging

## Key Implementation Details

- **Prompt Caching**: Reduces API costs by ~37% through cache-aware prompting
- **HTML Extraction**: Removes unnecessary elements, focuses on article content
- **Validation**: Checks for exaggerated claims and ensures factual accuracy
- **Link Card Optimization**: Ensures proper URL placement for X's link card display
- **Error Handling**: Comprehensive error reporting through GitHub Issue comments