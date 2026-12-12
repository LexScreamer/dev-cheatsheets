# File checksums: verifying downloads

## Windows (cmd)

```bat
:: SHA-256
certutil -hashfile file.zip SHA256

:: MD5 (legacy, only for old manifests)
certutil -hashfile file.zip MD5
```

## Linux / macOS

```bash
sha256sum file.zip              # Linux
shasum -a 256 file.zip          # macOS
md5sum file.zip                 # Linux (legacy manifests)
```

## Verify against a published list

```bash
# Save the official manifest next to the file, then:
sha256sum -c SHA256SUMS         # prints OK/FAILED per file

# Single file vs a known value:
echo "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08  file.zip" | sha256sum -c -
```

## Rules that actually matter

- **Take the expected hash only from the official site** of the software, over HTTPS — not from the mirror or the chat message where you found the link.
- **A matching hash proves the file matches the manifest**, not that the software is safe. If the download server was compromised and publishes a fresh manifest, hashes match all the way down. Signatures (GPG, Authenticode) are stronger: they tie the file to a maintainer's key, not to a server.
- **MD5 and SHA-1 are fine for detecting accidental corruption**, but collision attacks against them are practical — never rely on them as a security check for untrusted files.
- **Any change to the file changes the entire hash** (avalanche effect). "It looks mostly the same" is not a thing with hashes.
- **Line endings matter**: re-saving a text file with CRLF→LF changes its hash without changing the meaning.
- **An empty file has a well-defined hash** — `SHA-256("")` is a fixed 64-character value, not emptiness.
