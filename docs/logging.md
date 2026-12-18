# Logging

The SDK is silent by default (`logLevel: .off`). Set a level to receive structured, sanitized records.

## Configure

```swift
OnramperConfiguration(apiKey: …, clientId: …, logLevel: .info)            // → os.Logger (subsystem com.onramper.sdk)

OnramperConfiguration(…, logLevel: .debug, logHandler: { record in        // your sink REPLACES os.Logger…
    OnramperLog.systemHandler(record)                                     // …compose to keep Xcode/Console output
    myFileStore.append(record)
})
```

| Level | Emits |
|---|---|
| `.off` | nothing (default) |
| `.error` | failures visible to the user or unrecoverable |
| `.info` | one line per milestone (~30–50 per checkout) |
| `.debug` | request starts, bridge traffic, MoonPay JS errors and unhandled rejections |

`ProviderEvents` records (`provider.event`, `.info`) are emitted when `logLevel` is `.info` or `.debug`; `isEventConsoleLoggingEnabled: true` also emits them when `logLevel` is lower (`.error` or `.off`).

## Record

| Field | Meaning |
|---|---|
| `timestamp` | captured at the call site |
| `level` | `.error` / `.info` / `.debug` |
| `category` | see catalogue |
| `event` | stable name, see catalogue |
| `context` | sanitized `String` values; keys are stable |
| `message` | `"<event> k=v …"` (sorted keys), single line |

**Writing your own records (wrappers):** `OnramperLogRecord(timestamp:level:category:event:context:)` is public so wrappers (e.g. a cross-platform bridge) can build or re-create records. Values you put in a record yourself are **not** sanitized — only records emitted by the SDK are.

**Handler contract:** called synchronously on whatever thread emits the record — the main thread, SDK actors and background queues — so it must be fast, thread-safe, and must not call into the SDK. Wrappers that need a specific thread (e.g. Flutter platform channels or React Native event emitters, which require the main thread) must hop themselves, e.g. `DispatchQueue.main.async { … }`.

**Level rule for `ProviderEvents`:** `provider.event` records use level `max(logLevel, isEventConsoleLoggingEnabled ? .info : .off)` — they appear whenever `logLevel` is `.info` or `.debug`, and the console flag forces them on at `.info` even when `logLevel` is `.error` or `.off`. All other categories follow `logLevel` only.

## Privacy

SDK call sites omit request/response bodies, tokens, DPoP proofs, attestation objects, App Attest key IDs, the partner API key, SDK session ID, bridge channel IDs, prefill values, customer identity fields, card data, page titles and DOM content. URLs are reduced to host; HTTP paths are route templates; wallets are masked (`0x12ab…9f3c`); native errors are summarized (`quoteUnavailable/40401`, `NSURLErrorDomain/-1001`, `attestationFailed:bad challenge encoding`; ≤120 characters). Payload summaries join the case name and its root cause with `:` (`initializationFailed:NSURLErrorDomain/-1009`) so the case name can never be swallowed by the token-redaction rule below; short numeric codes keep `/` (`quoteUnavailable/40401`). A backstop sanitizer redacts recognizable URLs, emails, international phone numbers, Luhn-valid card numbers and token-like strings, escapes control characters, line/paragraph separators and bidi controls, and caps values at 300 characters plus a truncation marker.

**Provider messages use best-effort redaction, not a guarantee that logs contain no personal data.** MoonPay protocol `error.payload.message`, nested `errors[].message`, failed Check/Connect `reason`, and transaction `failureReason` are retained to diagnose failures from remote testers. Only these selected protocol fields and codes are logged, never the full envelope or additional validation values. Protocol messages are sanitized before truncation (300 characters plus a marker); codes are capped at 64 characters plus a marker. Names, addresses, dates of birth and short secrets may survive if MoonPay includes them in free text. Treat exported logs as potentially sensitive.

At `.debug`, the SDK also forwards main-frame `console.error` and unhandled promise rejection text through the same best-effort sanitizer. It does not hook `console.log` or `console.warn`, or collect page titles or DOM content. The JavaScript forwarder caps messages at 1,000 characters before passing them to native sanitization and the final 300-character cap. These arbitrary JS messages can contain personal data or secrets that pattern matching does not recognize, including partial values cut by the transport cap. Use `.info` or `.error` when JS diagnostics are unnecessary.

Protocol errors are logged at `.error` with a native-owned `frame` label (`check`, `connect`, `applePay`, or `challenge`). Up to 10 nested validation entries are emitted separately, preserving each code/message pair; the parent record reports the total and omitted entry counts. Check/Connect failure reasons accompany their `.info` completion records. Payment failure reasons are available at `.error`. Messages are diagnostic only: they do not replace the SDK's curated user-facing copy or change recovery decisions.

## Errors

`OnramperError` exposes three strings with different audiences: `userMessage` is plain, non-technical
copy safe to show end users (never a URL, token or error domain — English only); `errorDescription` is
diagnostic text for logs and debugging, sanitized but not meant for an end user; `supportCode` is the
sanitized, stable code to both show and log (e.g. `initializationFailed:NSURLErrorDomain/-1009`) — it's
the same value the SDK logs as `error=`, so a user-reported code maps directly to a log record.
`paymentFailed` and `providerFailed` join their cause with `:` the same way
(`paymentFailed:NSURLErrorDomain/-1009`), since a webview navigation failure can reach them as a
diagnostic summary rather than provider-curated copy; `userMessage` still classifies those cases and
never shows the raw summary.

## Writing records to a file (recipe)

Each line has the format `"<ISO8601 timestamp> <LEVEL> <category> <message>"`, e.g. `2026-10-01T18:02:11Z INFO HTTP request.finished durationMs=184 method=POST route=v1/checkout/intent status=200`.

```swift
final class DailyLogFile: @unchecked Sendable {
    nonisolated(unsafe) private static let formatter = ISO8601DateFormatter() // only touched on `queue`
    private let queue = DispatchQueue(label: "app.sdk-log-file")
    private let directory: URL
    init(directory: URL) { self.directory = directory }

    /// One line per record: "<ISO8601 timestamp> <LEVEL> <category> <message>\n".
    func append(_ r: OnramperLogRecord) {
        queue.async {
            let timestamp = Self.formatter.string(from: r.timestamp)
            let line = "\(timestamp) \(String(describing: r.level).uppercased()) \(r.category) \(r.message)\n"
            let url = self.directory.appendingPathComponent("onramper-sdk-\(timestamp.prefix(10)).log")
            do {
                if let handle = try? FileHandle(forWritingTo: url) {
                    defer { try? handle.close() }
                    try handle.seekToEnd()
                    try handle.write(contentsOf: Data(line.utf8))
                } else {
                    try Data(line.utf8).write(to: url)
                }
            } catch {
                // Write failures (disk full, sandbox revoked) are dropped silently — never log from here
            }
        }
    }
}
```

Write failures (disk full, sandbox revoked) are dropped silently — never call the SDK or log from inside the handler.

Keep 7 days and cap total size; share files with `UIActivityViewController`.

## Catalogue

### `Client`
| Event | Level | Context |
|---|---|---|
| `client.configured` | info | `env`, `logLevel`, `sdkVersion`, `handler`, `eventLogging`, `eventConsole`, `wrapper` (only when the SDK runs inside Onramper's React Native or Flutter package, e.g. `rn-1.6.0-1`), `verbose` (verbose builds only; always `true`) |
| `wrapper.rejected` | error | `kind` (`rn` / `flutter`), `length` — Onramper's React Native or Flutter package reported a version the SDK can't read. Checkouts are unaffected; report it to Onramper |
| `wrapper.versionMismatch` | error | `wrapper`, `sdkVersion` — Onramper's React Native or Flutter package was built for a different SDK version. Checkouts are unaffected; update the package |

### `State`
| Event | Level | Context |
|---|---|---|
| `state.changed` | info · error (to=failed) | `from`, `to`, `error` (to=failed only) |

### `SecurityBootstrap`
| Event | Level | Context |
|---|---|---|
| `bootstrap.started` | info | `attestSupported` |
| `bootstrap.step` | debug (dpopKey, challenge, proof, save) · info (attest, exchange, skipped) · error (failed) | `step` (dpopKey/challenge/attest/proof/exchange/save), `outcome` (ok/skipped/failed), `durationMs`, `reason`, `error`, `tier`, `expiresIn` |
| `bootstrap.finished` | info | `tier`, `durationMs` |
| `bootstrap.failed` | error | `step`, `error`, `durationMs` |

### `HTTP`
| Event | Level | Context |
|---|---|---|
| `request.started` | debug | `method`, `route` |
| `request.finished` | info | `method`, `route`, `status`, `durationMs` |
| `request.failed` | error (info for `errorCode` 40410, an expected answer, and for a cancelled request) | `method`, `route`, `status`, `errorCode`, `error`, `durationMs` |
| `tls.rejected` | error | `host` |

### `Checkout`
| Event | Level | Context |
|---|---|---|
| `intent.started` | debug | `source`, `destination`, `amount`, `country` |
| `intent.created` | info | `checkoutId`, `ramp`, `quoteId`, `requirements` |
| `intent.failed` | error | `error` |
| `finalize.started` | debug | `checkoutId`, `ramp` |
| `finalize.finished` | info | `checkoutId`, `transactionId`, `paymentType`, `renderType`, `host`, `hasProviderBootstrap`. A native (Stripe v2) finalize logs `checkoutId`, `transactionId` (when the backend recorded one) and `ramp` |
| `finalize.failed` | error | `checkoutId`, `error` |
| `requirement.satisfied` | info | `type` |
| `checkout.cancelled` | info | `checkoutId`, `stage` |

### `OIDC`
| Event | Level | Context |
|---|---|---|
| `oidc.started` | info | `requirements` |
| `oidc.finished` | info | `durationMs` |
| `oidc.cancelled` | info | — |
| `oidc.codeExchanged` | info | — |
| `oidc.codeExchangeFailed` | error | `error` |
| `oidc.tokenRefreshed` | info | — |
| `oidc.tokenRefreshFailed` | error | `error`, `action` |
| `oidc.revealed` | info | `reason` (why the login sheet became visible; `noLoginToken` for the normal sign-in) |
| `oidc.callbackError` | info | `revealed` (whether the login sheet was visible) — the callback carried `?error=…`, and the flow ends like a cancel |

### `Prefill`
| Event | Level | Context |
|---|---|---|
| `prefill.skipped` | info | — |
| `prefill.cancelled` | info | — |
| `prefill.failed` | error | `reason` (encoding/transport/invalidResponse/rejected/malformedBody/blankToken), `status`, `code`, `error` |
| `prefill.minted` | info | `email`, `firstName`, `lastName`, `phoneNumber` (each `present`/`absent`) |

### `MoonPayFrames`
| Event | Level | Context |
|---|---|---|
| `frame.started` | info | `host` |
| `frame.stateChanged` | info | `from`, `to` |
| `frame.event` | debug | `event`, `state` |
| `frame.load` | debug | `frame`, `host`, `initial` |
| `frame.loaded` | info | `frame`, `host` |
| `frame.loadFailed` | error | `frame`, `host`, `error` |
| `frame.completed` | info | `frame`, `status`, `message` (failed Connect reason, if supplied) |
| `frame.failed` | error | `reason` (diagnostic code, ≤64 chars), `code` |
| `check.completed` | info / debug | `status`, `guestCheckoutPresent`, `guestCheckoutValid`, `mismatch`, `message` (failed Check reason, if supplied) / `payloadKeys` |
| `check.routed` | info | `path` (active/guest/connect), `reason` (connect path only: identity_mismatch/guest_checkout_unavailable) |
| `credentials.decoded` | debug | — |
| `credentials.failed` | error | `reason` (undecodable/invalidPayload/decryptFailed), `error` |
| `signature.started` | debug | — |
| `signature.quoteRefreshed` | debug | `contextKeys` |
| `signature.fetched` | info | `durationMs` |
| `signature.failed` | error | `reason`, `error` |
| `applePay.buttonPressed` | info | — (intent to buy, not authorization or completion; also fires after an SDK auto-tap) |
| `applePay.autoTap` | info | `result` (`clicked`/`notFound`/`jsError`, then `presented` once the native sheet resigns the app, or `unconfirmed` → falls back to the visible button), `error` (`jsError` only). On `ready` only when the quote has no disclosures; always after `challenge.resolved` |
| `applePay.quoteExpired` | info / error | `outcome` (`refreshed` → new quote sent via `setQuote`, button shown / `sessionExpired` / `failed`), `error` (`failed` only) |
| `challenge.resolved` | info | — (resumable challenge verified the customer; the SDK closes it and auto-taps Apple Pay again) |
| `applePay.completed` | info / debug | `status` (from transaction when present), `hasTransaction`, `transactionId` (MoonPay ID, if supplied) / `payloadKeys` |
| `payment.failed` | error | `fields`, `failureCode`, `transactionId` (MoonPay ID, if supplied), `message` (failureReason, if supplied) |
| `payment.failureReason` | debug | `reason` (sanitized, ≤300 chars) |

### `MoonPayFrames.Bridge`
| Event | Level | Context |
|---|---|---|
| `bridge.attached` | debug | `frame`, `console` |
| `bridge.terminated` | debug | — |
| `message.sent` | debug | `kind` |
| `message.received` | debug | `handler`, `bodyType`, `chars`, `keyCount` |
| `message.dropped` | debug · info (invalidEnvelope) | `reason`, `bodyType` |
| `message.dispatched` | debug | `event`, `frame` |
| `send.failed` | error | `kind`, `reason`, `error` |
| `handshake.acknowledged` | info | `frame` |
| `frame.error` | error | `frame`, `code`, `message` (if supplied), `validationErrorCount`, `validationErrorsOmitted` |
| `frame.validationError` | error | `frame`, `parentCode`, `index` (zero-based), `code`, `message` (if supplied) |

### `MoonPayFrames.JS`
| Event | Level | Context |
|---|---|---|
| `console.error` | debug | `frame`, `level` (error/unhandledRejection/other), `message` (best-effort sanitized, ≤300 chars plus a marker) — main frame only |
| `console.dropped` | debug | `reason` |

### `ProviderEvents`
| Event | Level | Context |
|---|---|---|
| `provider.event` | info (when `logLevel` ≥ `.info` or `isEventConsoleLoggingEnabled`) | `name`, `providerEventName`, plus per case: `state`, `checkoutId`, `transactionId` (`checkoutFinalized` only), `requirements`, `type`, `paymentType`, `renderType`, `host`, `error`, `reason` |

### `EventLogger`
| Event | Level | Context |
|---|---|---|
| `logEvent.failed` | error | `event`, `error` |

### `Coinbase`
| Event | Level | Context |
|---|---|---|
| `frame.load` | debug | `host` |
| `frame.loaded` | info | `host` |
| `frame.loadFailed` | error | `host`, `error` |
| `message.received` | debug | `event` (incl. ignored/unknown provider events, e.g. `onramp_api.load_pending`, `default`) |
| `message.dropped` | debug | `reason` (`noEventName`) |
| `applePay.autoTap` | info | `result` (`clicked`/`notFound`/`jsError`), `error` (`jsError` only) |

### `Paybis`
| Event | Level | Context |
|---|---|---|
| `frame.load` | debug | `host` |
| `frame.loaded` | info | `host` |
| `frame.loadFailed` | error | `host`, `error` |
| `message.received` | debug | `event` (incl. ignored/unknown provider events, e.g. `opened`, `showLoader`, `hideLoader`, `start-new-transaction`, `payment-redirect`, `default`) |
| `message.dropped` | debug | `reason` (`notWidgetEvent`) |

### `CheckoutV2`
Experimental v2 checkout routes (`/headless/v2/checkout/*`). The SDK's normal checkout flow runs `intent` and `finalize` over them when the caller selects `onlyOnramps: ["stripe"]` and the app enabled the `OnramperStripe` module; the module's native payment session runs the remaining steps. Route templates, HTTP statuses, backend codes and step names only: v2 request and response bodies carry payment tokens and contact details and are never logged, and the concrete checkout id never appears in a route.

| Event | Level | Context |
|---|---|---|
| `route.finished` | info | `route` (template, e.g. `v2/checkout/{id}/status`), `status` |
| `route.failed` | error | `route`, `status` (when a response arrived), `errorCode` (backend code, or `transport`/`noHTTPResponse`/`none`), `error` (transport failures only) |
| `step.started` | info | `step` (e.g. `intent`, `finalize`, `prepareApplePay`, `createCoordinator`, `reuseAuth`, `collectApplePay`, `lookupLinkAccount`, `registerLinkUser`, `startAuth`, `authorize`, `completeAuth`, `submitL0`, `registerWallet`, `createPaymentToken`, `recollectApplePay` (only after a KYC region change, see `kycRegionChanged` below), `preparePayment`, `performCheckout`, `completed`. Sequences: after an accepted Link reuse (`link.session` `outcome=reused`): `prepareApplePay`, `reuseAuth`, `collectApplePay`, then `submitL0` onwards; for a returning Link user who signs in before Apple Pay (`link.order` `order=signInFirst`): `prepareApplePay`, `createCoordinator` (unless the held one was kept), `reuseAuth` (only when a sign-in was held but not reused), `lookupLinkAccount`, `startAuth`, `authorize`, `completeAuth`, `collectApplePay`, then `submitL0` onwards), `status`, `nextAction` (backend values, when known) |
| `step.recovered` | info | `step`, `reason` (e.g. `linkAccountAlreadyExists`, `returningUser`, `resolvingByStatus` (a `performCheckout` error settled by polling status), `applePayCancelled` (the customer closed the Apple Pay sheet the SDK opened automatically (step `collectApplePay`) or re-opened after a KYC region change (step `recollectApplePay`); the checkout ends quietly as a cancel), `linkCancelled` (step `authorize`: the customer closed or denied Link's sign-in before Apple Pay; the checkout ends quietly as a cancel and Apple Pay is never shown), `kycRegionChanged` (step `createPaymentToken`: Stripe's `payment_method_kyc_region_changed`, the Apple Pay payment method was collected before authentication for a different KYC region than the customer's; Apple Pay is collected once more on the same coordinator (step `recollectApplePay`, without the phone field) and the token retried once; a failing retry, or a re-opened sheet that never appeared (`CheckoutFailure.applePayUnavailable`), is a normal `step.failed`), `autoApplePayNotShown` / `autoApplePayNotStarted` (the automatic Apple Pay open did not appear / never started; the compact sheet shows the Apple Pay button instead), `paymentInFlight` (step `dismiss`: the sheet was closed after the payment call, so the session keeps running), `link_reuse_unavailable` (step `reuseAuth`: the backend's reason for not reusing the Link sign-in; any other answer that is not a stop or an acceptance logs `notReused`), `reuseAuthFailed` (step `reuseAuth`: the call failed, for example an older backend rejecting the action; with `error`); both continue with the Link sign-in order (`link.order`)), `error`, `providerCode`, `providerRequestId` (Stripe's stable error code and request id, when supplied), `providerMessage` (Stripe's developer message, sanitized; for plain API errors also `type=`, `param=` and `http=`) |
| `step.failed` | error | `step`, `error`, `reason` (backend stop reason, when it stopped the checkout), `providerCode`, `providerRequestId`, `providerMessage` |
| `link.session` | info | `outcome`: `reused` (the backend accepted the Link sign-in kept from an earlier checkout in this app process through `reuse_auth`: no Link screen and no `link.order`, or the checkout ends at once when the backend stopped it), `unavailable` (a sign-in was kept but the backend answered `link_reuse_unavailable`, rejected the action (older backend) or the call failed: the Link sign-in order follows, see `link.order`), `notHeld` (nothing kept for this Stripe key and email: the Link sign-in order follows). Once per Stripe checkout that gets past `prepareApplePay`, always before `link.order`. Codes only: never the crypto customer id or the email |
| `link.order` | info | At most once per Stripe checkout, when the session decides which comes first; only after `link.session` `outcome=unavailable` or `notHeld` (never after an accepted reuse: Link is already done). `order` (`signInFirst`: Link sign-in, then Apple Pay; `applePayFirst`: Apple Pay, then Link, the original order), `setting` (the order followed: the app's override if set, else the finalize response's `providerContext.linkSignIn`: `before_payment`, `after_payment`, or `none` from a backend without the setting), `source` (`partner`: the backend setting; `override`: `StripeCheckout.linkSignInOverride`, demo and QA builds), `reason` (`returningLinkUser` / `newLinkUser` (`before_payment`, after the Link lookup; a new user registers after Apple Pay because registering needs its name and phone), `notRequested` (the setting is not `before_payment`), `noPresenter` (`before_payment`, but the view gave no controller to present Link from within 5 s, so the original order runs)) |
