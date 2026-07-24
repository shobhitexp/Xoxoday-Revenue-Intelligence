Xoxoday Revenue Intelligence Dashboard

A self-contained, client-side dashboard for exploring Xoxoday's revenue data across Business Units, Sales POCs, and Parent Companies — with month-level granularity and a secure, encrypted login. Runs entirely in the browser from a single index.html file; no server or build step required.

Features
Encrypted access. The underlying data is encrypted with AES-256-GCM. The decryption key is derived from the login credentials via PBKDF2 (310,000 iterations). The file contains no readable data and no stored password — only the entered credentials can decrypt it.
Login & logout. Credential-gated entry screen; logout clears the decrypted data from memory and returns to the locked state.
Three analysis cuts. Pivot the same dataset by Business Unit, Sales POC, or Parent Company.
Year → Month drill-down. Each year starts collapsed to a yearly total; click a year header to expand the full Jan–Dec monthly breakdown.
Four metrics. GMV, Net Revenue, SaaS, and Stores — shown per period with grand totals.
Drill-downs. Selecting a Business Unit reveals its POCs; a POC reveals its companies; a company reveals its POC metadata.
Currency toggle. Switch between USD and INR (1 USD = ₹90). INR uses Indian numbering (Lakh / Crore); USD uses K / M / B.
Charts. Annual GMV bar chart and a GMV · NetRev · SaaS · Stores trend line, both currency-aware.
Usage

Open index.html in a browser (or host it — see below) and enter your credentials on the login screen.

Hosting on GitHub Pages
Add index.html to the repository root.
Settings → Pages → Source: main branch / root, then save.
The dashboard will be live at https://<username>.github.io/<repo-name>/.
Data

Data covers Apr 2019 – Jul 2026 at monthly granularity, aggregated across 26 Business Units, 81 Sales POCs, and ~4,300 Parent Companies. All source values are in USD; INR is a display-time conversion.

Security note

This is a client-side protection scheme. On a public site the encrypted data blob is downloadable, which leaves it open in principle to offline brute-force. The high PBKDF2 iteration count and a strong password make this impractical for casual access, but it is not equivalent to server-side authentication. For sensitive data, host from a private repository or place the app behind a real auth layer (e.g. Cloudflare Access, Netlify password protection).

Tech

Vanilla HTML / CSS / JavaScript, Chart.js for charts, and the browser-native Web Crypto and DecompressionStream APIs for decryption and data loading. No dependencies to install.
