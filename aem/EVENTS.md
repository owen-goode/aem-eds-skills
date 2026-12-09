# Adobe I/O Events for AEM — Webhooks & Subscriptions

> Source: [Adobe Developer Portal — Adobe I/O Events for AEM](https://developer.adobe.com/events/docs/guides/using/aem/), [AEM as a Cloud Service Eventing](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/overview/integrations/adobe-io-events)
> Last verified: November 2026

**Category:** [[INDEX]] | [[OVERVIEW]] | [[AUTH]] | [[REFERENCE]]
**Parent:** [[INDEX]]

---

## 1. Overview & Event-Driven Architecture

Adobe I/O Events enables near-real-time event streaming from AEM as a Cloud Service to external webhooks, serverless functions (Adobe App Builder / AWS Lambda / Azure Functions), or enterprise message buses.

```mermaid
sequenceDiagram
    autonumber
    participant Author as AEM Author (Cloud Service)
    participant IOEvents as Adobe I/O Event Broker
    participant Webhook as External Webhook / Middleware

    Note over Webhook,IOEvents: Initial Webhook Handshake
    IOEvents->>Webhook: GET /webhook?challenge=abc123xyz
    Webhook-->>IOEvents: 200 OK { "challenge": "abc123xyz" }

    Note over Author,Webhook: Event Emission Lifecycle
    Author->>Author: User creates or publishes Asset
    Author->>IOEvents: Emits event payload via internal pipeline
    IOEvents->>Webhook: POST /webhook (CloudEvent payload + x-adobe-signature)
    Webhook->>Webhook: Validate HMAC SHA-256 signature
    Webhook-->>IOEvents: 200 OK
```

---

## 2. Standard Event Codes Reference

### AEM Assets Events
| Event Code | Trigger Condition |
|------------|-------------------|
| `aem.assets.asset.created` | New asset created or uploaded into the DAM. |
| `aem.assets.asset.updated` | Asset binary or primary content modified. |
| `aem.assets.asset.deleted` | Asset deleted from JCR repository. |
| `aem.assets.asset.metadata_updated` | JCR metadata properties updated under `jcr:content/metadata`. |
| `aem.assets.asset.rendition_created` | Asset Compute service completes rendition generation. |

### AEM Sites & Content Fragment Events
| Event Code | Trigger Condition |
|------------|-------------------|
| `aem.pages.page.published` | Page activated / published to Publish tier. |
| `aem.pages.page.unpublished` | Page deactivated / unpublished. |
| `aem.pages.page.created` | New page created under `/content`. |
| `aem.pages.page.updated` | Page content or structure modified on Author. |
| `aem.content_fragments.cf.created` | New Content Fragment created. |
| `aem.content_fragments.cf.updated` | Content Fragment fields modified. |

---

## 3. Webhook Registration & Verification Handshake

When registering a webhook endpoint in Adobe Developer Console, Adobe sends a verification `GET` challenge request. The endpoint **must** immediately return the challenge value.

> [!IMPORTANT]
> The endpoint must echo the `challenge` value back as JSON with HTTP 200. An endpoint that does not echo the challenge cannot be verified, and the registration will not complete.

### Handshake Challenge Request (from Adobe I/O)
```http
GET https://api.mycompany.com/webhooks/aem?challenge=67482930492817349182
```

### Required Handshake Response (from Your Webhook)
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "challenge": "67482930492817349182"
}
```

---

## 4. Event Payload Anatomy (CloudEvents Standard)

```json
{
  "event_id": "8f481a7b-8e39-d892-4b1a-43a0e9a16f2b",
  "event": {
    "xdmEventEnvelope:objectType": "aem.assets.asset.created",
    "activitystreams:published": "2026-11-16T09:15:30.000Z",
    "activitystreams:actor": {
      "xdmActor:id": "techacct:12345@AdobeID"
    },
    "activitystreams:object": {
      "@id": "https://author-p12345-e67890.adobeaemcloud.com/api/assets/wknd/photos/hero.jpg",
      "xdmAsset:asset_id": "urn:aaid:aem:8f481a7b-8e39-d892-4b1a-43a0e9a16f2b",
      "xdmAsset:asset_name": "hero.jpg",
      "xdmAsset:path": "/content/dam/wknd/photos/hero.jpg",
      "xdmAsset:format": "image/jpeg",
      "xdmAsset:size": 245102
    }
  }
}
```

---

## 5. Security & Signature Verification

Every outbound webhook delivery includes security headers:
- `x-adobe-signature`: Base64-encoded HMAC-SHA256 signature of the payload computed with your client secret.
- `x-adobe-event-id`: Unique UUID for idempotency deduplication.

> [!IMPORTANT]
> Verify `x-adobe-signature` against the raw payload bytes, using a timing-safe comparison as in the example below, **before** processing any event. Use `x-adobe-event-id` to deduplicate deliveries.

### Verification Algorithm (Node.js Example)
```javascript
import crypto from 'node:crypto';

function verifyAdobeSignature(payloadBuffer, signatureHeader, clientSecret) {
  const hmac = crypto.createHmac('sha256', clientSecret);
  hmac.update(payloadBuffer);
  const digest = hmac.digest('base64');
  return crypto.timingSafeEqual(Buffer.from(digest), Buffer.from(signatureHeader));
}
```

---

## 6. Live-Verified Notes (empirical)

> Verified November 2026 on AEM as a Cloud Service.

- **Timeout Threshold:** Webhook responses must return HTTP 200 within **5 seconds**. If the endpoint times out or returns 5xx errors, Adobe I/O initiates an exponential backoff retry cycle (5 retries over 30 minutes) before disabling the subscription.
- **Idempotent Handling:** Network retries can result in duplicate event deliveries. Consumers must record and deduplicate incoming `event_id` values.
