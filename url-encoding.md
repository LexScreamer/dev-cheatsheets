# URL structure and percent-encoding

## What must be encoded in a URL

Characters that break URL parsing if left raw: space, `#`, `?`, `&`, `=`, `%`, `+`, non-ASCII letters.

| Character | Encoded | Why |
|---|---|---|
| space | `%20` (or `+` in query values) | URL can't contain raw spaces |
| `#` | `%23` | Starts the fragment — everything after is ignored server-side |
| `&` | `%26` | Separates query parameters |
| `=` | `%3D` | Separates param name from value |
| `%` | `%25` | Starts an escape sequence — a literal `%` must be doubled |
| `+` | `%2B` (in query: `%2B`) | Decodes to a space in query values (`application/x-www-form-urlencoded`) |
| `—`, `é`, `я` | `%E2%80%94`, `%C3%A9`, `%D1%8F` | Non-ASCII, UTF-8 bytes escaped one byte at a time |

## Encode vs decode — know your layer

```javascript
encodeURIComponent('a&b=1')   // 'a%26b%3D1'  ← for a single parameter VALUE
encodeURI('https://x.com/a b') // 'https://x.com/a%20b' ← for a WHOLE URL (keeps :/?#)
decodeURIComponent('a%26b%3D1') // 'a&b=1'
```

The classic bug: using `encodeURI` for a parameter value — it leaves `&` and `=` raw and the parameter breaks. Parameter values → `encodeURIComponent`; whole URL → `encodeURI`.

## `+` vs `%20` — the eternal trap

- In the **query string** (`?q=a+b`), `+` traditionally means space (`application/x-www-form-urlencoded` — HTML forms).
- In the **path** (`/my+file/`), `+` is just a plus; a space must be `%20`.
- So `?name=John+Doe` → "John Doe", but `/docs/a+b.md` → a file literally named `a+b.md`. Mixed forms produce systems where `a%2Bb` and `a+b` are different values.

## Slug rules that keep URLs clean

- Lowercase everything — some servers treat `/Page` and `/page` as different URLs.
- Replace spaces with `-`; collapse runs of punctuation (`a---b` → `a-b`).
- Transliterate or encode non-ASCII deliberately — `%D1%8F`-style URLs work but are ugly to share and break in some legacy systems.
- Keep the trailing-slash convention consistent; `/page` and `/page/` should 301 to one canonical form, not serve the same content on both.

## Percent-encoding is bytes, not characters

`%D1%8F` is **two bytes** (`D1 8F`) — the UTF-8 encoding of the single character `я`. Encoding happens per UTF-8 byte, which is why one Cyrillic letter becomes six percent-escapes in some legacy systems (UTF-16 code units). One character ≠ one `%XX` pair.
