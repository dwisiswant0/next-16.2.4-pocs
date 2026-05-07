# GHSA-wfc6-r584-vfw7 — RSC HTML Cache Poisoning via URL-Suffix Misclassification

| Field | Value |
| --- | --- |
| Advisory | GHSA-wfc6-r584-vfw7 |
| CVE | (no CVE assigned at time of writing) |
| Component | `packages/next/src/build/templates/app-page.ts` (`onCacheEntry` URL plumbing) + `packages/next/src/server/base-server.ts` (`isRSCRequestHeader` check) |
| Affected versions | `>= 15.x, < 16.2.5` (deployments using `onCacheEntryV2` / Next.js Deployment Adapter) |
| Patched in | `16.2.5` (commits `af0e96ba23` + `0dd94836a8`) |
| Severity | High — cross-user content corruption in shared CDN cache (HTML served as RSC, RSC served as HTML) |
| CVSS (estimate) | 7.5 (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:N) |
| CWE | CWE-444 (HTTP Request Smuggling), CWE-436 (Interpretation Conflict), CWE-693 |

## Summary

In a deployed Next.js app using `onCacheEntryV2` (the Vercel deployment adapter callback
that decides whether a postponed-render artefact should be served as HTML or RSC), the
classification logic checked whether `meta.url` ended with `.rsc`:

```ts
const isRsc = meta.url.endsWith('.rsc')
```

For dynamic full-route RSC requests, Next.js was passing the full URL **including query
string** into `onCacheEntryV2`, e.g.:

```
/[tenant]/samples.rsc?nxtPtenant=tenant-x
```

That string does NOT end with `.rsc`, so the adapter mis-classified the response as HTML and
served the binary RSC payload (Flight stream, leading `0:` framing) with `Content-Type:
text/html` to whatever client made the request — and a CDN cached it that way.

A complementary bug in `base-server.ts` accepted any non-empty `RSC` request header
(`req.headers[RSC_HEADER] === '1'` was *intended*, but a loosened check
`req.headers[RSC_HEADER] !== undefined` was sometimes used) so a *client* could trigger
an RSC code path and have the wrong content-type cached.

When chained:

1. Attacker requests `https://victim/path?attack=1`,
2. Server picks up RSC code path due to header (bug #2),
3. Caches RSC payload under HTML key (bug #1),
4. Subsequent legitimate visitors to `https://victim/path?attack=1` (or any cache-keyed
   variant) receive RSC binary as `text/html` → page is broken AND, more dangerously,
   any RSC payload that injects raw `<script>` is now interpreted as HTML, executing in
   the victim's origin.

## Root cause

### Bug 1 — `app-page.ts` `onCacheEntry` URL plumbing

```ts
// PRE-PATCH
if (onCacheEntry) {
  const finished = await onCacheEntry(cacheEntry, {
    url: getRequestMeta(req, 'initURL') ?? req.url,   // 🔴 includes ?query
  })
  if (finished) return null
}
```

The adapter on the Vercel side then does:

```ts
const isRsc = meta.url.endsWith('.rsc')   // 🔴 misses .rsc?query=1
```

### Bug 2 — `base-server.ts` RSC header detection

```ts
// PRE-PATCH
} else if (req.headers[RSC_HEADER] === '1') {
  addRequestMeta(req, 'isRSCRequest', true)
}
```

But other call sites in `app-page.ts` and `app-render.tsx` checked `!== undefined`:

```ts
const isRSCRequest =
  getRequestMeta(req, 'isRSCRequest') ?? Boolean(req.headers[RSC_HEADER])
```

`Boolean('')`, `Boolean('text/x-component')`, `Boolean('foo')` are all true → trivially
spoofable.

## Patch

**`af0e96ba23`** (HTML/RSC misclassification fix):

```ts
const rawCacheEntryUrl = getRequestMeta(req, 'initURL') ?? req.url
const cacheEntryUrl = rawCacheEntryUrl
  ? (parseUrl(rawCacheEntryUrl)?.pathname ?? rawCacheEntryUrl)
  : undefined
const finished = await onCacheEntry(cacheEntry, { url: cacheEntryUrl })
```

**`0dd94836a8`** (strict RSC-header check, cherry-picked):

```ts
import { isRSCRequestHeader } from '../../server/lib/is-rsc-request'

const isRSCRequest =
  getRequestMeta(req, 'isRSCRequest') ?? isRSCRequestHeader(req.headers[RSC_HEADER])
// ...
} else if (isRSCRequestHeader(req.headers[RSC_HEADER])) {
  addRequestMeta(req, 'isRSCRequest', true)
}
```

`isRSCRequestHeader` enforces `header === '1'` (strict equality).

## Exploit chain

1. Attacker identifies a deployed Next.js < 16.2.5 site with PPR-style cached routes
   (e.g. Vercel deployments with route caching).
2. Attacker sends:
   ```
   GET /[tenant]/samples?nxtPtenant=tenant-x HTTP/1.1
   RSC: text/x-component   (or any non-'1' truthy value)
   ```
3. Server enters RSC render path (bug #2), calls `onCacheEntryV2` with
   `meta.url = '/[tenant]/samples.rsc?nxtPtenant=tenant-x'` — endswith `.rsc` check fails.
4. Adapter caches binary RSC payload with `Content-Type: text/html`.
5. Subsequent visitor to the same URL is served the RSC binary as HTML.
6. Browser parses the RSC framing (`0:["$","html",...]`) as HTML — any literal `<script>`
   tags inside cached server-component output execute in victim origin.

## Impact

* **HTML interpretation of RSC payloads** — XSS-equivalent for any RSC content containing
  `<script>` tags (common in metadata insertion).
* **Application breakage** — pages render the raw Flight stream, exposing internal IDs.
* **Cache pollution** at scale — one attacker request per cache key.

## Mitigation

* Upgrade to **`next@>=16.2.5`**.
* Defence-in-depth: configure CDN to `Vary` on the `RSC` request header.

## References

* `af0e96ba23` https://github.com/vercel/next.js/commit/af0e96ba231efe9f647cb5cd6f01d7c8abd25b3a
* `0dd94836a8` https://github.com/vercel/next.js/commit/0dd94836a8b43209fcfefa448c141683c22c1a27
* PR: <https://github.com/vercel/next.js/pull/91541>
* GHSA: <https://github.com/vercel/next.js/security/advisories/GHSA-wfc6-r584-vfw7>
