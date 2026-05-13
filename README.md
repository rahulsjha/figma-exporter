# Figma Design Exporter

## Overview

A **production-grade Python pipeline** for exporting Figma design files to a local, structured, AI-friendly cache system. Built to eliminate repeated Figma API requests and provide optimized data for AI-assisted frontend generation.

**Designed for:**
- Cursor
- Claude
- OpenAI
- RAG (Retrieval-Augmented Generation) pipelines
- React/Tailwind code generation
- Large-scale design systems
- AI model training

---

## Features

### ✅ Complete Design Export
- Full file structure with all metadata
- Page extraction
- Frame/artboard extraction
- Component and variant extraction
- Group hierarchy preservation

### ✅ Design System Extraction
- **Typography** - font families, sizes, weights, line heights
- **Colors** - RGB/HSL values with semantic names
- **Spacing** - scales, padding, margins from auto-layout
- **Components** - library mapping with variants
- **Constraints** - responsive behavior tracking
- **Effects** - shadows, blurs, and effects
- **Auto-layout** - flexible layout configurations

### ✅ AI Optimization
- Normalized, structured JSON for AI consumption
- Embeddings-ready text chunks
- RAG (Retrieval-Augmented Generation) data preparation
- Semantic summaries and screen classifications
- Component relationship graphs
- Navigation flow mapping

### ✅ Smart Caching
- SHA-256 hash tracking for changes
- Incremental updates (no full re-export)
- Timestamp-based expiration
- Local metadata persistence
- Workspace-wide index
- Cache statistics

### ✅ Screenshot Export
- High-quality PNG exports (2x scale)
- Concurrent download management
- Readable filenames
- Automatic retry logic

### ✅ Production Quality
- Async/await throughout
- Exponential backoff retry logic
- Rate limit handling (Figma: 120 req/min)
- Concurrency control (5 concurrent)
- Comprehensive error handling
- Structured logging
- Type hints with Pydantic

---

## Architecture

```
Figma API
    ↓
Async HTTP Client (with retries & rate limiting)
    ↓
┌─────────────────────────────────────────┐
│ Cache Manager (hash tracking, metadata) │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ Design Extractors (colors, typo, etc.)  │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ Normalizers (AI-ready formatting)       │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│ Screenshot Handler (async downloads)    │
└─────────────────────────────────────────┘
    ↓
Local Cache Structure (figma-cache/)
```

---

## Directory Structure

```
figma-cache/
├── workspace-index.json          # Index of all cached files
├── files/
│   └── {FILE_KEY}/
│       ├── metadata.json         # Cache metadata & status
│       ├── full-file.json        # Complete Figma file export
│       ├── normalized-design.json # AI-ready normalized data
│       │
│       ├── pages/                # Page metadata
│       ├── frames/               # Frame data
│       ├── components/           # Component library
│       ├── variants/             # Component variants
│       ├── styles/               # Figma styles
│       ├── variables/            # Figma variables
│       ├── typography/           # Extracted typography
│       ├── tokens/               # Design tokens
│       ├── constraints/          # Constraint data
│       ├── screenshots/          # PNG exports
│       ├── svg-assets/           # SVG exports
│       ├── raster-assets/        # Raster assets
│       └── embeddings-ready/     # AI embedding chunks
│           ├── chunks.json       # Structured chunks
│           └── rag-ready.json    # RAG pipeline format
│
└── logs/                         # Execution logs
```

---

## Installation

### Prerequisites
- Python 3.11+
- pip or uv

### Setup

1. **Clone or navigate to project:**
```bash
cd figma-exporter
```

2. **Create virtual environment:**
```bash
python -m venv venv

# On Windows
.\venv\Scripts\activate

# On macOS/Linux
source venv/bin/activate
```

3. **Install dependencies:**
```bash
pip install -r requirements.txt
```

4. **Configure environment:**
```bash
cp .env.example .env
# Edit .env with your FIGMA_API_KEY
```

5. **Get Figma API Key:**
   - Go to [Figma Settings](https://www.figma.com/files/recent)
   - Account → Developer Settings → Personal access tokens
   - Create new token, copy to `.env`

---

## Usage

### Export a File

```bash
# Basic export (uses FIGMA_FILE_KEY from .env)
python main.py export

# Export specific file
python main.py export --file-key Cvt7Celq7ADl72iVs4zE0y

# Force refresh (bypass cache)
python main.py export --force

# Skip screenshot export
python main.py export --no-screenshots
```

### Refresh Cache

```bash
# Force refresh all
python main.py refresh

# Refresh specific file
python main.py refresh --file-key Cvt7Celq7ADl72iVs4zE0y
```

### Check Cache Status

```bash
# Show cache status
python main.py status

# Status for specific file
python main.py status --file-key Cvt7Celq7ADl72iVs4zE0y
```

### Clear Cache

```bash
# Clear specific file cache
python main.py clear-cache --file-key Cvt7Celq7ADl72iVs4zE0y

# Clear all cache
python main.py clear-cache --all
```

### API Health Check

```bash
# Verify Figma API access
python main.py health
```

### Logging

```bash
# Verbose logging
python main.py --log-level DEBUG export

# Custom cache directory
python main.py --cache-dir ./my-cache export
```

---

## Python API

### Direct Usage

```python
import asyncio
from src.config import Config
from src.exporter import FigmaExporter

async def main():
    config = Config()
    exporter = FigmaExporter(config)
    
    result = await exporter.export_file(
        file_key="Cvt7Celq7ADl72iVs4zE0y",
        force_refresh=False,
        export_screenshots=True
    )
    
    print(result)

asyncio.run(main())
```

### Using Cache Manager

```python
from src.cache_manager import CacheManager
from src.config import Config

config = Config()
cache = CacheManager(config)

# Load cached metadata
metadata = cache.load_metadata("Cvt7Celq7ADl72iVs4zE0y")

# Check if refresh needed
should_refresh = cache.should_refresh("Cvt7Celq7ADl72iVs4zE0y")

# Get cache stats
stats = cache.get_cache_stats()
print(f"Cache size: {stats['total_size_bytes'] / 1024 / 1024:.2f} MB")
```

### Using Extractors

```python
from src.extractors import DesignExtractor
import json

with open("full-file.json") as f:
    file_data = json.load(f)

# Extract design elements
colors = DesignExtractor.extract_colors(file_data)
typography = DesignExtractor.extract_typography(file_data)
components = DesignExtractor.extract_components(file_data)
frames = DesignExtractor.extract_frames(file_data)

print(f"Colors: {len(colors)}")
print(f"Typography: {len(typography)}")
print(f"Components: {len(components)}")
```

### Using Normalizers for AI

```python
from src.normalizers import DesignNormalizer
from src.extractors import DesignExtractor

# ... extract data as above ...

# Create AI-ready design system
design_system = DesignNormalizer.normalize_for_ai(
    file_data, colors, typography, components, frames, pages
)

# Export for RAG pipeline
rag_data = DesignNormalizer.export_for_rag(design_system)

# Create embeddings chunks
chunks = DesignNormalizer.create_embeddings_ready_chunks(design_system)

# Use in vector database, Claude, etc.
for chunk in chunks:
    print(f"Chunk type: {chunk['type']}")
    print(f"Content: {chunk['content'][:100]}...")
```

---

## Caching Strategy

### Cache Invalidation

The system uses **intelligent cache invalidation**:

1. **Content Hash Tracking**
   - SHA-256 hash of file JSON
   - Detects any changes automatically

2. **Timestamp-based Expiration**
   - Default: 24 hours
   - Configurable via `CACHE_MAX_AGE_HOURS`

3. **Incremental Updates**
   - Compares old vs. new hash
   - Skips re-export if unchanged
   - Enabled via `ENABLE_INCREMENTAL_UPDATES`

4. **Manual Override**
   - `--force` flag for CLI
   - `force_refresh=True` for API

### When Cache is Used

- If file hash unchanged ✅
- If exported < 24 hours ago ✅
- If export status is "completed" ✅

### Cache is Refreshed

- If `--force` flag used ❌
- If file hash changed ❌
- If cache expired ❌
- If first export ❌

---

## Rate Limiting

Figma API has **120 requests/minute** limit.

System implements:

```python
# Config defaults
API_RATE_LIMIT_PER_SECOND = 4  # Safe margin
MAX_CONCURRENT_REQUESTS = 5    # Connection pooling
API_MAX_RETRIES = 5            # Exponential backoff
API_INITIAL_BACKOFF_SECONDS = 1.0
API_MAX_BACKOFF_SECONDS = 60.0
```

**Retry behavior:**
- Failed requests: exponential backoff (1s, 2s, 4s, 8s, 16s, 32s, 60s)
- Rate limit (429): honored with retry-after header
- Timeout: retries with backoff
- Network error: retries with backoff

---

## Performance

### Benchmarks (approximate)

| Operation | Time | Notes |
|-----------|------|-------|
| Initial export | 30-60s | Depends on file size |
| Screenshot export (20 frames) | 15-30s | Parallel downloads |
| Cache hit | <1s | No API calls |
| Incremental update | 15-30s | Only changed elements |

### Optimization Tips

1. **Use `--no-screenshots`** for faster exports
2. **Set `CACHE_MAX_AGE_HOURS=48`** if files change infrequently
3. **Increase `MAX_CONCURRENT_REQUESTS`** for faster downloads (carefully)
4. **Schedule exports** during off-peak hours

---

## AI Integration

### For Claude via Cursor

Add normalized design data to context:

```markdown
Here's our design system:

{normalized-design.json}

Generate React components based on these designs.
```

### For RAG Pipelines

Use embeddings-ready data:

```python
import json
from pathlib import Path

rag_data = json.load(
    Path.home() / ".cache/figma-exporter/files/{FILE_KEY}/embeddings-ready/rag-ready.json"
)

# Index in vector database
# Use for semantic search + generation
```

### For Code Generation

Use normalized components:

```python
import json

normalized = json.load(
    Path.home() / ".cache/figma-exporter/files/{FILE_KEY}/normalized-design.json"
)

# Generate React components
for component in normalized["components"]:
    name = component["name"]
    width = component["size"]["width"]
    height = component["size"]["height"]
    # Generate code...
```

---

## Configuration

### Environment Variables

```bash
# Required
FIGMA_API_KEY=figd_xxx...

# Optional
FIGMA_FILE_KEY=Cvt7Celq7ADl72iVs4zE0y    # Default file
CACHE_ENABLED=true                       # Enable caching
CACHE_MAX_AGE_HOURS=24                   # Cache expiration
SCREENSHOT_ENABLED=true                  # Export PNGs
SCREENSHOT_SCALE=2.0                     # 2x resolution
LOG_LEVEL=INFO                           # DEBUG, INFO, WARNING, ERROR
API_RATE_LIMIT_PER_SECOND=4              # Requests/sec
API_TIMEOUT_SECONDS=60                   # HTTP timeout
API_MAX_RETRIES=5                        # Retry attempts
MAX_CONCURRENT_REQUESTS=5                # Parallel downloads
```

### Programmatic Configuration

```python
from src.config import Config
from pathlib import Path

config = Config(cache_dir=Path("./my-cache"))
config.SCREENSHOT_SCALE = 3.0
config.API_RATE_LIMIT_PER_SECOND = 2
```

---

## Troubleshooting

### API Key Error

```
FIGMA_API_KEY environment variable not set
```

**Solution:**
```bash
# Set in .env
FIGMA_API_KEY=figd_xxx...

# Or export
export FIGMA_API_KEY=figd_xxx...
```

### Rate Limited

```
429 Rate limit exceeded
```

**Solution:**
```bash
# Reduce concurrent requests
python main.py --export  # Waits automatically
```

Or configure:
```python
config.API_RATE_LIMIT_PER_SECOND = 1  # More conservative
```

### Timeout

```
Request timeout after 60s
```

**Solution:**
```bash
# Increase timeout
# In .env: API_TIMEOUT_SECONDS=120

# Or config
config.API_TIMEOUT_SECONDS = 120
```

### Cache Issues

```
Cache corrupted or inconsistent
```

**Solution:**
```bash
# Clear specific file cache
python main.py clear-cache --file-key Cvt7Celq7ADl72iVs4zE0y

# Or clear all
python main.py clear-cache --all
```

---

## Development

### Project Structure

```
figma-exporter/
├── src/
│   ├── __init__.py
│   ├── config.py              # Configuration
│   ├── models.py              # Pydantic models
│   ├── figma_client.py        # Async Figma API
│   ├── cache_manager.py       # Local cache
│   ├── extractors.py          # Design extraction
│   ├── normalizers.py         # AI normalization
│   ├── screenshot_handler.py  # Screenshot download
│   ├── exporter.py            # Main orchestrator
│   └── cli.py                 # CLI interface
├── main.py                    # Entry point
├── requirements.txt           # Dependencies
├── .env.example               # Environment template
└── README.md                  # This file
```

### Testing

```bash
# Install test dependencies
pip install pytest pytest-asyncio

# Run tests
pytest

# With coverage
pytest --cov=src
```

### Code Style

```bash
# Format code
black src/

# Sort imports
isort src/

# Type check
mypy src/
```

---

## Performance Tips

### Memory Usage

For large files (>100MB):
- Export in batches
- Increase `API_TIMEOUT_SECONDS`
- Reduce `MAX_CONCURRENT_REQUESTS`

### Network Optimization

- Use wired connection for stability
- Export during off-peak hours (fewer users)
- Cache enables reuse - only refresh when needed

### CPU Usage

- Minimal - mostly I/O bound
- JSON parsing for large files
- Can be optimized with `ujson` if needed

---

## Scaling Considerations

### Multiple Workspaces

```python
from src.exporter import FigmaExporter

files_to_export = [
    "Cvt7Celq7ADl72iVs4zE0y",
    "AnotherFileKey123",
    "ThirdFileKey456",
]

for file_key in files_to_export:
    result = asyncio.run(exporter.export_file(file_key))
    print(f"Exported {file_key}: {result['success']}")
```

### Scheduled Exports

```bash
# macOS/Linux cron
0 2 * * * cd /path/to/figma-exporter && python main.py refresh

# Windows Task Scheduler
# Schedule: python main.py refresh
# Time: 2:00 AM daily
```

### Incremental Syncing

```python
# Only exports if file changed
await exporter.export_file(file_key, force_refresh=False)

# No API calls if unchanged
```

---

## Production Checklist

- [ ] Test with actual Figma API key
- [ ] Verify cache directory has write permissions
- [ ] Set appropriate `CACHE_MAX_AGE_HOURS`
- [ ] Configure logging level for production
- [ ] Test retry logic (disable internet briefly)
- [ ] Monitor cache size growth
- [ ] Set up scheduled exports
- [ ] Document file keys for your team
- [ ] Backup cache periodically
- [ ] Monitor API usage (Figma dashboard)

---

## License

MIT

---

## Support

For issues or questions:
1. Check [Figma API Documentation](https://www.figma.com/developers/api)
2. Review configuration in `.env.example`
3. Enable `LOG_LEVEL=DEBUG` for verbose output
4. Check cache status: `python main.py status`

---

## Changelog

### v1.0.0 (Initial Release)
- Complete Figma export pipeline
- Smart caching with hash tracking
- Design system extraction
- AI-friendly normalization
- Screenshot export
- CLI interface
- Production-grade error handling
# figma-exporter
