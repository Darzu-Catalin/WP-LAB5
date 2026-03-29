# Lab 5 - HTTP over TCP Sockets

A command line HTTP client built on **raw TCP sockets** — no `requests`, `urllib.request`, or `http.client`.

## Usage

```
go2web -u <URL>           # make an HTTP request to the specified URL and print the response
go2web -s <search-term>   # make an HTTP request to search the term using DuckDuckGo and print top 10 results
go2web -h                 # show this help
```

## Setup

```bash
pip install beautifulsoup4
chmod +x go2web
./go2web -h
```

## Demo

> *(Add a GIF here showing `go2web -u`, `go2web -s`, and interactive result access)*

## Features

- `-u` — fetches any URL over raw TCP sockets, supports HTTP and HTTPS
- `-s` — searches DuckDuckGo and returns top 10 results with full clickable URLs
- Human-readable output — HTML tags are stripped using BeautifulSoup4, JSON is pretty-printed
- Redirects — automatically follows 301, 302, 303, 307, 308 redirects and prints each hop
- Cache — responses are cached for 1 hour in `cache.json`
- Content negotiation — accepts and handles both JSON and HTML responses
- Interactive search — enter a result number to immediately fetch and display that page

## Implementation Details

- Built with Python using only `socket` and `ssl` for networking
- HTML parsing via `BeautifulSoup4`
- File-based cache stored in `cache.json`
- Supports chunked transfer encoding
