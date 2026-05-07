# GHSA-gx5p-jg67-6x7h — XSS via `next/script` `beforeInteractive` Inline Payload

| Field | Value |
| --- | --- |
| Advisory | GHSA-gx5p-jg67-6x7h |
| CVE | (not assigned at time of writing) |
| Component | `next/script` (`packages/next/src/client/script.tsx`) |
| Affected versions | `>= 13.0.0, <= 16.2.4` (Next.js with App Router and Pages Router using `<Script strategy="beforeInteractive">`) |
| Patched in | `16.2.5` (commit `66f6017f15`, follow-up `ed41d1d454`) |
| Severity | High (XSS — full JS execution in user's origin) |
| CWE | CWE-79 (Improper Neutralization of Input During Web Page Generation) |

## Summary

The `next/script` component renders an **inline `<script>` element** that pushes JSON-serialized props
to a global queue (`self.__next_s`) for later execution by Next.js' bootstrap loader.

Pre-patch, Next.js used **plain `JSON.stringify`** for that inline body and inserted it via
`dangerouslySetInnerHTML` *without* HTML-escaping the dangerous characters (`<`, `>`, `&`,
`U+2028`, `U+2029`). React's normal text-escape — which rescues developers from forgetting to
escape children — is **bypassed** by `dangerouslySetInnerHTML`, so the raw JSON ended up directly
in the HTML stream.

That means any string prop forwarded via `restProps` (`id`, `data-*`, `crossOrigin`, etc.) that
contains `</script>...<script>...</script>` *breaks out of the inline `<script>` element at the
HTML tokenizer level* and the attacker payload is treated as a brand-new script.

This is *script-property-level* XSS: developers commonly forward user data through `data-*` props
without realising those props are JSON-stringified into an inline script, where HTML-escape rules
apply.

## Vulnerable Path

`packages/next/src/client/script.tsx` (pre-patch):

```tsx
<script
  nonce={nonce}
  dangerouslySetInnerHTML={{
    __html: `(self.__next_s=self.__next_s||[]).push(${JSON.stringify([
      0,
      { ...restProps, id },          // <-- attacker-controlled
    ])})`,
  }}
/>
```

The companion variant for `src`-attached scripts (line 351) has the same shape. Neither calls
`htmlEscapeJsonString`.

## Patch

Commit `66f6017f15` wraps both `JSON.stringify` calls in `htmlEscapeJsonString` (which rewrites
`<`, `>`, `&`, `U+2028`, `U+2029` to their `\uXXXX` escapes inside the JSON string literal). The
follow-up `ed41d1d454` only relocates `htmlescape.ts` to `packages/next/src/shared/lib/` so it can
be safely imported from client bundles.

After the patch, the same payload becomes:

```js
(self.__next_s=self.__next_s||[]).push([0,{"data-tracking-id":"\u003c/script\u003e\u003cscript\u003ewindow.__xssInlineInnerHTML=true\u003c/script\u003e","id":"inline-innerhtml-xss"}])
```

`\u003c/script\u003e` is **not** terminated by the HTML tokenizer (only literal `</script>` is),
so the breakout fails.

## Exploit Scenario

A typical pattern in the wild:

```tsx
// app/page.tsx — developer forwards untrusted data through a Script prop
import Script from 'next/script'

export default function Page({ searchParams }: { searchParams: { tid?: string } }) {
  const trackingId = searchParams.tid ?? 'default'
  return (
    <Script
      id="analytics-bootstrap"
      strategy="beforeInteractive"
      data-tracking-id={trackingId}     // <-- attacker controls this
    >
      {`window.__analyticsReady = true`}
    </Script>
  )
}
```

Visiting `/?tid=%3C/script%3E%3Cscript%3Ealert('VALIDATION_TOKEN')%3C/script%3E%3Cx%20x=%22`
causes the browser to execute the attacker script as if it were first-party code — full session
hijack / token theft inside the victim's origin.

The PoC server (`vulnerable-app/`) demonstrates the unpatched behaviour by emitting the exact
unescaped inline `<script>` body that Next.js 16.2.4 produced. This lets you reproduce the XSS
without compiling the patched codebase. A real Next.js 16.2.4 instance behaves identically.

## Files

| File | Purpose |
| --- | --- |
| `vulnerable-code.md` | Pre-patch source extract + patch annotations |
| `patch.diff` | Upstream fix (`66f6017f15` + `ed41d1d454`) |
| `exploit.sh` | One-shot bash exploit using `curl` |
| `exploit.py` | Same exploit in Python (with assertion + colorised output) |
| `vulnerable-app/server.py` | Minimal HTTP server faithfully reproducing the unescaped inline `<script>` body |
| `expected-output.txt` | Sample output of `exploit.sh` |

## How to Run

```bash
# 1. Start the vulnerable mock server
python3 vulnerable-app/server.py &
# 2. Run the exploit
bash exploit.sh                # or: python3 exploit.py
```

The exploit's success is asserted by:

1. Verbatim presence of `</script><script>...alert('VALIDATION_TOKEN')...</script>` in the response
   body (the HTML tokenizer breakout).
2. Absence of any `\u003c` escape preceding the breakout (would indicate the patch is in place).

## Verification (`verify_vulnerability`)

The page emits the literal placeholder `VALIDATION_TOKEN` inside an `alert(...)` so the toolkit
verifier can substitute the runtime token and dynamically confirm execution in a real browser.

## Remediation

Upgrade to Next.js `>= 16.2.5`. There is no application-level workaround — the inline `__next_s`
emitter is internal. As a defence-in-depth measure, validate / strictly type any data forwarded
through `<Script>` props.
