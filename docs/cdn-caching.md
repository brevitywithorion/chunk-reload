# CDN and web server caching guide

Most stale chunk failures happen when a CDN or web server caches `index.html` for too long, deletes old build assets immediately on deploy, or rewrites missing `.js` chunk URLs to `index.html` with a `200 OK` `text/html` response.

## Recommended `Cache-Control` headers

Separate caching rules for HTML entrypoints from content-hashed static assets:

| Asset type | Example paths | Recommended `Cache-Control` | Why |
| --- | --- | --- | --- |
| HTML entrypoints | `/index.html`, `/`, app routes | `no-cache` or `max-age=0, must-revalidate` | Browsers revalidate HTML on navigation or reload so they pick up the latest chunk manifest after a deploy. |
| Content-hashed chunks | `/assets/*.js`, `/assets/*.css`, `/_next/static/*` | `public, max-age=31536000, immutable` | Filenames change whenever content changes, so long-lived caching is safe and avoids redundant downloads. |

Avoid setting `no-store` on `index.html` unless you have a specific privacy requirement, since `no-cache` still allows fast `304 Not Modified` revalidation via `ETag` or `Last-Modified`.

## Avoid serving `index.html` for missing asset files

Single-page applications commonly rewrite unknown routes to `/index.html` with status `200 OK`. If that fallback also matches `/assets/*` (or other static asset prefixes), a request for a deleted `.js` chunk returns HTML instead of a `404 Not Found`.

Browsers reject that response with a MIME-type error (`Expected a JavaScript module script but the server responded with a MIME type of "text/html"`). Exclude your static asset directory from SPA HTML fallbacks so missing chunks return a real `404` status.

## Platform configuration snippets

### Cloudflare (Pages `_headers` and `_redirects`, or Cache Rules)

In Cloudflare Pages, place `_headers` in your build output directory:

```text
/index.html
  Cache-Control: no-cache

/assets/*
  Cache-Control: public, max-age=31536000, immutable
```

When using Cloudflare Pages SPA routing, do not add a catch-all redirect that overrides static paths; let missing `/assets/*` files return `404`. If you use Cloudflare CDN in front of an origin, add a Cache Rule that bypasses edge caching for HTML (`http.request.uri.path eq "/"` or `.html`) while respecting origin `Cache-Control` headers for `/assets/*`.

### AWS CloudFront

Configure two cache behaviors on your distribution:

1. **Path pattern `/assets/*`**: attach the managed `CachingOptimized` policy (or a custom policy honoring `public, max-age=31536000, immutable` set on S3 objects).
2. **Default (`*`)**: attach `CachingDisabled` or a short-TTL policy, and upload `index.html` to S3 with `Cache-Control: no-cache`.

For SPA routing, avoid mapping global `404` custom error responses to `/index.html` with HTTP `200` on `/assets/*`. Instead, use a CloudFront Function on viewer requests to rewrite only extensionless application routes:

```js
function handler(event) {
  var request = event.request;
  var uri = request.uri;
  if (uri.startsWith("/assets/")) {
    return request;
  }
  if (!uri.includes(".")) {
    request.uri = "/index.html";
  }
  return request;
}
```

### Vercel (`vercel.json`)

```json
{
  "headers": [
    {
      "source": "/assets/(.*)",
      "headers": [
        { "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }
      ]
    },
    {
      "source": "/index.html",
      "headers": [
        { "key": "Cache-Control", "value": "no-cache" }
      ]
    }
  ],
  "rewrites": [
    { "source": "/((?!assets/).*)", "destination": "/index.html" }
  ]
}
```

### Netlify (`netlify.toml`)

```toml
[[headers]]
  for = "/index.html"
  [headers.values]
    Cache-Control = "no-cache"

[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"

[[redirects]]
  from = "/assets/*"
  to = "/assets/:splat"
  status = 404

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Nginx

```nginx
location /assets/ {
    add_header Cache-Control "public, max-age=31536000, immutable";
    try_files $uri =404;
}

location = /index.html {
    add_header Cache-Control "no-cache";
}

location / {
    add_header Cache-Control "no-cache";
    try_files $uri $uri/ /index.html;
}
```

The `try_files $uri =404;` directive inside `location /assets/` ensures missing chunks return `404` instead of falling through to `/index.html`.

## How `chunk-reload` complements caching

Proper cache headers ensure that every **new** page load or reload fetches the latest `index.html` and current chunk URLs. However, tabs that were already open before a deploy still hold the previous HTML and chunk graph in memory.

When a user in one of those already-open tabs navigates to a lazy-loaded route, the browser requests an old chunk URL that no longer exists. `chunk-reload` catches that chunk-load failure and reloads the tab once. Because `index.html` is served with `no-cache`, that single reload fetches the new HTML and resolves the new hashed chunks cleanly.
