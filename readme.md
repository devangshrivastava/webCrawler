# Go Web Crawler

A fast, concurrent and polite web crawler written in Go.

Point it at a seed URL and it will crawl outward using a breadth-first, depth-first or blended strategy. It respects `robots.txt`, rate-limits requests per host, exposes Prometheus metrics, and can optionally save every crawled page to MongoDB.

## Highlights

- **Parallel by design**: a pool of goroutine workers fetches pages concurrently
- **Pluggable crawl order**: `bfs`, `dfs`, or `mixedN`
- **Polite**: honours `robots.txt` and caps requests per second for each host
- **Observable**: Prometheus metrics on `:2112/metrics` plus a progress line every minute
- **Optional storage**: saves pages to MongoDB, or runs storage-free if no database is configured

## Quick Start

**Requirements:** Go 1.24+ (MongoDB and Prometheus are optional)

```bash
git clone https://github.com/devangshrivastava/webCrawler.git
cd webCrawler
go mod download

go run ./cmd/crawl \
  -seed https://www.cc.gatech.edu/ \
  -maxPages 100 \
  -workers 8 \
  -strategy bfs \
  -maxPerHost 2.0
```

The crawler stops once it has visited `-maxPages` pages, then prints the number of pages crawled and the number of URLs left in the queue.

## Command-Line Flags

| Flag | Default | Description |
| --- | --- | --- |
| `-seed` | `https://www.cc.gatech.edu/` | URL to start crawling from |
| `-maxPages` | `5000` | Stop after this many pages |
| `-workers` | `32` | Number of parallel fetchers |
| `-strategy` | `bfs` | Crawl order: `bfs`, `dfs`, or `mixedN` (see below) |
| `-maxPerHost` | `2.0` | Max requests per second to any single host |
| `-userAgent` | `GoCrawler/0.2` | User-Agent sent with requests and used for `robots.txt` rules |
| `-robotsTimeout` | `5` | Seconds to wait when fetching `robots.txt` |
| `-tokens` | `5000` | Max number of tokens to parse from a page's HTML |

### Crawl strategies

The frontier is a double-ended queue, and the strategy decides which end the next URL is taken from.

| Strategy | Behaviour |
| --- | --- |
| `bfs` | Always take from the front: breadth-first |
| `dfs` | Always take from the back: depth-first |
| `mixedN` | Take from the back with probability `N`% and from the front otherwise, e.g. `mixed30` is 30% DFS / 70% BFS. `N` is clamped to 0–100 |

An unrecognised strategy falls back to `bfs`.

## Configuration

The crawler loads a `.env` file if one exists. To store results in MongoDB, set:

```env
MONGODB_URI=mongodb://localhost:27017
```

If `MONGODB_URI` is empty, storage is disabled and the crawler only fetches and reports.

Each stored page is a document with these fields:

| Field | Description |
| --- | --- |
| `url` | Page URL |
| `title` | Page title |
| `content` | Extracted page text |
| `wordCount` | Number of words in the content |

## Metrics

Prometheus metrics are served while the crawler runs:

```
http://localhost:2112/metrics
```

| Metric | Type | Description |
| --- | --- | --- |
| `crawler_pages_fetched_total` | counter | Pages fetched |
| `crawler_bytes_fetched_total` | counter | Bytes downloaded |

The endpoint also includes the standard Go runtime and process metrics (memory, GC, goroutines and so on).

## How It Works

```
 seed URLs ──▶ frontier (deque) ──▶ dispatcher ──▶ jobs channel ──▶ workers
                    ▲                  │                              │
                    │          robots.txt + rate limit                │
                    └───────── new links ◀── parse ◀── fetch ◀────────┘
                                                          │
                                                          ▼
                                                  MongoDB (optional)
```

1. Seed URLs go into the frontier.
2. The **dispatcher** picks the next URL using the chosen strategy, checks `robots.txt` and the per-host rate limit, then hands it to the workers.
3. Each **worker** fetches the page (15 s timeout, body capped at 1 MiB), extracts the title, text and links, saves the page if storage is enabled, and enqueues links it has not seen.
4. A visited set prevents the same URL from being crawled twice.

## Project Structure

```
.
├── cmd/crawl/        # CLI entry point and flag parsing
├── internal/
│   ├── crawler/      # Engine, options/strategy selection, workers
│   ├── frontier/     # URL queue and visited set
│   ├── hostman/      # robots.txt checks and per-host rate limiting
│   ├── parser/       # HTML parsing and link extraction
│   ├── storage/      # MongoDB storage and the Webpage model
│   └── metrics/      # Prometheus counters
└── scripts/          # Helper scripts
```

## Built With

- [goquery](https://github.com/PuerkitoBio/goquery) for HTML parsing
- [robotstxt](https://github.com/temoto/robotstxt) for `robots.txt` parsing
- [golang.org/x/time/rate](https://pkg.go.dev/golang.org/x/time/rate) for rate limiting
- [Prometheus client_golang](https://github.com/prometheus/client_golang) for metrics
- [mongo-driver](https://github.com/mongodb/mongo-go-driver) for MongoDB storage
- [godotenv](https://github.com/joho/godotenv) for `.env` loading

## Known Limitations

- Non-2xx responses and non-HTML content are not filtered out before parsing
- Failed fetches are not retried
- URLs are not normalised, so variants such as `#fragment` links can be fetched more than once
- Shutdown does not cancel in-flight HTTP requests

## Responsible Crawling

Only crawl sites you are allowed to crawl. Keep `-maxPerHost` low and set a descriptive `-userAgent` so site owners can identify your crawler.

Avengers Assemble
