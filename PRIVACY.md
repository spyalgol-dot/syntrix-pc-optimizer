# Syntrix PC Optimizer — Privacy Policy

_Last updated: 2026-12-11_

Syntrix PC Optimizer is built to respect your privacy. It is a local desktop tool.

## What we collect

**Nothing for analytics or advertising.** The app contains no telemetry, no
usage tracking, no ad SDKs, and no bundled third-party software.

## When the app goes online

Syntrix PC Optimizer makes two kinds of network request. Neither sends your
personal files, system information or browsing data.

### 1. Update checks (GitHub)

The app checks GitHub, where Syntrix is published
(`https://github.com/spyalgol-dot/syntrix-pc-optimizer`), to see whether a newer
version is available. When you choose to update, it downloads the new installer
from GitHub and checks the file's SHA-256 checksum before installing it.

Like any website, GitHub receives your IP address and the request itself when
this happens. GitHub's own privacy statement covers what GitHub does with that.

### 2. Pro license verification (Gumroad)

When you activate **Syntrix Pro**, the app sends your **license key** and the
**product id** to the storefront's license-verification endpoint
(Gumroad: `https://api.gumroad.com/v2/licenses/verify`) to confirm your
subscription is active. This happens:

- once when you click **Activate**, and
- periodically (about once a day) while the app is running, to confirm the
  subscription is still active.

The response only tells the app whether the subscription is valid/active.

If you never activate Pro, the app makes no license requests.

## What stays on your PC

- Settings: `%APPDATA%\Syntrix\settings.json`
- License token (signed, bound to this PC): `%APPDATA%\Syntrix\license.dat`
- Logs: `%APPDATA%\Syntrix\logs\`
- Game profile state: `%APPDATA%\Syntrix\games\`

These never leave your computer. You can delete them at any time.

## Payments

Payments and billing are handled entirely by the storefront (merchant of
record). Syntrix PC Optimizer never sees or stores your card details.

## Contact

For privacy questions, contact the developer through the storefront product page.
