# Go Web Crawler

A concurrent and configurable web crawler built in Go. It supports BFS, DFS and mixed crawling strategies, respects `robots.txt` and per-host rate limits, exposes Prometheus metrics, and can optionally persist crawled pages to MongoDB.

## 🚀 Features

- **Concurrency**: a pool of goroutine workers fetches pages in parallel
- **Crawl strategies**
  - `bfs`: breadth-first crawling
  - `dfs`: depth-first crawling
  - `mixedN`: a blend of BFS and DFS, where `N` is a percentage
- **Host politeness**
  - Respects `robots.txt` (with a configurable fetch timeout)
  - Enforces per-host rate limiting
- **URL frontier**: queue management plus a visited set for deduplication
- **HTML parsing**: extracts links and content with `goquery`, with a configurable token limit per page
- **Metrics**: Prometheus `/metrics` endpoint (pages crawled, bytes downloaded, memory/GC stats and more)
- **Storage**: optional MongoDB persistence for visited pages and metadata (auto-disabled when `MONGODB_URI` is not set)
- **Progress reporting**: prints crawled/queued counts every minute and a summary at the end

## 📦 Requirements

- Go 1.24 or newer
- (Optional) A MongoDB instance if you want to persist results
- (Optional) Prometheus, if you want to scrape the metrics

## 🛠️ Getting Started

```bash
git clone https://github.com/devangshrivastava/webCrawler.git
cd webCrawler
go mod download
```

### Run

```bash
go run ./cmd/crawl \
  -seed https://www.cc.gatech.edu/ \
  -maxPages 100 \
  -workers 8 \
  -strategy bfs \
  -maxPerHost 2.0
```

### Command-line flags

| Flag | Default | Description |
| --- | --- | --- |
| `-seed` | `https://www.cc.gatech.edu/` | Initial URL to start crawling from |
| `-maxPages` | `5000` | Stop after N pages |
| `-workers` | `32` | Number of parallel fetchers |
| `-strategy` | `bfs` | `bfs`, `dfs`, or `mixedN` (BFS + DFS blend) |
| `-maxPerHost` | `2.0` | Max requests per second to a single host |
| `-userAgent` | `GoCrawler/0.2` | HTTP User-Agent string |
| `-robotsTimeout` | `5` | Timeout (seconds) for fetching `robots.txt` |
| `-tokens` | `5000` | Max number of tokens to parse from a page's HTML content |

### Configuration (optional)

The crawler loads a `.env` file if one is present. To enable MongoDB storage, set:

```env
MONGODB_URI=mongodb://localhost:27017
```

If `MONGODB_URI` is empty, the crawler runs in no-op storage mode and nothing is persisted.

## 📊 Metrics

While the crawler is running, Prometheus metrics are served at:

```
http://localhost:2112/metrics
```

## 🗂️ Project Structure

```
.
├── cmd/crawl/            # CLI entry point (flag parsing)
├── internal/
│   ├── crawler/          # Engine, options, workers, stats
│   ├── frontier/         # URL queue and visited set
│   ├── hostman/          # robots.txt handling and per-host rate limiting
│   ├── parser/           # HTML parsing and link extraction
│   ├── storage/          # MongoDB storage layer
│   └── metrics/          # Prometheus metrics
└── scripts/              # Helper scripts
```

## 🧱 Built With

- [goquery](https://github.com/PuerkitoBio/goquery) – HTML parsing
- [robotstxt](https://github.com/temoto/robotstxt) – `robots.txt` parsing
- [golang.org/x/time/rate](https://pkg.go.dev/golang.org/x/time/rate) – rate limiting
- [Prometheus client_golang](https://github.com/prometheus/client_golang) – metrics
- [mongo-driver](https://github.com/mongodb/mongo-go-driver) – MongoDB storage
- [godotenv](https://github.com/joho/godotenv) – `.env` loading

## ⚠️ Responsible Crawling

Only crawl sites you are permitted to crawl. Keep `-maxPerHost` low, and set a descriptive `-userAgent` so site owners can identify your crawler.

Avengers Assemble
