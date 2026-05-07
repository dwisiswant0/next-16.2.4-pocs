# GHSA-mg66-mrh9-m8jx — Next-Resume Header DoS / Cache-Poisoning

| Field | Value |
| --- | --- |
| Advisory | GHSA-mg66-mrh9-m8jx |
| CVE | (no CVE assigned at time of writing) |
| Component | `packages/next/src/server/lib/server-ipc/utils.ts` (INTERNAL_HEADERS list) |
| Affected versions | `>= 15.x, < 16.2.5` (any Next.js with PPR resume support) |
| Patched in | `16.2.5` (commit `9d50c0b719`) |
| Severity | Moderate (DoS / cache mis-classification when no proxy strips the header) |
| CVSS (estimate) | 6.5 (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:H) |
| CWE | CWE-444 (Inconsistent Interpretation of HTTP Requests) / CWE-400 (Resource Exhaustion) |

## Summary

Next.js' Partial Prerendering (PPR) **Resume** flow uses a private internal HTTP header
`next-resume` to signal that an upstream proxy is performing a "concatenating resume render".
When this header is present, the rendering pipeline:

1. Parses a **postponed-state body** from the request,
2. Concatenates it with the static prerender shell,
3. Streams the dynamic completion through React/SSR.

Pre-patch the framework **assumed `next-resume` could only originate from a trusted upstream
proxy** and therefore omitted it from the `INTERNAL_HEADERS` denylist that
`filterInternalHeaders()` applies to incoming client requests. When Next.js is deployed
*without* such an intermediate proxy (e.g. `next start`, or behind a CDN that doesn't
explicitly drop the header), an attacker can send the header **directly** and:

* Force the server into the resume code path with attacker-controlled postponed-state body.
* Trigger expensive React `resume()` work for every request → DoS (CPU, memory, time).
* Inject very large bodies up to `MAX_POSTPONED_STATE_SIZE` (15 MB by default) that the
  framework would otherwise have rejected before parsing.
* Poison shared CDN caches by changing how a URL renders (resume vs. static shell) without
  varying on the header.

The patch adds `'next-resume'` to `INTERNAL_HEADERS`, ensuring `filterInternalHeaders()`
strips the header from any client request that reaches the server.

## Root cause

`packages/next/src/server/lib/server-ipc/utils.ts` (pre-patch):

```ts
const INTERNAL_HEADERS = [
  'x-matched-path',
  'x-nextjs-data',
  'x-next-resume-state-length',
  // 'next-resume'  <-- MISSING
]

export const filterInternalHeaders = (headers) => {
  for (const name of INTERNAL_HEADERS) delete headers[name]
}
```

`packages/next/src/build/templates/app-page.ts` then reads `req.headers['next-resume']` to
choose the resume code path. Because `filterInternalHeaders()` is the gatekeeper for
trust-boundary headers, the unscrubbed `next-resume` is taken at face value.

## Patch (commit 9d50c0b719)

```diff
 const INTERNAL_HEADERS = [
   'x-matched-path',
   'x-nextjs-data',
   'x-next-resume-state-length',
+  'next-resume',
 ]
```

The companion test (`max-postponed-state-size.test.ts`) sets
`NEXT_PRIVATE_TEST_HEADERS=1` to *re-enable* the header for the test, confirming it is
otherwise filtered.

## Exploit chain

1. Attacker identifies a Next.js >=15 / <16.2.5 deployment using PPR (App Router with
   `experimental.ppr = true` or `experimental.cacheComponents = true`).
2. Attacker sends `POST /some-ppr-page` with:
   * `next-resume: 1`
   * Body: ~15 MB of crafted postponed-state JSON (or a malformed payload).
3. Server believes the upstream proxy authorised a resume → enters resume codepath →
   `readBodyWithSizeLimit` consumes the body, React kicks off `resumeWithoutEarlyTerminate`,
   eventually returns 413 / 500. Either way **CPU & memory are spent before the rejection**.
4. Repeat at concurrency N → resource exhaustion DoS.
5. (Optional) Combine with cache-key collisions to poison CDN cache with the resume-rendered
   variant.

## Impact

* **Denial of Service** (CPU + memory amplification, ~15 MB body × concurrency).
* **Cache poisoning** when an upstream cache doesn't `Vary` on `next-resume` and the resume
  rendering produces a different HTML envelope than a normal request.
* **Information disclosure** in some configurations: postponed-state errors include
  internal stack traces and the raw client-supplied state echoed back.

## Mitigation

* Upgrade to **`next@>=16.2.5`**.
* Defence-in-depth: at any reverse proxy / CDN, **explicitly strip** the
  `next-resume` request header on incoming traffic.

## References

* Upstream commit: <https://github.com/vercel/next.js/commit/9d50c0b7190f59c470308578e12882788819f14c>
* GHSA: <https://github.com/vercel/next.js/security/advisories/GHSA-mg66-mrh9-m8jx>
