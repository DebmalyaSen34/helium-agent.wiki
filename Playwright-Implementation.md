# Playwright Integration & Hybrid Fetching Engine

This document details the optional migration away from a self-hosted SearxNG Docker container, prioritizing DuckDuckGo search, and implementing a high-performance **Playwright-based hybrid scraping engine** for Helium.

---

## 1. Architectural & Workflow Overview

```
                        +----------------------------+
                        |   User Search / Crawl      |
                        +----------------------------+
                                      |
                                      v
                        +----------------------------+
                        |  Phase 1: requests.get()   |
                        +----------------------------+
                                      |
                +---------------------+---------------------+
                | (Success & >200 chars)                    | (Failure, <200 chars, or JS Warning)
                v                                           v
    +------------------------+                  +------------------------+
    | Extract text with BS4  |                  |  Playwright Enabled?   |
    +------------------------+                  +------------------------+
                |                                           |
                |                                   +-------+-------+
                |                                   | Yes           | No
                |                                   v               v
                |                       +------------------------+  +----------------------+
                |                       |   Phase 2: Launch      |  | Return legacy        |
                |                       |  Headless Chromium     |  | requests errors      |
                |                       +------------------------+  +----------------------+
                |                                   |
                |                                   v
                |                       +------------------------+
                |                       | Wait for dynamic DOM & |
                |                       | extract rendered text  |
                |                       +------------------------+
                |                                   |
                +---------------------+-------------+
                                      |
                                      v
                        +----------------------------+
                        | Return Structured Content  |
                        +----------------------------+
```

### The Problem with SearxNG
Previously, web searches and dynamic crawling required a self-hosted SearxNG instance running in Docker. Running SearxNG locally is slow, complex, and prone to search engine blocking and rate-limits.

### The Solution: Playwright + DuckDuckGo Search (DDGS)
We replaced this strict dependency with a dual-capability architecture:
1. **DuckDuckGo Search Prioritization**: Reordered search providers to query the free, public DuckDuckGo API (`DdgsProvider`) first. If it returns sufficient results, the search loop breaks early, completely avoiding querying any local SearxNG Docker container.
2. **Playwright Hybrid Scraping**: Page crawling is upgraded from static HTTP `requests` to a browser-based parser that executes Javascript, rendering modern SPA (Single Page Applications) and bypassing basic anti-bot challenges.

---

## 2. The Hybrid Fetcher State Machine

The refactored `ContentFetcher` in [tools/search/fetcher.py](file:///Users/debmalyasen/developement/jarvis/tools/search/fetcher.py) uses a two-phase fetching strategy to combine speed and thoroughness:

### Phase 1: Fast Crawl (`requests` + `BeautifulSoup`)
- Attempts to download the target URL using a standard, low-overhead HTTP GET request.
- If it resolves successfully with a rich, static text layout, the fetcher returns immediately, avoiding the overhead of launching a browser.

### Phase 2: Browser Fallback (Headless Playwright)
If Phase 1 detects any of the following triggers, the system automatically spins up a headless **Playwright Chromium** session:
- **HTTP/Connection Error**: The standard client was blocked, timed out, or rejected (e.g. Cloudflare challenges).
- **Empty/Short Content**: The extracted text is less than 200 characters, indicating a dynamic Single Page Application (like React, Vue, or Angular) that renders entirely in the client.
- **Javascript Warnings**: The extracted text contains boilerplate warning phrases such as `"JavaScript is required"`, `"enable JavaScript to view"`, or `"js is disabled"`.

---

## 3. Optional Configuration & Lazy Imports

Because installing browser binaries (~150-250MB) may be heavy for some environments, Playwright is implemented as an **optional, configurable fallback**.

### settings.toml Configuration
Configurations are managed under the `[browser]` section in [config/settings.toml](file:///Users/debmalyasen/developement/jarvis/config/settings.toml):
```toml
[browser]
use_playwright = true              # Toggle Playwright browser loading
fallback_only = true               # Use requests first, fallback to Playwright only if requests fails/returns JS warnings
timeout_seconds = 8.0              # Timeout for browser loads
headless = true                    # Run headless mode
```

### Safe Lazy Loading
To prevent startup crashes in environments where Playwright is not installed, the import of `playwright.sync_api` is isolated inside the private method `_fetch_with_playwright`:

```python
def _fetch_with_playwright(self, url: str) -> tuple[str, str]:
    try:
        from playwright.sync_api import sync_playwright
    except ImportError as e:
        raise ImportError(
            "Playwright is enabled but not installed in the environment. "
            "Please run: pip install playwright && playwright install chromium"
        ) from e
```
If Playwright is turned off or not installed, the pipeline falls back entirely to standard requests.

---

## 4. Standalone `browse_url` Tool

We added a dedicated, standalone tool [tools/search/browse_url.py](file:///Users/debmalyasen/developement/jarvis/tools/search/browse_url.py) registered in the assistant's tool-registry [tools/registry.py](file:///Users/debmalyasen/developement/jarvis/tools/registry.py).

This allows the agent to actively browse specific links provided directly by the user:

```xml
<available_tools>
8. browse_url(url: str) - Navigates to a specific website, executes JavaScript using Playwright, and extracts clean, readable text. Use when a specific URL link is provided.
</available_tools>
```

When the user queries `"browse https://news.ycombinator.com"`, the agent immediately reasons inside `<thought>` tags and fires a `browse_url` action to retrieve the page content.

---

## 5. Verification & Testing

Mock-isolated unit tests in [tests/test_playwright_hybrid.py](file:///Users/debmalyasen/developement/jarvis/tests/test_playwright_hybrid.py) assert every state in the fetcher:
- **requests success (no fallback)**
- **requests failed (fallback triggered)**
- **SPA empty text (fallback triggered)**
- **JS-disabled warning page (fallback triggered)**
- **Standalone `browse_url` tool operations**

Run the full suite using:
```bash
python -m unittest discover -s tests -p "test_*.py"
```