# R Search — Modern independent web search

Next.js App Router + own crawler + local SQLite FTS5 index + BM25 ranking. **No third-party search APIs**, tracking or fake results.

## Windows 11

Install Node.js 20+ and Git. In PowerShell:

```powershell
git clone https://github.com/abhi305060-prog/r-search.git
cd r-search
npm install
npm run crawl -- https://example.com
npm run dev
```

Visit http://localhost:3000. Search results stay empty until websites are crawled. Crawl public sites you are allowed to index. The crawler is same-origin, depth-limited, robot-aware (basic allow/disallow), and rejects most private IPs. Set CRAWL_LIMIT and CRAWL_DELAY_MS as environment variables for crawl bounds. SQLite is saved under data/search.sqlite (or SEARCH_DB_PATH).

## API

- GET /api/search?q=technology&page=1
- GET /api/stats

Production: npm run build && npm run start. Requires a **persistent writable Node.js host**; not static GitHub Pages or ephemeral serverless. For production hardening, use network-level egress firewall and improve robots handling. This is an independent MVP, not an Internet-wide Google-sized index.
