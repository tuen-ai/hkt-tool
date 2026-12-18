# Security Policy

## Supported Versions

The latest version on the default branch (`main`) is actively maintained and supported for security updates.

Older local copies, saved bookmarklets, and GitHub Pages deployments that have not yet updated from `main` are not supported separately. Pull the latest `main` and reinstall bookmarklets when their loader changes to receive fixes.

## Reporting a Vulnerability

Report suspected vulnerabilities privately. Do not open a public issue or discussion that includes exploit details, proof-of-concept files, or other sensitive information before a fix is ready.

1. Prefer a [GitHub Security Advisory](https://github.com/tuen-ai/hkt-tool/security/advisories/new) on this repository.
2. If private reporting is unavailable, open a minimal issue that only requests private contact. Leave reproduction steps and sensitive details out of that issue.

Please include:

- What you observed and the impact
- Reproduction steps
- Affected files (for example `index.html`, `excel-picker.html`, or files under `maizuo-export-toolkit/`)
- Browser and version, if relevant

You can expect an initial response within 7 days. If the report is accepted, a fix will be prepared on `main` before public disclosure. If it is declined, you will be told why.

## Scope

These are client-side browser utilities and bookmarklets. They clean and verify Excel seat-detail reports locally in the browser, and they export order and seat data from pages you already have open. Spreadsheet and report data stay in the browser; this project does not upload those files.

**In scope**

- Cross-site scripting (XSS) in the HTML tools, install pages, or bookmarklet scripts
- Unsafe DOM or script handling, including `javascript:` bookmarklet loaders and scripts those loaders fetch
- Spreadsheet or report parsing and export issues that can execute unexpected content, corrupt output, or leak local file contents
- Handling of presets stored in `localStorage` by these tools

**Out of scope**

- The third-party ticketing site the bookmarklets run on, and flaws that exist only in that site
- The external page-view counter
- The user's browser, operating system, or files after they have been exported
- Readability of the published pages. Obfuscation of the GitHub Pages build is not a security boundary.

Reports that fall outside this scope may be closed without a fix.
