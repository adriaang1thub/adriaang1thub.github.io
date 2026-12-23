# Security research — published advisories

**View as a web page: https://adriaang1thub.github.io/**

Coordinated-disclosure vulnerability research in open-source software. Every entry below is a **published** advisory in which the maintainers credited me as reporter. Reports still under embargo are not listed.

| Project | Advisory | Issue | Severity | Fixed in |
|---|---|---|---|---|
| **Cronicle** | [GHSA-47r4-3cv4-9ppm](https://github.com/jhuckaby/Cronicle/security/advisories/GHSA-47r4-3cv4-9ppm) | Unauthenticated RCE: a captured master-auth socket token can be replayed to a sibling node (incomplete fix) (CWE-294, CWE-862) | Critical — `CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:H/A:H` | 0.9.149 |
| **pixi** | [GHSA-4mwr-4w2g-w948](https://github.com/prefix-dev/pixi/security/advisories/GHSA-4mwr-4w2g-w948) | pixi on Windows trusts a system config file any user can create (CWE-427) | Medium — `CVSS:3.1/AV:L/AC:H/PR:L/UI:R/S:U/C:H/I:H/A:H` | 0.86.0 |
| **plumio** | [GHSA-j66h-xh27-r7g6](https://github.com/albertasaftei/plumio/security/advisories/GHSA-j66h-xh27-r7g6) | Path traversal in attachment upload: file creation outside the attachments directory, across organizations (CWE-22, CWE-73) | Medium — `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:N` | 2.13.1 |
| **rattler** (`rattler_package_streaming`, `py-rattler`) | [GHSA-pfr5-c4rw-gq5h](https://github.com/conda/rattler/security/advisories/GHSA-pfr5-c4rw-gq5h) | `.conda` extraction installs ZIP members that other conda tools ignore (CWE-436) | Low — `CVSS:3.1/AV:N/AC:H/PR:L/UI:R/S:U/C:N/I:L/A:N` | 0.30.0 (py-rattler 0.30.2) |
| **node-tar** (`tar` on npm) | [GHSA-5mp5-f8vr-fwgg](https://github.com/isaacs/node-tar/security/advisories/GHSA-5mp5-f8vr-fwgg) | Oversized PAX header silently ignored: a parser differential that hides archive entries from other tar implementations (CWE-436) | Low | 8.0.4 |
| **json-io** (`com.cedarsoftware:json-io`) | [GHSA-q4qh-h993-mhmj](https://github.com/jdereg/json-io/security/advisories/GHSA-q4qh-h993-mhmj) | JSON naming `javax.swing.JEditorPane` makes the reader fetch a sender-chosen URL: SSRF and local file open (CWE-502, CWE-918) | Medium — `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:N/A:N` | 4.119.0 |
| **paperless-ai** | [GHSA-3755-rvvc-gf25](https://github.com/clusterzx/paperless-ai/security/advisories/GHSA-3755-rvvc-gf25) | Quadratic regex stalls the whole server; reachable by non-admin upload and unauthenticated e-mail intake (incomplete fix) (CWE-1333) | Medium — `CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:N/A:H` | 4.8.1 |
| **Re.Pack** (`@callstack/repack-dev-server`) | [GHSA-4v4p-vmh4-mwv9](https://github.com/callstack/repack/security/advisories/GHSA-4v4p-vmh4-mwv9) | Cross-site request forgery in dev-server devtools endpoints (CWE-352) | Medium — `CVSS:3.1/AV:N/AC:L/PR:N/UI:R/S:U/C:N/I:L/A:N` | 5.4.5 |

## Method

- Variant analysis of recent security fixes: incomplete fixes and sibling code paths.
- Parser differentials: two components reading the same bytes differently (archives, XML, tokens).
- Every finding reproduced in a local lab with a negative control before reporting; reports sent only through the project's private channel.

## Pending publication

Further reports have been accepted by maintainers and are awaiting release or CVE assignment. They will be added here once public.
