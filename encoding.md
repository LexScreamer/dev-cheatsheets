# Text encodings: UTF-8, Windows-1251 and mojibake

## The one-rule version

**UTF-8 everywhere** — files, database, HTTP headers, terminal — and mojibake can't happen. The rest of this sheet is for the cases where you can't change that.

## Recognizing the mojibake

| What you see | What happened |
|---|---|
| `ÐŸÑ€Ð¸Ð²ÐµÑ‚` | UTF-8 bytes displayed as Windows-1251/Latin-1 (double-encoded if sequences repeat) |
| `Ïðèâåò` | Windows-1251 bytes displayed as another single-byte code page |
| `?????` | The text was converted to an encoding **that has no glyph** for those characters. **Irreversible** — the data is gone, not hidden |
| `□□□` | Font problem: the data is fine, the font just lacks glyphs |

## Fix order

1. Determine the *actual* encoding of the source (not the declared one): decode candidates until you see human text.
2. Convert **once**, directly from the original encoding to UTF-8. Never "fix mojibake by re-encoding the mojibake" in a chain — that's how double-encoding is born.
3. If you see `?`, the data is lost — go back to the original source; nothing can be recovered from the `?` string.

## UTF-8 facts worth remembering

- UTF-8 is a superset: **ASCII is byte-identical inside UTF-8**. Any valid ASCII file is already valid UTF-8.
- Cyrillic takes 2 bytes per character in UTF-8 versus 1 byte in Windows-1251 — single-byte encodings are "smaller" only for pure non-ASCII text.
- **BOM** (`EF BB BF` at the start of the file) is optional in UTF-8 and breaks some parsers (older PHP, some CSV readers). Prefer UTF-8 without BOM for data files.
- JSON, YAML and HTTP default to UTF-8 — declare nothing and just be UTF-8.
