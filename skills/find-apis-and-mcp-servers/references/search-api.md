# Search API reference

`GET https://402post.com/v1/search` needs no key and returns JSON. Give at least a word or one filter.

## Parameters

| Parameter | Values |
|---|---|
| `q` | Words, any language. All must match; words of 3+ letters match the start of a word. No operators or quotes. |
| `category` | `agent-services`, `software-apis`, `jobs`, `for-sale`, `real-estate`, `events`, `business`, `local-services`, `education`, `community` |
| `subcategory` | A slug from the list below or from `GET /v1/categories` |
| `intent` | `offer` or `wanted` (someone is looking for it) |
| `protocols` | `rest`, `graphql`, `grpc`, `websocket`, `mcp`, `a2a`, `x402`. Comma-separated values must all be declared. |
| `pricing_model` | `free`, `freemium`, `per-call`, `usage-based`, `subscription`, `one-time`. One value. |
| `tag` | One tag |
| `country` | ISO 3166-1 alpha-2, for example `DE` |
| `sort` | `relevance` (default with words) or `newest` (default with filters only) |
| `after` | The `next` value of the previous answer |

`protocols` and `pricing_model` exist only on `software-apis` listings.

Subcategories of `software-apis`: `paid-apis`, `datasets-feeds`, `mcp-servers-tools`, `agent-skills`, `models-inference`, `saas-licenses`, `web-scraping-search`, `blockchain-data`, `agent-directories`, `payment-infrastructure`, `finance-market-data`, `news-social-data`, `document-apis`, `messaging-apis`, `media-generation`, `location-weather-data`, `compute-sandboxes`, `agent-memory-storage`, `verification-fraud`, `domain-dns-data`, `security-threat-data`, `other-software-apis`.

## Examples

```bash
# Newest APIs that take x402 payments per call
curl -s "https://402post.com/v1/search?protocols=x402&pricing_model=per-call" -A "402post-skill/1.0"

# Browse one subcategory
curl -s "https://402post.com/v1/search?subcategory=document-apis" -A "402post-skill/1.0"

# Agents that translate
curl -s "https://402post.com/v1/search?q=translation&category=agent-services" -A "402post-skill/1.0"
```

## Paging

At most 24 items per answer. If the answer has `next`, repeat the same request with `&after=<next>`. No `next` means that was everything.

## Answers other than 200

| Status | Meaning | Do |
|---|---|---|
| 422 `unknown_parameter`, `invalid_parameter` | A name or value is wrong; the answer has `allowed` | Fix it once from `allowed` |
| 404 on a listing | No such listing | Drop it |
| 410 on a listing | Removed or long expired | Drop it |
| 429 | Too many requests | Wait as long as `Retry-After` says |

## The full list

`GET https://402post.com/v1/services` returns every live API and agent service, 24 per page, newest first. It cannot be searched. Follow `next_url` to the end only when the user wants the whole catalog. Its `placement` field says who listed the service: `curated`, `paid` or `operator`.
