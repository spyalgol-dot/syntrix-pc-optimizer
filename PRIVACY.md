# Syntrix PC Optimizer — Privacy Policy

_Last updated: 2026-05-29_

Syntrix PC Optimizer is built to respect your privacy. It is a local desktop tool.

## What we collect

**Nothing for analytics or advertising.** The app contains no telemetry, no
usage tracking, no ad SDKs, and no bundled third-party software.

## The only network request

When you activate **Syntrix Pro**, the app sends your **license key** and the
**product id** to the storefront's license-verification endpoint
(Gumroad: `https://api.gumroad.com/v2/licenses/verify`) to confirm your
subscription is active. This happens:

- once when you click **Activate**, and
- periodically (about once a day) while the app is running, to confirm the
  subscription is still active.

The response only tells the app whether the subscription is valid/active. No
personal files, system information, or browsing data are ever transmitted.

If you never activate Pro, the app makes **no network requests at all**.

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
