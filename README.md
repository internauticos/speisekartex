# SpeisekarteX — Developer Documentation

This document helps engineers integrate custom systems with SpeisekarteX. It focuses on API access, data sync flows, and webhooks so you can automate menu management, pricing updates, translations, and more.

- Website: https://www.speisekartex.de
- App: https://app.speisekartex.de
- Legal & contact info: https://www.speisekartex.de/impressum/

> Note: Public developer docs may be evolving. Some details below use placeholders (TBD) until your tenant’s exact configuration is confirmed. Reach out via Impressum/contact to request official credentials and the current API specification.

---

## Getting Started

1. Create an operator account: https://app.speisekartex.de/register
2. Request developer/API access (keys, scopes, environment): via Impressum/contact.
3. Obtain the OpenAPI spec (if available) and environment details.
4. Choose an integration flow:
   - One-way sync from your POS/CMS → SpeisekarteX
   - Two-way sync (read + write) with conflict handling
   - Read-only export to websites/apps

## Environments

- Production base URL: https://api.speisekartex.de (TBD)
- Sandbox/staging URL: https://sandbox.api.speisekartex.de (TBD)

If your tenant uses different domains or paths, follow the details provided with your credentials.

## Authentication

SpeisekarteX supports one of the following (tenant-dependent):

- API Key: send `Authorization: Bearer <API_KEY>` or `X-Api-Key: <API_KEY>`
- OAuth 2.0: obtain `access_token` via client credentials and send `Authorization: Bearer <token>`

Keep keys/tokens secret. Rotate regularly. Prefer per-integration keys and scoped access.

## Core Data Model

- Restaurant: identity and settings
- Menu: a collection of `Category` entries
- Category: groups of `Item`s (e.g., Starters, Mains)
- Item: name, description, price(s), availability, allergens
- Localization: translations per locale for Menu/Category/Item
- Media: optional images

IDs are typically stable across updates; use them for sync and webhooks.

## Example Endpoints (TBD)

These are illustrative patterns. Confirm exact routes via the official API spec.

- List menus: `GET /restaurants/{restaurantId}/menus`
- Get a menu: `GET /menus/{menuId}`
- List items in a menu: `GET /menus/{menuId}/items`
- Update an item: `PUT /items/{itemId}` (partial updates may use `PATCH`)
- Publish menu: `POST /menus/{menuId}/publish`

### cURL

```bash
# List menus
curl -s \
  -H "Authorization: Bearer $API_KEY" \
  "$BASE_URL/restaurants/$RESTAURANT_ID/menus"

# Update an item’s price
curl -s -X PATCH \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "price": { "amount": 12.90, "currency": "EUR" }
  }' \
  "$BASE_URL/items/$ITEM_ID"
```

### Node.js

```js
import fetch from "node-fetch";

async function listMenus(baseUrl, apiKey, restaurantId) {
  const res = await fetch(`${baseUrl}/restaurants/${restaurantId}/menus`, {
    headers: { Authorization: `Bearer ${apiKey}` },
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}
```

### Python

```python
import os
import requests

BASE_URL = os.environ.get("BASE_URL")
API_KEY = os.environ.get("API_KEY")
RESTAURANT_ID = os.environ.get("RESTAURANT_ID")

resp = requests.get(
    f"{BASE_URL}/restaurants/{RESTAURANT_ID}/menus",
    headers={"Authorization": f"Bearer {API_KEY}"},
)
resp.raise_for_status()
menus = resp.json()
```

## Webhooks

Use webhooks to react to changes in near real time.

- `menu.published`: a menu version became live
- `item.updated`: an item changed (price, availability, text)
- `menu.translation.updated`: localization changes

### Delivery

- Endpoint: HTTPS URL you control
- Method: `POST`
- Body: JSON payload (event `type`, resource `id`, current snapshot)
- Signature: HMAC header (e.g., `X-Signature: sha256=...`) — verify with your webhook secret
- Retries: exponential backoff on 4xx/5xx (TBD per tenant)

### Sample Handler (Node.js)

```js
import crypto from "crypto";

function verifySignature(secret, body, signatureHeader) {
  const hmac = crypto.createHmac("sha256", secret).update(body).digest("hex");
  const expected = `sha256=${hmac}`;
  return crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(signatureHeader));
}
```

## Sync Recipes

- POS → SpeisekarteX
  1. Map product categories to `Category`
  2. Map SKUs to `Item` with `price` and `availability`
  3. Push deltas hourly or on change
  4. Publish menu when ready

- CMS/Website ← SpeisekarteX
  1. Fetch published menu and items
  2. Cache JSON and render statically for performance
  3. Refresh on `menu.published` webhook

## Localization

Items and categories can carry translation objects. Recommended practices:

- Use ISO locale tags (e.g., `de-DE`, `en-GB`)
- Fallback to base language on missing keys
- Keep translated `name`/`description` separate from base fields

## Rate Limits & Pagination (TBD)

- Rate: Example 60 requests/minute; back off on `429`
- Pagination: cursor-based (`next`, `prev`) or page-based (`page`, `pageSize`)

## Errors

- HTTP status codes: `400`, `401`, `403`, `404`, `409`, `429`, `500`
- Error body:

```json
{
  "error": {
    "code": "validation_error",
    "message": "Price must be positive",
    "details": { "field": "price.amount" }
  }
}
```

## Security

- TLS-only endpoints
- Do not log secrets
- Rotate API keys regularly
- Use least-privilege scopes per integration
- Verify webhook signatures; reject unsigned requests

## Versioning & Changelog

Ask for the current API version and changelog with your credentials. Track changes in your integration to avoid breaking menu syncs.

## Support

- Website: https://www.speisekartex.de
- App: https://app.speisekartex.de
- Contact: see Impressum (legal page) for the latest contact channels

---

## Next Steps

- Replace `TBD` base URLs and headers with tenant-specific details.
- Add your OpenAPI file (e.g., `openapi.yaml`) to this repo.
- Implement tests for your sync and webhook handlers.

## Disclaimer

- Side project: This project is developed independently as a personal side project and is not backed by any private investor. It is entirely self-financed by the author.
- No warranties: The software and documentation are provided “as-is”, without any warranties or guarantees. Use at your own risk.
- Donations: If you wish to support the project financially, you can do so via the support page or by contacting us for more information:
  - Support page: https://www.paypal.com/donate/?hosted_button_id=P2H9XH9X8RAK2
  - From 200 EUR: A formal donation invoice can be issued for submission to the German tax office (Finanzamt).
  - Under 200 EUR: Your payment receipt/ticket is generally sufficient as simplified proof. Please consult your tax advisor regarding your specific situation.