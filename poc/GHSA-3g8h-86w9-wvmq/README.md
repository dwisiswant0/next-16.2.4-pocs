# GHSA-3g8h-86w9-wvmq — `x-nextjs-data` redirect cache poisoning / DoS

| Field                | Value                                                              |
|----------------------|--------------------------------------------------------------------|
| **Advisory**         | GHSA-3g8h-86w9-wvmq                                                |
| **Title**            | `x-nextjs-data` request header allows redirect to be served as `x-nextjs-redirect` (no `Location`) — cache poisoning / broken navigation |
| **Severity**         | Moderate                                                           |
| **CVSS (estimated)** | 6.5 (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:L)                  |
| **CWE**              | CWE-444 / CWE-348 (Inconsistent interpretation, Use of less-trusted source) |
| **Affected**         | Next.js ≤ v16.2.4                                                  |
| **Patched**          | v16.2.5 (commit `15341fdf49`)                                      |
| **Fix file**         | `packages/next/src/server/lib/router-utils/resolve-routes.ts`<br>`packages/next/src/server/lib/server-ipc/utils.ts` |

## 1. Summary

When a Next.js Pages-Router application performs a redirect — either via
middleware (`NextResponse.redirect`) or a `next.config.js` redirect — the
server normally returns a standard HTTP redirect:

    HTTP/1.1 307 Temporary Redirect
    Location: /somewhere

For client-side navigations the Next.js runtime fetches the JSON variant of
the page. To signal "this navigation should be treated as a client-side
redirect, not a browser-level redirect", the server returns a different
response shape that contains a custom header:

    HTTP/1.1 200 OK
    Content-Type: application/json
    x-nextjs-redirect: /somewhere

The two response shapes are distinguished by whether the request is a
"Next.js data request". Up to v16.2.4 that decision was based **purely on
the inbound `x-nextjs-data` request header** — which any client could set.

So if an attacker (or an unsuspecting CDN/proxy/browser) sends:

    GET /redirect-to-somewhere HTTP/1.1
    Host: target
    x-nextjs-data: 1

…the server returns a `200 OK` with `x-nextjs-redirect: /somewhere` instead
of the proper `307 Location: /somewhere`. Browsers see a 2xx without a
Location header and *render an empty page*, while caches happily store
the malformed redirect and replay it for subsequent users.

## 2. Root cause

Pre-patch, in `resolve-routes.ts`, the `isNextDataReq` request-meta flag
was only set when the matched pathname looked like `_next/data/<id>/...`,
**but the lower layers (web/adapter.ts, base-server) consulted the inbound
`x-nextjs-data` header directly**. That meant a client could trigger the
"data request" code-path on any URL by simply setting the header, including
URLs that the route handler resolves to a redirect.

Patch (`15341fdf49` — see `patch.diff`):

```diff
+    const setIsNextDataRequest = () => {
+      addRequestMeta(req, 'isNextDataReq', true)
+      req.headers['x-nextjs-data'] = '1'
+    }
…
-    if (normalizers.data.match(normalized)) {
-      addRequestMeta(req, 'isNextDataReq', true)
-      normalized = normalizers.data.normalize(normalized, true)
-    }
+    if (hasCurrentBuildIdDataPath) {
+      updated = true
+      normalized = normalizers.data.normalize(normalized, true)
+    }
+    if (isNextDataPath) {
+      setIsNextDataRequest()
+    }
```

…and in `server-ipc/utils.ts`:

```diff
 const INTERNAL_HEADERS = [
   'x-middleware-next',
   'x-now-route-matches',
   'x-matched-path',
+  'x-nextjs-data',
   'x-next-resume-state-length',
 ]
```

i.e. `x-nextjs-data` is now treated as an *internal* header — stripped
from inbound requests and only set by the resolver itself based on the
*pathname*. The accompanying e2e test asserts the new behaviour:

```ts
it('should not treat as _next/data request with just header', async () => {
  const res = await next.fetch('/redirect-to-somewhere', {
    redirect: 'manual',
    headers: { 'x-nextjs-data': '1' },
  })
  expect(res.status).toBe(307)
  expect(res.headers.get('Location')).toContain('/somewhere')
  expect(res.headers.get('x-nextjs-redirect')).toBe(null)
})
```

## 3. Exploit chain

Threat model: target Next.js app has a redirect, e.g.

```js
// next.config.js
module.exports = {
  async redirects() {
    return [{ source: '/redirect-to-somewhere', destination: '/somewhere',
              permanent: false }]
  },
}
```

Attack:

1. Attacker sends `GET /redirect-to-somewhere` with header `x-nextjs-data: 1`.
2. Vulnerable server returns:

       HTTP/1.1 200 OK
       Content-Type: application/json
       x-nextjs-redirect: /somewhere

   (no `Location` header, status 200).
3. Two impacts follow:
   * **Browser DoS** — a real browser following the link sees a 200 with
     no body of its own format, and renders nothing. Users see a blank
     page.
   * **Cache poisoning** — many CDNs cache `200 OK` responses by URL.
     Subsequent requests to `/redirect-to-somewhere` (without the
     `x-nextjs-data` header) are served the malformed cached response,
     so all users hit the broken redirect — until the cache TTL expires.
4. The same attack works against `NextResponse.redirect()` returned from
   middleware. (See the official regression test in the patch diff.)

## 4. Impact

* Denial-of-service on the redirected entry-point (broken navigation).
* Cache poisoning: a single attacker request can pollute a CDN cache and
  break the redirect for *all* users of the same path.
* Defence-in-depth — applications relying on `Location` redirects for
  authentication (e.g. login redirects) silently fail to redirect.

## 5. Mitigation

* Upgrade to **Next.js v16.2.5** or later.
* Strip the `x-nextjs-data` header at the CDN/WAF before requests reach
  the origin.
* Configure CDN to not cache responses that contain `x-nextjs-redirect`
  (or treat them as redirects) — this is mostly a workaround.

## 6. Files in this PoC

| File                                            | Purpose |
|-------------------------------------------------|---------|
| `README.md`                                     | This document |
| `vulnerable-code.md`                            | Annotated pre-patch source |
| `patch.diff`                                    | Upstream fix (`15341fdf49`) |
| `exploit.sh`                                    | Bash exploit (curl) |
| `exploit.py`                                    | Python exploit |
| `expected-output.txt`                           | Reference output |
| `vulnerable-app/next.config.js`                 | Has a redirect |
| `vulnerable-app/middleware.ts`                  | Demonstrates the same with `NextResponse.redirect` |
| `vulnerable-app/setup.md`                       | Wiring instructions |
