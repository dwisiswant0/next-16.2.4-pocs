# GHSA-h64f-5h5j-jqjh — `/_next/image` Out-Of-Memory via Oversized Source

| Field | Value |
| --- | --- |
| Advisory | GHSA-h64f-5h5j-jqjh |
| CVE | (no CVE assigned at time of writing) |
| Component | `packages/next/src/server/image-optimizer.ts` (built-in `/_next/image` handler) |
| Affected versions | Next.js `>= 15.x, < 16.2.5` (actually mitigated only in **a later release**; v16.2.4 is still vulnerable) |
| Patched in | v16.2.5 release notes flag this as scheduled hardening; final fix lands in a later release. v16.2.5 introduces partial mitigations via stricter remote-source validation. |
| Severity | Moderate-to-High — pre-auth Denial-of-Service against the image optimizer |
| CVSS (estimate) | 7.5 (CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H) |
| CWE | CWE-400 (Resource Consumption) / CWE-770 (Allocation Without Limits) |

## Summary

Next.js's built-in image optimizer at `/_next/image?url=...&w=...&q=...` fetches a remote (or
local) image, decodes it via `sharp` / `squoosh`, then re-encodes it at the requested
width/quality. Pre-patch:

* **No upper bound** on the source-byte size when the upstream `Content-Length` is
  missing or lying.
* **No upper bound** on the source-pixel resolution before decoding.
* The decoder's intermediate framebuffer is `width × height × 4` bytes, allocated
  before Sharp's resize pipeline.

If the attacker can either:

1. Point `url=` to an attacker-controlled host serving a multi-GB image (or a tiny PNG
   header lying about its dimensions), OR
2. Upload an enormous local image to the application's `/public` directory (or any
   served path),

then the optimizer:

* Streams gigabytes into memory,
* Decodes a multi-gigapixel canvas into RAM,
* OOM-kills the Next.js process.

A single request to `/_next/image?url=/large.bin&w=16&q=1` against a vulnerable harness
demonstrates the issue.

## Root cause

`packages/next/src/server/image-optimizer.ts` (pre-patch, simplified):

```ts
async function fetchAndOptimize(url, width, quality) {
  const upstreamRes = await fetch(url)        // 🔴 no max body size
  const upstreamBuffer = Buffer.from(await upstreamRes.arrayBuffer())  // 🔴 no clamp
  const transformer = sharp(upstreamBuffer)
  const metadata = await transformer.metadata()
  // 🔴 metadata.width × metadata.height not validated
  return transformer.resize(width).toBuffer()
}
```

The function calls `sharp(upstreamBuffer)` and immediately reads metadata — but Sharp
allocates an intermediate decompression buffer of size (declared) `width × height × 4` for
PNG/WebP/AVIF before the resize pipeline runs. A 65 535 × 65 535 PNG header (declared in
~25 bytes) forces ~17 GB of allocation.

The optimizer's image-source whitelist (`images.remotePatterns`, `images.domains`) was
also bypassable in some configurations because pattern matching ignored the `pathname`
segment, allowing requests to any host.

## Patch shape

v16.2.5 partially hardens the optimizer:

* Stricter parsing of `images.remotePatterns` (full URL incl. pathname).
* Adds an internal max upstream size constant.
* Adds a max width × height guard before `sharp(...)`.

(Final OOM-resistance ships in a later release; this PoC documents v16.2.4 as fully
vulnerable.)

## Exploit chain

1. Attacker enumerates a vulnerable Next.js deployment with image optimizer enabled
   (default).
2. Attacker selects an image source:
   * `images.domains: ['*']` or pattern-bypass → use external host serving a malformed
     image header (PNG IHDR with bogus width/height).
   * Application-served file under `/public/` → e.g. `/_next/image?url=/large.bin&...`
     where `large.bin` is a few-byte PNG header claiming 65 535 × 65 535 dimensions.
3. Single request: `/_next/image?url=/large.bin&w=16&q=1`.
4. Server allocates >10 GB RSS, OOM-killed, restarts.
5. Repeat at low concurrency → service unavailable.

## Impact

* Pre-auth DoS of the entire Next.js process.
* Co-tenant impact on shared/multi-tenant deployments.
* Bandwidth amplification at gigabyte scale.

## Mitigation

* Upgrade to **`next@>=16.2.5`** for partial mitigation; track
  `images.remotePatterns` carefully.
* Until full fix lands, deploy `images.unoptimized = true` or proxy to an external
  image-optimization service.
* Set OS-level memory limits (`cgroups`, container memory caps).

## References

* GHSA: <https://github.com/vercel/next.js/security/advisories/GHSA-h64f-5h5j-jqjh>
* `image-optimizer.ts`: <https://github.com/vercel/next.js/blob/v16.2.4/packages/next/src/server/image-optimizer.ts>
* Sharp memory model: <https://sharp.pixelplumbing.com/api-input/#cache>
