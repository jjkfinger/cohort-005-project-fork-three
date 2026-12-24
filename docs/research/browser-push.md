# What does browser push take?

Research for [issue #4](https://github.com/jjkfinger/cohort-005-project-fork-three/issues/4). Every source was read live on 2026-12-24. Claims link to the source that owns them. Lines marked **Inference** are conclusions drawn for Cadence, and gaps are listed under [Unconfirmed](#unconfirmed).

## Short answer

- **It works with the Cadence tab closed, and sending is free.** It needs a service worker, a key pair, stored subscriptions, a permission flow and sign-out cleanup.
- **Reach is uneven.** Android and desktop browsers need only a permission. On iPhone and iPad, people must first add Cadence to the Home Screen, open it from there, and then allow notifications. On desktop, Chrome must still be running.
- **Free hosted options exist.** MagicBell, SuprSend and OneSignal support standard browser push themselves. Knock and Novu pass it on to Firebase or OneSignal. Free-plan gaps elsewhere matter more than push support: SuprSend's free plan has no preferences, for example.
- **Suggested position:** leave push out of the first version, but choose a service that can add it for free. In-app plus email covers the same events without the reach and shared-computer problems. Issue #9 decides.

## The moving parts

| Part | What it does | Fit with Cadence |
| --- | --- | --- |
| Service worker | A push message [starts the worker if it is not running](https://www.w3.org/TR/push-api/#push-message), which then shows the notification. | A plain `public/sw.js`. Vite [serves `public/` at `/` without renaming files](https://vite.dev/guide/assets#the-public-directory), and [`react-router-serve` 8.3.0](https://github.com/remix-run/react-router/blob/react-router%408.3.0/packages/react-router-serve/cli.ts#L202-L208) serves the built copy. At the root, its [default scope](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerContainer/register) covers the whole site. |
| HTTPS | Push is [limited to secure contexts](https://www.w3.org/TR/push-api/#pushmanager-interface). | `localhost` [is accepted](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerContainer/register) for service workers in development. |
| VAPID key pair | [Identifies the sender](https://www.rfc-editor.org/rfc/rfc8292.html) and ties each subscription to it. | One public and one private key. Replacing them means [recreating the subscriptions](https://www.rfc-editor.org/rfc/rfc8292.html), so treat them as long-lived secrets. |
| Subscription | An [endpoint URL plus two keys](https://www.w3.org/TR/push-api/#pushsubscription-interface), created for one browser on one device. | Many rows per user: a SQLite table if self-sent, otherwise held by the service. |
| Saving it | The browser posts the subscription to the server. | A [resource route](https://reactrouter.com/how-to/resource-routes) with an `action`, like the existing `api.*` routes. |
| Sending | An encrypted HTTP POST per subscription. | The [`web-push`](https://github.com/web-push-libs/web-push) library, or the hosted service. |

[`web-push` 4.0.0](https://github.com/web-push-libs/web-push/releases/tag/v4.0.0) was published in November 2026, its first release since [3.6.7 in January 2024](https://registry.npmjs.org/web-push). It is now an ES module, as Cadence is, and is licensed MPL-2.0.

### Subscriptions go stale

- A push service [may expire a subscription at any time](https://www.rfc-editor.org/rfc/rfc8030.html#section-7.3). `expirationTime` is [optional and can be null](https://www.w3.org/TR/push-api/#pushsubscription-interface), so it cannot be relied on for cleanup.
- The standard signals an expired subscription with [404](https://www.rfc-editor.org/rfc/rfc8030.html#section-7.3). Apple uses [410](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers) for an expired device token, and lists 404 as an invalid path. **Inference:** delete the subscription on either.
- Browsers can replace a subscription and announce it with [`pushsubscriptionchange`](https://www.w3.org/TR/push-api/#the-pushsubscriptionchange-event). [MDN's compatibility data](https://github.com/mdn/browser-compat-data/blob/main/api/ServiceWorkerGlobalScope.json) lists that event only from Chrome 138, as partial in Firefox, and as absent on iOS. **Inference:** also re-check and re-save the subscription whenever a signed-in user opens the app.
- Safari's tracking prevention [deletes data, including service workers, for sites not visited in a while](https://webkit.org/blog/16535/meet-declarative-web-push/), which breaks ordinary push there.

### Delivery is best effort

- A `201` reply means accepted, [not delivered](https://www.rfc-editor.org/rfc/rfc8030.html#section-5).
- [`TTL`](https://www.rfc-editor.org/rfc/rfc8030.html#section-5.2) sets how long an undelivered message is kept. [`Topic`](https://www.rfc-editor.org/rfc/rfc8030.html#section-5.4) makes a newer message replace an undelivered one.
- The payload that every service must accept is [4,096 bytes](https://www.rfc-editor.org/rfc/rfc8030.html#section-7.2); Apple's limit is [4 KB](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers).
- **Inference:** push cannot be the only record of a Notification. The in-app list must be.

**Declarative Web Push** lets Safari show a notification [without a service worker](https://webkit.org/blog/16535/meet-declarative-web-push/), from iOS and iPadOS 18.4. The same payload works in other browsers if a service worker handles it, so it is an addition, not a shortcut. OneSignal [does not use it](https://documentation.onesignal.com/docs/en/web-push-for-ios).

## Who it reaches

| Where | Supported | Condition |
| --- | --- | --- |
| Chrome, Edge, Firefox on desktop | [Yes](https://github.com/mdn/browser-compat-data/blob/main/api/PushManager.json) | Chrome gets nothing while it is [completely closed](https://web.dev/articles/push-notifications-faq). It may have no windows open, but must be running. |
| Android browsers | [Yes](https://github.com/mdn/browser-compat-data/blob/main/api/PushManager.json) | The system [wakes the browser](https://web.dev/articles/push-notifications-faq). Not inside apps' embedded web views. |
| Safari on Mac | [Safari 16 on macOS 13 or later](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers) | Safari [need not be running](https://webkit.org/blog/12945/meet-web-push/). |
| iPhone and iPad, any browser | [iOS and iPadOS 16.4 or later](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) | Home Screen web app only. |
| Private windows | [No](https://documentation.onesignal.com/docs/en/web-push-setup) (OneSignal's docs) | |

### iPhone and iPad

1. The person opens the Share menu and picks Add to Home Screen. [Other browsers can offer this too](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/).
2. On iOS 16.4 to 18, the site needs a web app manifest with [`display` set to `standalone` or `fullscreen`](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/). From iOS 26, [every site added opens as a web app by default](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/), unless the person turns that off.
3. They open it from the icon and [tap a button in the app](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) that asks for permission.

A normal tab [cannot ask at all](https://documentation.onesignal.com/docs/en/web-push-for-ios): the `Notification` interface [is undefined there](https://github.com/mdn/browser-compat-data/blob/main/api/Notification.json). There is [no install button](https://documentation.onesignal.com/docs/en/web-push-for-ios) a site can show, only instructions. The Home Screen app [keeps its data separately from Safari](https://documentation.onesignal.com/docs/en/web-push-for-ios); **inference:** people will have to sign in again there.

No [Apple Developer Program membership](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers) is needed. Cadence has no manifest or suitable icons today (only `favicon.svg`), so those would be new.

## Asking for permission

**Rules**

- Firefox (72 and later) and Safari [only allow the request after a user action](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API/Using_the_Notifications_API) such as a click.
- Every push must show something. Safari [revokes permission](https://developer.apple.com/documentation/usernotifications/sending-web-push-notifications-in-web-apps-and-browsers) from sites that send invisible pushes.

**Best practice**, from [web.dev](https://web.dev/articles/push-notifications-permissions-ux): ask when the benefit is obvious, never on arrival; show your own explanation first and open the browser prompt only after a yes; give people an easy way to turn it off.

**After a refusal**

- After Block, the site [cannot ask again](https://web.dev/articles/push-notifications-permissions-ux). The person has to change it in browser settings. On an iPhone they must [remove the icon and add the site again](https://documentation.onesignal.com/docs/en/web-push-for-ios).
- Closing the prompt is not a refusal, but Chrome [blocks requests for 7 days after 3 dismissals or 4 ignored prompts](https://chromium.googlesource.com/chromium/src/+/main/components/permissions/permission_decision_auto_blocker.cc). With its quieter prompt the limits are 1 and 2.
- Chrome shows the quieter prompt to [people who often refuse, and on sites with low acceptance](https://blog.chromium.org/2020/01/introducing-quieter-permission-ui-for.html).

**Permission can be lost later.** Chrome [removes it from sites with very low engagement and many notifications](https://blog.google/chromium/automatic-notification-permission/), except installed web apps. Its [push rate limit](https://developer.chrome.com/blog/web-push-rate-limits) for disruptive sites is never below 1,000 messages a minute, so it is unlikely to matter here.

## Cost and free services

**Sending directly.** No push-service account or payment step appears in the standards or browser docs. Chrome [needs no Firebase project](https://developer.chrome.com/blog/web-push-interop-wins) when VAPID is used, Firebase Cloud Messaging is listed as [no-cost](https://firebase.google.com/pricing), and Apple needs no paid membership. No published price or free-use guarantee was found for Mozilla's or Microsoft's push services. The real cost is owning retries, cleanup and monitoring.

**Hosted services**, for browser push on a free plan only:

| Service | Browser push | Free plan | Watch out for |
| --- | --- | --- | --- |
| MagicBell | Native. [Takes the standard subscription and your own VAPID keys](https://www.magicbell.com/docs/channels/web_push) through an API, so your own button works. | [1,000 deliveries a month, all integrations](https://www.magicbell.com/pricing) | Each channel counts as a delivery: in-app + email + push is 3. Extra deliveries are described as charged. |
| SuprSend | Native. [Provides the VAPID key and service worker script](https://docs.suprsend.com/docs/js-webpush). | [10,000 notifications a month, web push included](https://www.suprsend.com/pricing) | Preferences and batching are not in the free plan. Preferences are part of this map's definition of production grade. |
| OneSignal | Native. [Handles VAPID](https://documentation.onesignal.com/docs/en/web-push-for-ios) and supports iOS. | [Up to 10,000 web push subscribers per send](https://onesignal.com/pricing) | Whether it suits the in-app list is for the service comparison. Each [origin needs its own OneSignal app](https://documentation.onesignal.com/docs/en/web-push-setup). |
| Knock | Through [Firebase](https://docs.knock.app/integrations/push/firebase), or [OneSignal](https://docs.knock.app/integrations/push/one-signal). | [10,000 messages a month, unlimited channels](https://knock.app/pricing) | A second provider account. |
| Novu | Through [Firebase, OneSignal or Pushpad](https://docs.novu.co/platform/integrations/push), or a [signed webhook](https://docs.novu.co/platform/integrations/push/push-webhook) to your own sender. | [10,000 workflow runs a month, 5 workflows, push included](https://novu.co/pricing) | A second provider account, or your own `web-push` sender behind the webhook. |
| Courier | Via [other push providers](https://www.courier.com/docs/integrations/push/overview), including MagicBell, OneSignal and [Pusher Beams in web mode](https://www.courier.com/docs/integrations/push/pusher-beams). | [10,000 sends a month](https://www.courier.com/pricing) | No native browser push is listed, and its Firebase guide covers only mobile. |
| Pusher Beams (push only) | Native [for Chrome, Firefox, Edge and Opera](https://pusher.com/docs/beams/getting-started/web/sdk-integration/); Safari needs extra certificate setup. | [Sandbox plan, 1,000 subscribers](https://www.pusher.com/beams/pricing) | Push only, so it does not meet the map's one-provider rule alone. |
| Pushpad (push only) | Native | [None: one-month trial, then from EUR 100 a month](https://pushpad.xyz/pricing) | Ruled out. |

**The Firebase route is changing.** Its web registration tokens are [deprecated and will be removed](https://firebase.google.com/docs/cloud-messaging/web/get-started#access-registration-token) in favour of Firebase Installation IDs. The old `token` field [accepts both for now](https://firebase.google.com/docs/cloud-messaging/migrate/tokens-to-fids). Knock and Novu both document tokens, so check their migration plans before choosing that route.

## Privacy

**On screen.** iPhone web app notifications [appear on the Lock Screen, in Notification Center and on a paired Apple Watch](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/). Hiding the content is the device owner's setting on [iPhone](https://support.apple.com/en-asia/guide/iphone/change-notification-settings-iph7c3d96bab/14.0), [Android](https://support.google.com/android/answer/9079661) and [Windows](https://support.microsoft.com/en-us/windows/notifications-and-do-not-disturb-in-windows-feeca47f-0baf-5680-16f0-8801db1a8466). No web setting to force hiding was found.

**Inference:** assume a stranger can read it. "New reply in one of your courses" is safe; comment text, names, prices, coupon codes and refund reasons are not. The link opens Cadence, which checks sign-in and access again.

**In transit.** Message content is [encrypted, but the push service sees timing, frequency and size](https://www.w3.org/TR/push-api/#security-and-privacy-considerations). A hosted sender necessarily sees the text, because it does the encrypting.

**Endpoints are secrets.** MDN describes each endpoint as a [capability URL that must be kept secret](https://developer.mozilla.org/en-US/docs/Web/API/Push_API), and says saving one must be protected against forged requests. **Inference:** never log endpoints, and accept only HTTPS endpoints on known push hosts, since the server will post to whatever is saved.

### Signing out

A subscription belongs to the browser and its service worker, not to the login. Cadence's `api.logout` clears only the session cookie, so **without extra work the next person at a shared computer would keep seeing the previous person's notifications**. Sign-out must:

1. Remove this browser's subscription from the account on the server, or call the service's equivalent: OneSignal [`logout()`](https://documentation.onesignal.com/docs/en/web-sdk-reference), Pusher Beams [`clearAllState()`](https://pusher.com/docs/beams/reference/web/), SuprSend [`reset()`](https://docs.suprsend.com/docs/integrate-javascript-sdk). This is the step that matters most.
2. Call [`unsubscribe()`](https://www.w3.org/TR/push-api/#pushsubscription-interface) in the browser.
3. Close notifications still on screen, using [`getNotifications()`](https://notifications.spec.whatwg.org/#service-worker-api) and `close()`.

Also needed (**inference**):

- When someone signs in, a subscription already in that browser moves to them and never belongs to two people.
- An expired session is not a sign-out. Decide whether push continues after it.
- A "sign out everywhere" or account removal drops all of that user's subscriptions.
- The [`Clear-Site-Data`](https://www.w3.org/TR/clear-site-data/) header with `"storage"` unregisters service workers, but also clears `localStorage`, where Cadence keeps the theme.

## Build and upkeep

Relative sizes, not calendar estimates.

| Work | Self-sent | Hosted |
| --- | --- | --- |
| Service worker: show, click through, replace duplicates | Small | Small, or supplied |
| Storing subscriptions, many per user | Medium | Small |
| Sending, retries, removing dead subscriptions | Medium | Supplied |
| Permission flow: explain, ask, blocked, unsupported, turn off | Medium | Medium |
| iPhone: manifest, icons, instructions, Home Screen detection | Medium | Medium |
| Sign-out and account switching | Medium | Small to medium |
| Testing on real browsers and phones | Medium | Medium |

A hosted service removes the sending work, not the permission, iPhone, privacy and testing work. Upkeep is mostly following browser rule changes (iOS 26, Chrome's revocation and Firebase's deprecation are all recent), keeping the keys safe, and watching failure rates.

## The case for and against a first version

**For**

- It is the only one of the three channels that can interrupt someone on their device without email, for example an Instructor with a new question or a Platform Admin with a Refund Request.
- It costs nothing to send, and several services include it for free.
- Adding the service worker, sign-out handling and preferences together is easier than retrofitting them.

**Against**

- iPhone and iPad users are reached only if they add Cadence to the Home Screen, and probably sign in again.
- It never guarantees delivery, so in-app and email are needed anyway. Push adds speed, not coverage.
- Nothing on the map is known to be urgent enough to need that speed.
- A badly timed prompt can lose permission for good. Launching without push keeps that one chance.
- It adds a shared-computer leak that in-app does not have, on top of real authentication, which is already a launch blocker.
- On a per-channel allowance such as MagicBell's, it uses up the free tier faster.

**On balance**, the case against is stronger for a first version. If push is included, limit it to opt-in from settings, generic wording and a few events aimed at Instructors and Platform Admins, and treat iPhone as best effort.

## Unconfirmed

- What share of Cadence's users are on iPhone or iPad. There is no data in the repo, and it largely decides push's value.
- Whether Firefox on desktop delivers while fully closed. Mozilla's page gave no usable text.
- Whether macOS Safari releases after 15.5 changed the declarative push behaviour described above. WebKit's post covers the beta.
- Published prices or limits for Mozilla's and Microsoft's push services.
- Whether Courier's Firebase integration works for browsers. Its docs do not say.
- Whether Knock and Novu have a plan for Firebase's token removal, or accept Installation IDs.
- Whether MagicBell's free plan stops or bills at 1,000 deliveries. The pricing page describes extra charges without saying how that applies to the free plan.
- That SuprSend's `reset()` stops pushes to that browser. Its docs say only that it removes user data from the SDK instance.
- The default Lock Screen preview setting on each system.
- Nothing was tested on a device, and no vendor account was opened.

## Questions this raises

1. Which Notifications, if any, are urgent enough that in-app and email are too slow?
2. What share of users are on iPhone or iPad, and would they add Cadence to the Home Screen?
3. If email carries comment excerpts, is it acceptable for push to be deliberately vaguer?
4. Should push stop when a session expires, or only on sign-out?
5. Is "can add standard browser push for free later" a requirement or only a tie-breaker when choosing the service?
6. Does a second provider account, such as Firebase behind Knock or Novu, still satisfy "email and push available from the same provider"?
