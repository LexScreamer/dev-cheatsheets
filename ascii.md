# ASCII: the 128 characters that start everything

## Ranges

| Range | What lives there |
|---|---|
| 0–31 | Control characters (invisible) |
| 32 | Space |
| 48–57 | Digits `0-9` |
| 65–90 | Uppercase `A-Z` |
| 97–122 | Lowercase `a-z` |
| 33–47, 58–64, 91–96, 123–126 | Punctuation and symbols |
| 127 | DEL |

Anchors worth memorizing: `0` = 48, `A` = 65, `a` = 97. Lowercase = uppercase + 32.

## Control characters you actually meet

| Escape | Byte | Name | Note |
|---|---|---|---|
| `\n` | 10 (0x0A) | LF, newline | Unix line ending |
| `\r` | 13 (0x0D) | CR | Windows uses `\r\n`; classic Mac OS used bare `\r` |
| `\t` | 9 (0x09) | Tab | |
| `\0` | 0 | NUL | C-string terminator |

## Escape vs byte — the classic confusion

`"\n"` in source code is **two characters** (`\` and `n`) that the compiler turns into **one byte** (0x0A). In a hex dump you'll see `0A`, not `5C 6E`. If you *want* the two visible characters, escape the backslash: `"\\n"`.

## Line endings

| Platform | Bytes |
|---|---|
| Unix / modern macOS | `0A` |
| Windows | `0D 0A` |
| Classic Mac OS (≤9) | `0D` |

Converting line endings changes the file byte-for-byte — and its hash. This is the #1 reason a "same content" file has a different checksum (see [checksums.md](checksums.md)).

## Beyond 127

ASCII is 7-bit. Everything above 128 is *not* ASCII — it's the first byte of UTF-8 multibyte sequences or a single-byte code page (Windows-1251, Latin-1…). If a "text" file contains bytes ≥ 128 and shows garbage, that's an encoding mismatch, not ASCII (see [encoding.md](encoding.md)).
