# Notification services for Cadence: in-house vs Knock, Novu, Courier, MagicBell

Researched 2026-12-01. Facts only; no recommendation. Every pricing fact was checked 2026-12-01. "Not verified" means no primary source confirmed the claim during this pass.

## Question

Cadence is a React Router v7 SSR app (Node) on SQLite and Drizzle. It already sends transactional email through Postmark. Its recipients are Students, Instructors, Platform Admins and Team Admins. It needs an in-app inbox and email, and web push is a candidate; there is no native app. It has under 10k MAU. How do these options compare?

- **A.** Build in-house: a SQLite inbox table, Postmark for email, and Web Push through VAPID and a service worker.
- **B.** Knock
- **C.** Novu
- **D.** Courier
- **E.** MagicBell

## TL;DR (facts, not a decision)

- **Postmark:** Knock, Novu and Courier each document a first-party Postmark integration. MagicBell's email channel docs list Amazon SES, Ping Email, Mailgun, SMTP and SendGrid, with no Postmark. Its marketing pages do name Postmark, so the two sources conflict.
- **Web push:** None of Knock, Novu or Courier has a first-party web push channel. Knock says so explicitly and routes web push through FCM. Novu lists FCM, OneSignal, Pusher Beams, Pushpad and Push Webhook. Courier lists third-party push providers, including Pusher Beams' `web` mode and MagicBell. MagicBell has a native Web Push channel that uses your VAPID keys, plus a `WebPushButton` React component.
- **iOS/iPadOS:** Web push works only for web apps added to the Home Screen with a `standalone` or `fullscreen` manifest (16.4+). Permission must be requested from a user gesture. Declarative Web Push, which needs no service worker, arrived in iOS/iPadOS 18.4 for Home Screen web apps.
- **React and SSR:** Every vendor's inbox UI is browser-only. Knock's and Novu's Next.js examples use `"use client"`, and Courier's guide says `"use client"` is required. Knock's `KnockProvider` has an `enabled` prop that keeps the client idle (no identify call, no requests, no websocket) until identity is ready.
- **User auth:**
  - Knock: RS256 JWT signed with your signing key (`signUserToken`, default 1h).
  - Novu: HMAC-SHA256 `subscriberHash`.
  - Courier: JWT minted by calling Courier's `/auth/issue-token`, which never expires if you omit `expires_in`.
  - MagicBell: HS256 JWT signed with the project secret.
- **Real-time:** All four vendors use WebSockets. An in-house build would need its own transport. SSE through `EventSource` is one option, and it is limited to 6 connections per browser per domain on HTTP/1.
- **Free tiers:**
  - Knock: 10,000 messages/month, counted per channel per user.
  - Novu: 10,000 workflow runs/month.
  - Courier: 10,000 sends/month, where a multi-channel send to one person counts as one send.
  - MagicBell: 1,000 deliveries/month, counted per channel.
- **First paid tiers:**
  - Knock Starter: $250/mo.
  - Novu Pro: from $30/mo.
  - Courier Business: $0.005 per send with no free allowance once you upgrade, so 50k sends cost $250.
  - MagicBell Startup: $249/mo.
- **Self-hosting:** Only Novu can be self-hosted. Its repo is MIT outside the `enterprise/` folder, which is under a proprietary license. The Community edition lacks email activity tracking, branding removal, custom environments and multiple team members (max 1). It needs MongoDB, Redis and S3.
- **EU data residency:**
  - Novu: EU region (`eu.api.novu.co`, `wss://eu.socket.novu.co`), including on the Free plan.
  - Courier: EU datacenter (`api.eu.courier.com`), listed under the Business plan.
  - Knock: "coming soon … by the end of 2026" per its docs.
  - MagicBell: no region information found.
- **In-house cost:** The in-house path pays only Postmark. Postmark Basic is $15/mo for 10k emails and the Free tier is 100 emails. The work to build is the inbox schema and API, preferences, digests and batching, a real-time transport, the push subscription lifecycle, and the service worker.

## Comparison table

| Dimension | A. In-house | B. Knock | C. Novu | D. Courier | E. MagicBell |
|---|---|---|---|---|---|
| **In-app UI** | Build it yourself | `@knocklabs/react`: `NotificationFeedPopover`, `NotificationFeed`, `NotificationIconButton`, plus headless hooks | `@novu/react` `<Inbox />` (Bell, Notifications, Preferences), headless hooks, `@novu/js` | `@trycourier/courier-react`: `CourierInbox`, `CourierInboxPopupMenu`, toasts, `CourierPreferences`, plus a custom-UI path | `@magicbell/react`: `FloatingInbox`, `Inbox`, `UserPreferences`, `WebPushButton`, toasts |
| **SSR fit** | Native: loaders read SQLite | Client component (`"use client"` in its Next.js guide); `enabled` prop defers the client; `identificationStrategy: "skip"` | Client component (`'use client'` in its Next.js example); React Router `routerPush` example | `"use client"` required; `ssr:false` not needed; mint the JWT server-side | Not verified: no SSR notes found |
| **User auth** | Your existing session | RS256 JWT (enhanced security mode) | HMAC-SHA256 `subscriberHash` | JWT from `POST /auth/issue-token` with scopes | HS256 user JWT signed with the project secret |
| **Postmark** | Already in use | Yes, first-party | Yes, first-party | Yes, first-party | Not in docs (SMTP channel exists; Postmark-over-SMTP not verified) |
| **Web push** | `web-push` npm (VAPID) plus a service worker | No first-party channel; FCM for web | FCM, OneSignal, Pusher Beams, Pushpad, Push Webhook; no first-party channel | No first-party channel; providers include Pusher Beams `web` mode, OneSignal, MagicBell | First-party Web Push channel with VAPID keys and `WebPushButton` |
| **Preferences** | Build it yourself | PreferenceSet (workflow, category, channel), per-tenant, hosted or custom preference center | Workflow defaults, subscriber global, subscriber per-workflow; "critical" workflows ignore preferences; Inbox preferences UI | Topics, channels and digest schedules; hosted page or `CourierPreferences` | Category × channel preferences, topic subscriptions, `UserPreferences` component |
| **Batching and digests** | Build it yourself | Batch function: window, key, max activities; 90-day max window; renders 10 items (100 on Enterprise) | Digest step, regular or scheduled; max window Free 24h, Pro 7d, Team 90d | Digests on subscription topics (instant, daily, weekly …), plus a Batch node | Not verified: no digest feature found in docs |
| **Real-time** | Build it yourself (SSE, WS or polling) | WebSocket (`wss://*.knock.app`) | WebSocket (`@novu/js` maintains it) | WebSocket (`wss://realtime.courier.com` and others in its CSP list) | WebSocket (`magicbell-js/realtime`) |
| **Free tier** | Postmark Free is 100 emails/mo | 10k messages/mo | 10k workflow runs/mo | 10k sends/mo | 1k deliveries/mo |
| **First paid tier** | Postmark Basic $15/mo for 10k | Starter $250/mo with 50k messages | Pro from $30/mo with 30k runs | Business $0.005/send | Startup $249/mo with 50k deliveries |
| **Self-host and licence** | Your code | SaaS only; SDKs MIT/Apache-2.0 | MIT core plus proprietary `enterprise/`; Community self-host edition | SaaS only (no self-host found); SDKs MIT/Apache-2.0 | SaaS only (no self-host found); SDKs MIT |
| **Data export** | Your DB | Warehouse export to S3, S3-compatible storage and BigQuery | Self-host or API (no dedicated export doc found) | Not verified | Not verified |
| **Residency** | Wherever you host | EU "coming soon … end of 2026" | US and EU (EU on Free) | US and EU (EU listed under Business) | Not verified |

## A. Build in-house

### Web platform pieces

- **Push API:**
  - An app needs an active service worker to receive push messages. It subscribes with `PushManager.subscribe()`, and the resulting `PushSubscription` holds the endpoint and encryption keys. https://developer.mozilla.org/en-US/docs/Web/API/Push_API
  - The endpoint is a secret capability URL, and you must protect against CSRF. MDN marks the Push API Baseline "widely available" since March 2023. Firefox applies a push quota, but messages that show notifications are exempt. https://developer.mozilla.org/en-US/docs/Web/API/Push_API
- **`subscribe()`:**
  - `applicationServerKey` is an ECDSA P-256 public key. If you pass it, all messages must use VAPID with a JWT signed by the matching private key.
  - Chrome and Edge reject the subscription unless `userVisibleOnly: true`.
  - Call it from a user gesture; Firefox enforces this since v72.
  - It requires a secure context.
  - https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe
- **Notifications API:**
  - Requires a secure context. `requestPermission()` "should only be called when handling a user gesture".
  - On mobile you must use persistent notifications, created with `ServiceWorkerRegistration.showNotification()`, because the `Notification()` constructor throws a `TypeError` on most mobile browsers.
  - https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API and https://developer.mozilla.org/en-US/docs/Web/API/Notification/requestPermission_static
- **Service workers:** Work only in secure contexts (HTTPS, or `http://localhost` for development). The lifecycle is download, install, activate, and a new version waits until no page uses the old one. https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
- **Server-sent events** (a candidate real-time transport for the inbox badge):
  - Uses `EventSource` with a `text/event-stream` response and reconnects automatically (`retry` field).
  - On HTTP/1 the connection limit is 6 per browser per domain. On HTTP/2 the server and client negotiate it (default 100).
  - https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
- **Protocol specs** (implemented by the `web-push` library; RFC numbers not re-verified on the library's README):
  - RFC 8030 Generic Event Delivery Using HTTP Push: https://www.rfc-editor.org/rfc/rfc8030
  - RFC 8291 Message Encryption for Web Push: https://www.rfc-editor.org/rfc/rfc8291
  - RFC 8292 VAPID: https://www.rfc-editor.org/rfc/rfc8292

### `web-push` npm library

- **Release:** Latest is **4.0.0**, published 2026-11, licence **MPL-2.0**, `engines.node >= 16`. https://registry.npmjs.org/web-push/latest
- **v4.0.0 changes** (released 2026-11-10): the package migrated to ESM, moved to class syntax, and switched the CLI to `parseArgs`. https://github.com/web-push-libs/web-push/releases/tag/v4.0.0
- **API:** The README documents `generateVAPIDKeys()`, `setVapidDetails(subject, publicKey, privateKey)` and `sendNotification` options `TTL`, `urgency` (very-low, low, normal or high) and `topic` (max 32 chars, used for coalescing). https://github.com/web-push-libs/web-push
- **Safari caveat:** The README warns that a VAPID `subject` using an `https://localhost` URI makes Safari's push endpoint reject requests with `BadJwtToken`. https://github.com/web-push-libs/web-push

### Postmark

Postmark plans, checked 2026-12-01 (https://postmarkapp.com/pricing):

| Plan | Price | Included emails | Overage per 1k | Notes |
|---|---|---|---|---|
| Free | $0 | 100/mo | No overage | |
| Basic | $15/mo | 10k | $1.80 | |
| Pro | $16.50/mo | 10k | $1.30 | Retention customizable up to 365 days |
| Platform | $18/mo | 10k | $1.20 | Retention customizable up to 365 days |

Default retention is 45 days. The page lists message-stream limits per plan. The listed rates put 50k emails at about $66–$87/mo; that figure is our own arithmetic.

### What must be built (in-house)

This list comes from comparing against the vendor features above; it is our own inference, not a cited source.

- Inbox table(s) in SQLite with Drizzle, covering read, seen and archived state, unread counts and pagination.
- Server routes or loaders for the inbox.
- A real-time channel (SSE, websocket or polling) and its reconnect handling.
- Per-recipient-role preferences (category × channel) and a preference UI.
- Unsubscribe links for email.
- Batching and digest scheduling, which needs a job runner or cron on Node.
- Template rendering for in-app, email and push.
- Push subscription storage per device, cleanup of expired subscriptions (`pushsubscriptionchange` handling, and HTTP 404/410 from push services; the status-code detail is not verified here), and the service worker with a `notificationclick` handler.
- iOS Home Screen install guidance in the UI.
- Delivery logging and observability.

## B. Knock (knock.app)

- **In-app UI:** `@knocklabs/react` contains the headless hooks and the prebuilt `NotificationFeedPopover`, `NotificationFeed` and `NotificationIconButton`. https://docs.knock.app/in-app-ui/react/overview
- **SSR:**
  - The Next.js quickstart says the inbox file "uses client-side React APIs, [so] it will need to be a client component" and starts with `"use client"`. https://docs.knock.app/llms-full.txt
  - `KnockProvider` props include `identificationStrategy`, which defaults to `inline` and can be set to `skip`. https://docs.knock.app/in-app-ui/react/sdk/reference (text via https://docs.knock.app/llms-full.txt)
  - It also takes `enabled`. When `false`, "no identify call, no API requests, and no websocket". The docs recommend it for gating on an enhanced-security token that isn't ready on first render. Same source.
- **Auth:**
  - In enhanced security mode, requests without a signed user token are rejected. The JWT is RS256, signed with the signing key, and needs the `sub` claim.
  - The Node SDK's `signUserToken` defaults to 3600s, and `onUserTokenExpiring` lets you refresh. The mode is off by default, so enable it before production.
  - https://docs.knock.app/in-app-ui/security-and-authentication
- **Real-time:** WebSockets to `*.knock.app`. The suggested CSP is `connect-src 'self' https://*.knock.app wss://*.knock.app`. There is an option to auto-disconnect sockets in inactive tabs. https://docs.knock.app/in-app-ui/security-and-authentication, https://docs.knock.app/in-app-ui/react/feed
- **Postmark:**
  - Supported as a first-party channel: server API key, From address, incoming webhook for delivered, bounced and spam-complaint events, and Knock or Postmark open and link tracking.
  - It uses the `outbound` stream by default. Override with `{"MessageStream": "broadcasts"}`.
  - https://docs.knock.app/integrations/email/postmark
- **Web push:**
  - Push providers are APNs, FCM, Expo, OneSignal and Amazon SNS. https://docs.knock.app/integrations/push/overview
  - "Knock does not have a first-party web push channel. Instead, you'll use FCM to send messages to a user's browser." https://docs.knock.app/tutorials/sending-web-push-notifications-with-fcm
- **Preferences:** A PreferenceSet holds opt-outs by channel type, category and workflow, plus per-tenant preferences. A hosted (no-code) or custom preference center is available. https://docs.knock.app/concepts/preferences
- **Batching:**
  - The batch window can be fixed, dynamic, relative or sliding, up to 90 days. You can set a batch key and a max activity count.
  - Templates get 10 activities and actors by default, or 100 on Enterprise.
  - The docs say batching suits bursts, and recommend supplying events yourself for scheduled digests.
  - https://docs.knock.app/designing-workflows/batch-function
- **Pricing:** see the pricing table. A message is "a single message delivered to a single user on a single channel". Messages suppressed by preferences and failed messages are not billed. https://knock.app/pricing
- **Lock-in and export:** Warehouse export sends messages, message events and the recipient change stream to BigQuery, S3 or S3-compatible storage. Plan availability is not verified. https://docs.knock.app/integrations/extensions/data-sync
- **Licences:** The platform is SaaS. GitHub SDKs are MIT (javascript, cli) or Apache-2.0 (node, python, go, ruby). https://github.com/knocklabs/javascript, https://github.com/knocklabs/knock-node
- **Residency:** "EU data residency is coming soon. We expect to support EU data residency by the end of 2026." The hosting region is not stated. https://docs.knock.app/manage-your-account/knock-plans

## C. Novu (novu.co)

- **In-app UI:** `@novu/react` provides `<Inbox />` plus the subcomponents Bell, Notifications, InboxContent and Preferences, and headless hooks. `@novu/js` is framework-agnostic. Requires React 18+. https://docs.novu.co/platform/inbox/overview
- **SSR:** The Next.js example starts with `'use client'`. The React example wires `routerPush` to React Router's `useNavigate`. No SSR-specific guidance was found. https://docs.novu.co/platform/inbox/react/get-started
- **Auth:**
  - The HMAC-SHA256 `subscriberHash` is computed server-side with your secret. With HMAC on, the Inbox won't load without it, and a `contextHash` is required when you use `context`.
  - Some docs name the field `subscriberHash` and others `hmacHash`, so check against your SDK version.
  - https://docs.novu.co/platform/inbox/prepare-for-production
- **Real-time:** "The `@novu/js` client automatically maintains a WebSocket connection." The EU socket is `wss://eu.socket.novu.co`. https://docs.novu.co/.mintlify/skills/inbox-integration/references/headless-inbox-examples, https://docs.novu.co/platform/inbox/react/get-started
- **Postmark:** Supported. You can also use Postmark-hosted templates through `_passthrough.body` `TemplateId` or `TemplateAlias`. https://docs.novu.co/platform/integrations/email/postmark
- **Web push:** Providers are FCM, Expo, APNs, OneSignal, Push Webhook, Pusher Beams and Pushpad. The page mentions FCM "for web app", but there is no first-party web push. https://docs.novu.co/platform/integrations/push
- **Preferences:**
  - Precedence runs workflow defaults, then subscriber global, then subscriber per-workflow.
  - "Critical" workflows ignore subscriber preferences.
  - The Inbox has a preferences view, and preferences are tenant-scoped when you use context.
  - https://docs.novu.co/platform/concepts/preferences
- **Digest:**
  - Regular windows (seconds to months) or scheduled ones (minute, hourly, daily, weekly or monthly, in the subscriber's time zone). The default key is `subscriberId`, plus one aggregation key.
  - The maximum window is Free 24h, Pro 7d, Team 90d, Enterprise custom.
  - https://docs.novu.co/platform/workflow/add-and-configure-steps/configure-action-steps/digest
- **Pricing:** see the pricing table. https://novu.co/pricing
- **Licence (open core):**
  - The repo `LICENSE-ENTERPRISE` says content under `enterprise/packages` uses the proprietary "Novu Proprietary Software License". Approval is required, modification is prohibited, and it is limited to internal use.
  - Everything else is MIT.
  - The README describes the model as "Open Core" and lists the `enterprise` folder as commercially licensed.
  - The default branch is `next`.
  - https://github.com/novuhq/novu/blob/next/LICENSE-ENTERPRISE, https://github.com/novuhq/novu/blob/next/LICENSE-MIT, https://github.com/novuhq/novu/blob/next/README.md
- **Self-hosting:**
  - The Community edition runs the API, Worker, WS and Dashboard.
  - Requirements: MongoDB (M20+ on Atlas, or 2 GB/20 GB single-VM), Redis with AOF, and S3-compatible storage (10 GB minimum). A single-VM option needs 4 vCPU and 8 GB RAM.
  - There is no social login. https://docs.novu.co/community/self-hosting-novu/overview
  - Cloud-only features: email activity tracking, removal of Novu branding, custom environments, and more than one team member (self-host max 1). The Inbox, digest and preferences components are in both. https://docs.novu.co/community/self-hosted-and-novu-cloud
- **Residency:** The US is the default and the EU is at `eu.api.novu.co`. The pricing page lists US and EU data residency on Free, and Enterprise adds SG, UK, AU, JP, KR and custom regions. https://novu.co/pricing, https://docs.novu.co/platform/inbox/react/get-started

## D. Courier (courier.com)

- **In-app UI:**
  - `@trycourier/courier-react` (or `-react-17`) provides `CourierInbox` and `CourierInboxPopupMenu`, a web component `@trycourier/courier-ui-inbox`, and a custom-UI path. https://www.courier.com/docs/in-app/add-an-inbox
  - The older `@trycourier/react-inbox` and `react-provider` packages are deprecated (v8 migration). https://www.courier.com/docs/sdk-libraries/courier-react-v8-migration-guide
  - Components style themselves inline, so the CSP needs `style-src 'unsafe-inline'`. https://www.courier.com/docs/in-app/add-an-inbox
- **SSR:**
  - "`"use client"` is required". Wrapping in `ssr:false` "costs you the prerender and buys nothing".
  - Mint the JWT in a route handler. Guard `signIn` with a ref because "A second `signIn` signs the first user out again".
  - https://www.courier.com/docs/guides/add-an-inbox-to-nextjs.md
- **Auth:**
  - Your backend calls `POST https://api.courier.com/auth/issue-token` with scopes such as `user_id:<id>`, `inbox:read:messages`, `inbox:write:events` and `read:preferences`/`write:preferences`.
  - Omitting `expires_in` "mints a token that never expires". The SDKs don't refresh tokens.
  - https://www.courier.com/docs/in-app/authenticate-users.md
- **Real-time:** The CSP list includes `wss://realtime.courier.io`, `wss://realtime.courier.com` and `wss://realtime.eu.courier.io`, which implies WebSocket. The page does not name the transport explicitly. https://www.courier.com/docs/in-app/add-an-inbox
- **Postmark:** Supported. Overrides include `MessageStream`, and you can use Postmark templates. https://www.courier.com/docs/external-integrations/email/postmark
- **Web push:**
  - Push providers include APNs, FCM, Expo, OneSignal, Airship, Amazon SNS, Pusher Beams, Pusher, MagicBell, Pushbullet, Beamer and NowPush. Courier has no first-party web push channel. https://www.courier.com/docs/integrations/push/overview.md
  - The FCM page covers Android and iOS only. https://www.courier.com/docs/integrations/push/firebase-fcm.md
  - The Pusher Beams profile supports a `web` mode. https://www.courier.com/docs/integrations/push/pusher-beams.md
- **Preferences:** A hosted preference page, or the `CourierPreferences` component with headless hooks covering topics, channels and digest schedules. https://www.courier.com/docs/platform/preferences/embedding-preferences, https://www.courier.com/docs/platform/preferences/preferences-overview
- **Digest and batching:**
  - "A digest lives on a subscription topic, not on the journey". Schedules can be instant, daily, weekdays, weekly, custom or monthly.
  - Item `limit` ranges 1–100 (default 10). A separate Batch node groups bursts.
  - Plan availability is not stated.
  - https://www.courier.com/docs/guides/send-a-daily-digest.md
- **Billing unit:** "Courier counts sends, not deliveries, so a multi-channel template to one person is one send even when it delivers email and an inbox message." https://www.courier.com/docs/guides/keep-your-email-provider
- **Pricing:** see the pricing table. https://www.courier.com/pricing
- **Lock-in:**
  - The platform is SaaS, and no self-host option was found.
  - SDKs: `courier-web` is MIT; `courier-node` and others are Apache-2.0. https://github.com/trycourier/courier-web, https://github.com/trycourier/courier-node
  - Bulk data export is not verified.
- **Residency:** An EU datacenter at `api.eu.courier.com` with EU `apiUrls`; "Mint the JWT against the same region as the client". https://www.courier.com/docs/in-app/authenticate-users.md
  - The pricing page lists EU Data Residency under Business. https://www.courier.com/pricing

## E. MagicBell (magicbell.com)

- **In-app UI:** `@magicbell/react` provides `ContextProvider` (requires `token`), `FloatingInbox`, `Inbox`, `InlineNotification`, `UserPreferences`, `ToastContainer`, Slack buttons and `WebPushButton`. Preact, Svelte and Web Components variants also exist. https://www.magicbell.com/docs/libraries/magicbell-react, https://www.magicbell.com/docs
- **SSR:** No SSR guidance found (not verified).
- **Auth:**
  - The user JWT is HS256, signed with the project Secret Key, with claims `user_email` and/or `user_external_id` plus `api_key`.
  - Expiry is not mandated, and the examples use 1 year.
  - https://www.magicbell.com/docs/api/authentication/user
- **Real-time:** The realtime client (`magicbell-js/realtime`) delivers "through WebSocket connections" and auto-reconnects. https://www.magicbell.com/docs/libraries/magicbell-js
- **Postmark:**
  - Not listed. The email providers are Amazon SES, Ping Email, Mailgun, SMTP and SendGrid. https://www.magicbell.com/docs/channels/email
  - Marketing pages mention Postmark (https://www.magicbell.com/email), so the marketing conflicts with the docs.
  - Using Postmark's SMTP through the SMTP channel is not verified.
- **Web push:**
  - A first-party Web Push channel configured with your VAPID public and private keys. Tokens come from `PushSubscription` endpoint and keys. https://www.magicbell.com/docs/channels/web_push
  - `WebPushButton` needs a service worker containing `importScripts('https://assets.magicbell.io/web-push-notifications/sw.js')`. https://www.magicbell.com/docs/libraries/magicbell-react
  - The product page states iOS 16.4+ support for Home Screen PWAs. https://www.magicbell.com/web-push
  - Repos `webpush-ios-template` and `pwa-inbox` exist on GitHub. https://github.com/magicbell
- **Preferences:** Category × channel preferences and topic subscriptions, through the API and `UserPreferences`. https://www.magicbell.com/docs/primitive, https://www.magicbell.com/docs/channels/in_app
- **Digest:** No digest or batching feature found in the docs. Workflows offer broadcast, wait and pause commands. https://www.magicbell.com/workflows (not verified as absent)
- **Pricing:** see the pricing table. Deliveries are counted per channel: 100 in-app plus 50 email equals 150. https://www.magicbell.com/pricing
- **Lock-in:** SaaS. A MagicBell blog table marks MagicBell as not self-hosted. SDK repos are mostly MIT; `magicbell-js` shows NOASSERTION on GitHub. https://github.com/magicbell
- **Residency:** Not verified. The Trust Centre claims GDPR compliance but names no region. https://www.magicbell.com/security
- **Changelog:** Weekly releases are posted, with the latest on 2026-11-26. No deprecations were visible from titles alone. https://github.com/orgs/magicbell/discussions/categories/changelog

## Web push and iOS/iPadOS PWAs

- **iOS/iPadOS 16.4** (WebKit blog, 2023-02-16):
  - Web Push works for **Home Screen web apps** only. The manifest `display` must be `standalone` or `fullscreen`.
  - Permission must be requested "in response to direct user interaction".
  - It uses the standard Push API, Notifications API and Service Workers, the same as Safari 16.1 on macOS.
  - No Apple Developer Program membership is needed. Allow `*.push.apple.com` if you restrict endpoints.
  - The Badging API is available.
  - Third-party browsers can offer Add to Home Screen, subject to entitlement conditions.
  - https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/
- **Declarative Web Push** (WebKit blog, 2025-03-27):
  - Subscriptions go through `window.pushManager` with no service worker required.
  - The payload is JSON with `"web_push": 8030`, `notification.title` (required) and `navigate` (required), plus optional `body`, `app_badge` and other fields.
  - Optional service-worker JS can mutate the notification, and the declarative content is the fallback.
  - It is backwards-compatible: older browsers process the same payload through JS if the service worker handles it.
  - WebKit proposed it to standards bodies (Notifications API PR #213, Push API PRs #385 and #393). The post does not say whether they were merged, and no other browser's support is confirmed.
  - https://webkit.org/blog/16535/meet-declarative-web-push/
- **Availability:** "Declarative Web Push is now available on iOS and iPadOS 18.4 for web apps added to the Home Screen." https://webkit.org/blog/16574/webkit-features-in-safari-18-4/
  - macOS followed in Safari 18.5. https://webkit.org/blog/16923/webkit-features-in-safari-18-5/
- **Vendor routes:**
  - Knock, Courier and Novu route web push through FCM or other third parties. Whether FCM's web SDK works inside an iOS Home Screen web app was **not verified** from a primary source.
  - MagicBell and the in-house `web-push` path send directly to the browser's push service (including `*.push.apple.com`) with your VAPID keys.
- **Not verified:** No WebKit or Apple source was consulted on any EU-specific (DMA) treatment of Home Screen web apps.

## Pricing (all checked 2026-12-01)

| Option | Free tier | First paid tier | Unit and overage | Source |
|---|---|---|---|---|
| In-house (Postmark) | 100 emails/mo, no overage | Basic $15/mo for 10k emails | $1.80/1k (Basic), $1.30 (Pro), $1.20 (Platform) | https://postmarkapp.com/pricing |
| Knock | 10,000 messages/mo; no hard cap, Knock contacts you | Starter **$250/mo** with 50,000 messages | $0.005/message; one message = one user × one channel; branding removal from Starter | https://knock.app/pricing |
| Novu | 10,000 workflow runs/mo; 24h activity-feed retention; 5 workflows; 3 team members; US/EU residency | Pro **from $30/mo** with 30,000+ runs; 7-day retention; branding removed | $1.20 per 1k runs (Pro/Team); Team from $250/mo | https://novu.co/pricing |
| Courier | 10,000 sends/mo (Developer) | Business, pay-as-you-go, **$0.005/send** for every send including the first 10k (50k ≈ $250/mo) | Per send; multi-channel to one person = 1 send; EU residency in Business | https://www.courier.com/pricing, https://www.courier.com/docs/guides/keep-your-email-provider |
| MagicBell | 1,000 deliveries/mo (Builder), 1 project | Startup **$249/mo** with 50,000 deliveries | $0.0025 per extra delivery; counted per channel | https://www.magicbell.com/pricing |

## Surprises and caveats

1. **MagicBell and Postmark:** MagicBell's email docs don't list Postmark; the providers are SES, Ping Email, Mailgun, SMTP and SendGrid. Its marketing pages say Postmark is supported. Keeping Postmark through MagicBell would mean SMTP, which is not verified.
2. **No first-party web push at Knock, Novu or Courier:** Knock states this explicitly and sends web push through FCM. Novu and Courier rely on FCM, OneSignal, Pusher Beams or Pushpad, and Courier even lists MagicBell as a push provider. MagicBell is the only vendor here with a native VAPID web push channel.
3. **iOS web push needs a Home Screen install:** Users must add Cadence to the Home Screen as a standalone PWA before it can ask for push permission, and the request must come from a user gesture. Declarative Web Push needs iOS 18.4+.
4. **Knock EU residency:** It is not live; the docs say "coming soon … by the end of 2026". As of 2026-12-01 that target date is one month away.
5. **Courier's free tier disappears on upgrade:** Moving to Business bills every send at $0.005, including the first 10k. Courier counts per send across channels, while Knock and MagicBell count per channel. At equal volume, a combined in-app plus email notification costs 1 unit at Courier and 2 at Knock or MagicBell.
6. **Novu licence is open core:** The `enterprise/` folder is under a restrictive proprietary licence that requires approval and forbids modification. The self-hosted Community edition caps team members at 1 and lacks email activity tracking.
7. **Novu Free limits:** Activity-feed retention is 24h and the maximum digest window is 24h. Weekly digests need Pro (7d) or higher.
8. **Token expiry defaults differ widely:** Courier tokens never expire if `expires_in` is omitted. MagicBell's examples use 1-year tokens. Knock's `signUserToken` defaults to 1h.
9. **Knock enhanced security mode is off by default:** Without it, the public key can act as any user.
10. **`web-push` 4.0.0 (2026-11-10) is ESM-only:** The package migrated to ESM, so check the import style in Cadence's Node build. The licence is MPL-2.0, not MIT.
11. **SSE connection limit:** An in-house SSE inbox badge hits the 6-connection limit per browser per domain on HTTP/1 when users open many tabs. HTTP/2 negotiates the limit (default 100).

## Sources

- **MDN:**
  - https://developer.mozilla.org/en-US/docs/Web/API/Push_API
  - https://developer.mozilla.org/en-US/docs/Web/API/PushManager/subscribe
  - https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API
  - https://developer.mozilla.org/en-US/docs/Web/API/Notification/requestPermission_static
  - https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API
  - https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events
- **WebKit:**
  - https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/
  - https://webkit.org/blog/16535/meet-declarative-web-push/
  - https://webkit.org/blog/16574/webkit-features-in-safari-18-4/
  - https://webkit.org/blog/16923/webkit-features-in-safari-18-5/
- **IETF:**
  - https://www.rfc-editor.org/rfc/rfc8030
  - https://www.rfc-editor.org/rfc/rfc8291
  - https://www.rfc-editor.org/rfc/rfc8292
- **web-push:**
  - https://github.com/web-push-libs/web-push
  - https://github.com/web-push-libs/web-push/releases/tag/v4.0.0
  - https://registry.npmjs.org/web-push/latest
- **Postmark:**
  - https://postmarkapp.com/pricing
- **Knock:**
  - https://knock.app/pricing
  - https://docs.knock.app/manage-your-account/knock-plans
  - https://docs.knock.app/integrations/email/postmark
  - https://docs.knock.app/in-app-ui/security-and-authentication
  - https://docs.knock.app/in-app-ui/react/overview
  - https://docs.knock.app/in-app-ui/react/feed
  - https://docs.knock.app/in-app-ui/react/sdk/reference
  - https://docs.knock.app/llms-full.txt
  - https://docs.knock.app/integrations/push/overview
  - https://docs.knock.app/tutorials/sending-web-push-notifications-with-fcm
  - https://docs.knock.app/concepts/preferences
  - https://docs.knock.app/designing-workflows/batch-function
  - https://docs.knock.app/integrations/extensions/data-sync
  - https://github.com/knocklabs/javascript
  - https://github.com/knocklabs/knock-node
- **Novu:**
  - https://novu.co/pricing
  - https://docs.novu.co/platform/inbox/overview
  - https://docs.novu.co/platform/inbox/react/get-started
  - https://docs.novu.co/platform/inbox/prepare-for-production
  - https://docs.novu.co/.mintlify/skills/inbox-integration/references/headless-inbox-examples
  - https://docs.novu.co/platform/integrations/email/postmark
  - https://docs.novu.co/platform/integrations/push
  - https://docs.novu.co/platform/concepts/preferences
  - https://docs.novu.co/platform/workflow/add-and-configure-steps/configure-action-steps/digest
  - https://docs.novu.co/community/self-hosting-novu/overview
  - https://docs.novu.co/community/self-hosted-and-novu-cloud
  - https://github.com/novuhq/novu/blob/next/LICENSE-ENTERPRISE
  - https://github.com/novuhq/novu/blob/next/LICENSE-MIT
  - https://github.com/novuhq/novu/blob/next/README.md
- **Courier:**
  - https://www.courier.com/pricing
  - https://www.courier.com/docs/in-app/add-an-inbox
  - https://www.courier.com/docs/in-app/authenticate-users.md
  - https://www.courier.com/docs/guides/add-an-inbox-to-nextjs.md
  - https://www.courier.com/docs/sdk-libraries/courier-react-v8-migration-guide
  - https://www.courier.com/docs/external-integrations/email/postmark
  - https://www.courier.com/docs/integrations/push/overview.md
  - https://www.courier.com/docs/integrations/push/firebase-fcm.md
  - https://www.courier.com/docs/integrations/push/pusher-beams.md
  - https://www.courier.com/docs/platform/preferences/embedding-preferences
  - https://www.courier.com/docs/platform/preferences/preferences-overview
  - https://www.courier.com/docs/guides/send-a-daily-digest.md
  - https://www.courier.com/docs/guides/keep-your-email-provider
  - https://github.com/trycourier/courier-web
  - https://github.com/trycourier/courier-node
- **MagicBell:**
  - https://www.magicbell.com/pricing
  - https://www.magicbell.com/docs
  - https://www.magicbell.com/docs/channels/email
  - https://www.magicbell.com/email
  - https://www.magicbell.com/docs/channels/web_push
  - https://www.magicbell.com/web-push
  - https://www.magicbell.com/docs/libraries/magicbell-react
  - https://www.magicbell.com/docs/libraries/magicbell-js
  - https://www.magicbell.com/docs/api/authentication/user
  - https://www.magicbell.com/docs/channels/in_app
  - https://www.magicbell.com/docs/primitive
  - https://www.magicbell.com/workflows
  - https://www.magicbell.com/security
  - https://github.com/magicbell
  - https://github.com/orgs/magicbell/discussions/categories/changelog
