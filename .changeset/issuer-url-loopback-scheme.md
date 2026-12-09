---
'@modelcontextprotocol/server': patch
---

The Protected Resource Metadata issuer check now accepts `http://[::1]` as a loopback address, like `localhost` and `127.0.0.1`. It now rejects issuer URLs whose scheme is neither `https:` nor `http:`, such as `ftp://localhost/`, even with `dangerouslyAllowInsecureIssuerUrl`.
