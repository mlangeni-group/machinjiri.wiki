# USSD Transport Component

A production-grade, provider-agnostic USSD (Unstructured Supplementary Service Data) transport layer for PHP applications. This component handles the complete lifecycle of USSD sessions: parsing provider callbacks, managing session state, building menus, formatting responses, and securing inbound webhooks.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Installation](#installation)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Core Concepts](#core-concepts)
  - [Requests](#requests)
  - [Responses](#responses)
  - [Sessions](#sessions)
  - [Screen Builder](#screen-builder)
  - [Transports](#transports)
- [Session Management](#session-management)
- [Security](#security)
- [Error Handling](#error-handling)
- [Extending the Component](#extending-the-component)
- [API Reference](#api-reference)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

---

## Overview

The USSD Transport Component provides a clean, consistent abstraction over multiple USSD gateway providers (Africa's Talking, Airtel Malawi, TNM Malawi) while handling the tricky parts of USSD:

- **Cumulative input parsing** — providers send the full input history separated by delimiters (`*`), not just the latest keypress.
- **Stateless HTTP callbacks** — USSD runs over stateless HTTP, so session state must be persisted between requests.
- **Retry deduplication** — providers retry callbacks on timeouts; duplicate inputs must not double-charge or double-execute flows.
- **Response encoding limits** — USSD channels enforce strict byte and encoding-unit limits (GSM-7 vs UTF-8).
- **Webhook security** — inbound callbacks must be authenticated via HMAC signatures and/or IP allowlisting.

This component solves all of the above in a single, testable package.

---

## Features

| Feature | Description |
| --- | --- |
| **Multi-provider** | Pluggable transports for Africa's Talking, Airtel Malawi, and TNM Malawi; easily extensible. |
| **Cumulative input parsing** | Correctly splits `1*2*3` into `["1", "2", "3"]` with a configurable delimiter. |
| **Session persistence** | Cache-backed session store with TTL, keyed by transport + session ID + phone number. |
| **Retry deduplication** | Detects and replays cached responses for duplicate inputs (configurable). |
| **HMAC webhook auth** | Signature verification with optional timestamp tolerance to prevent replay attacks. |
| **IP allowlisting** | CIDR-aware IPv4/IPv6 allowlists for callback sources. |
| **Response validation** | Byte limits, GSM-7/UTF-8 unit limits, prefix validation. |
| **Input validation** | Byte limits, service-code allowlists, phone-number prefix enforcement. |
| **Fluent menu builder** | `ScreenBuilder` for constructing paginated, validated menus with option limits. |
| **Fail-safe error handling** | Every flow is wrapped; failures return a safe `END` message rather than a 500. |
| **Structured logging** | Optional PSR-style logger integration with timing and session-hash metadata. |

---

## Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        USSDManager (orchestrator)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────────────┐  │
│  │ parseRequest │  │    handle    │  │     formatResponse        │  │
│  └──────┬───────┘  └──────┬───────┘  └─────────────┬─────────────┘  │
└─────────┼─────────────────┼────────────────────────┼────────────────┘
          │                 │                        │
          ▼                 ▼                        ▼
   ┌────────────┐   ┌──────────────┐        ┌───────────────┐
   │ Transport  │   │SessionStore  │        │   Transport   │
   │ (parse)    │   │ (load/save)  │        │  (format)     │
   └─────┬──────┘   └──────┬───────┘        └───────┬───────┘
         │                 │                        │
         ▼                 ▼                        ▼
   ┌────────────┐   ┌──────────────┐        ┌───────────────┐
   │ Request    │   │  UssdSession │        │   Response    │
   │ +Auth      │   │  (state bag) │        │   +encoding   │
   └────────────┘   └──────────────┘        └───────────────┘
```

**Request lifecycle:**

1. Provider POSTs callback → `USSDManager::parseRequest()`
2. Transport authenticates (HMAC + IP) and maps fields → `Request`
3. `USSDManager::handle()` loads session, checks dedup cache, runs your `$flow`
4. Your flow returns a `Response` (built via `ScreenBuilder` or manually)
5. Response is formatted/validated by the transport, session saved, response returned
6. Controller sends the formatted string back to the provider


## Quick Start

### 1. Build the manager from config

```php
use Mlangeni\Machinjiri\Core\Transport\USSD\USSDManager;

$ussd = USSDManager::fromConfig([
    'default' => 'africastalking',
    'transports' => [
        'africastalking' => [
            'driver' => 'africastalking',
            'callback_auth' => [
                'secret' => $_ENV['AT_USSD_SECRET'],
                'signature_header' => 'X-Signature',
            ],
            'service_codes' => ['*384*123#'],
            'phone_prefix' => '+265',
            'max_input_bytes' => 256,
            'max_response_bytes' => 182,
            'max_response_units' => 160,
        ],
    ],
    'sessions' => [
        'ttl_seconds' => 900,
        'cache_key_prefix' => 'ussd:session:',
    ],
    'error_message' => 'Sorry, something went wrong. Please try again.',
], cacheManager: $cache, logger: $logger);
```

Or resolve from the ServiceContainer
```php
$ussd = resolve(USSDManager::class);
```

### 2. Parse and handle a callback

```php
$request = $ussd->parseRequest(
    $_POST,
    context: [
        'headers' => getallheaders(),
        'raw_body' => file_get_contents('php://input'),
        'remote_address' => $_SERVER['REMOTE_ADDR'],
    ]
);

$response = $ussd->handle($request, function ($req, $session) use ($ussd) {
    // First request: no input yet
    if ($req->getCurrentInput() === null) {
        return $ussd->screen()
            ->title('Welcome to Acme')
            ->option('1', 'Check balance')
            ->option('2', 'Buy airtime')
            ->build();
    }

    $history = $req->getInputHistory();

    // Step 1: user picked a menu item
    if (count($history) === 1) {
        return match ($history[0]) {
            '1' => $ussd->screen()
                ->title('Your balance is MWK 5,000')
                ->endSession()
                ->build(),
            '2' => $ussd->screen()
                ->title('Enter amount to buy:')
                ->continueSession()
                ->build(),
            default => $ussd->screen()
                ->title('Invalid choice')
                ->endSession()
                ->build(),
        };
    }

    // Step 2: user entered an amount
    $amount = $history[1];
    $session->put('amount', $amount);

    return $ussd->screen()
        ->title("Purchasing MWK {$amount} airtime...")
        ->endSession()
        ->build();
});

// Send formatted response back to provider
header('Content-Type: text/plain');
echo $ussd->formatResponse($response);
```

---

## Configuration

`USSDManager::fromConfig()` accepts the following structure. Every key is validated at construction time — misconfiguration throws `USSDException::configError()` immediately rather than failing at runtime.

### Top-level

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `default` | `string\|null` | `null` | Default transport name. Required unless every call specifies one. |
| `transports` | `array<string, array>` | `[]` | Map of transport name → transport config. |
| `sessions` | `array` | `[]` | Session configuration (see below). |
| `error_message` | `string` | `'Sorry, we could not process your request. Please try again later.'` | Safe `END` message returned on flow failure. |
| `callback_auth` | `array` | `[]` | Global callback auth defaults, merged into each transport's `callback_auth`. |

### Per-transport (`transports.<name>`)

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `driver` | `string` | transport name | One of `africastalking`, `airtel_malawi`, `tnm_malawi`. |
| `callback_auth` | `array` | `[]` | Merged recursively with global `callback_auth`. |
| `request_fields` | `array<string,string>` | `[]` | Maps logical fields (`sessionId`, `serviceCode`, `phoneNumber`, `text`) to payload keys. |
| `service_codes` | `string[]` | `[]` | If non-empty, the incoming `serviceCode` must be in this list. |
| `phone_prefix` | `string\|null` | `null` | If set, `phoneNumber` must start with this prefix. |
| `input_delimiter` | `string` | `'*'` | Delimiter for splitting cumulative input history. |
| `max_input_bytes` | `int\|null` | `null` | Max byte length of the raw `text` input. |
| `max_response_bytes` | `int\|null` | `null` | Max byte length of the *formatted* response (including `CON ` / `END ` prefix). |
| `max_response_units` | `int\|null` | `null` | Max encoding units (chars for UTF-8, septets for GSM-7). |
| `max_options` | `int\|null` | `null` | Max menu options enforced by `ScreenBuilder`. |
| `deduplicate_retries` | `bool` | `true` | If `true`, duplicate `serviceCode+text` inputs replay the cached response. |
| `response_continue_prefix` | `string` | `'CON'` | Prefix for "continue session" responses. Must be a single token (no whitespace). |
| `response_end_prefix` | `string` | `'END'` | Prefix for "end session" responses. Must be a single token. |
| `response_encoding` | `'utf-8'\|'gsm-7'` | `'utf-8'` | Encoding used for `max_response_units` accounting. |

### Session block (`sessions`)

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `ttl_seconds` | `int` | `900` | Session TTL in seconds. Must be ≥ 1. |
| `cache_key_prefix` | `string` | `'ussd:session:'` | Prefix for cache keys. Must be non-empty. |

### Callback auth block (`callback_auth`)

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `secret` | `string` | `''` | HMAC shared secret. Empty disables signature verification. |
| `signature_header` | `string` | `'X-USSD-Signature'` | Header carrying the signature. |
| `algorithm` | `string` | `'sha256'` | Any algorithm supported by `hash_algos()`. |
| `prefix` | `string` | `''` | Optional signature prefix (e.g. `'sha256='`). |
| `allowed_ips` | `string[]` | `[]` | CIDR ranges (`10.0.0.0/8`, `2001:db8::/32`). Empty disables IP checks. |
| `timestamp_tolerance_seconds` | `int\|null` | `null` | If set, signatures must embed a timestamp within this window. |

---

## Core Concepts

### Requests

`Request` is an immutable value object representing a parsed USSD callback.

```php
final class Request
{
    public function getSessionId(): string;
    public function getServiceCode(): string;
    public function getPhoneNumber(): string;
    public function getText(): string;

    /** @return list<string> */
    public function getInputHistory(?string $delimiter = null): array;

    public function getCurrentInput(?string $delimiter = null): ?string;
}
```

**Cumulative input semantics.** Providers send the *entire* input chain. For a user who dials `*384*123#`, presses `1`, then `5`:

| Callback | `getText()` | `getInputHistory()` | `getCurrentInput()` |
| --- | --- | --- | --- |
| Initial | `''` | `[]` | `null` |
| After `1` | `'1'` | `['1']` | `'1'` |
| After `5` | `'1*5'` | `['1', '5']` | `'5'` |

Always branch on `count($history)` — **not** on `getCurrentInput()` alone — to know which step of the flow you're at.

**`Request::fromArray()`** is the low-level factory used by transports. It validates:
- Each logical field is present, scalar, and non-empty (except `text`, which may be `''`).
- `text` does not exceed `max_input_bytes`.
- `serviceCode` is in the allowlist (if configured).
- `phoneNumber` starts with `phone_prefix` (if configured).
- `inputDelimiter` is non-empty.

### Responses

`Response` is an immutable value object with two states:

```php
Response::continueSession('Pick an option: 1. Yes  2. No'); // CON
Response::endSession('Thank you. Goodbye.');                // END
```

`Response` validates that text is non-empty. Everything else (prefixing, byte limits, encoding) happens in `AbstractUssdTransport::formatResponse()`.

### Sessions

`UssdSession` is a simple array-backed state bag passed to your flow:

```php
$session->get('key', $default);
$session->has('key');
$session->put('key', $value);   // fluent
$session->forget('key');        // fluent
$session->clear();              // fluent
$session->all(): array;
```

**Crucial behavior:** the session is **automatically cleared** when the response ends the session (`shouldContinue() === false`). You do not need to clear it manually on `END` — but you *should* `clear()` explicitly if a flow failure occurs (the manager does this for you in its catch block).

### Screen Builder

`ScreenBuilder` provides a fluent, validated menu constructor:

```php
$ussd->screen()
    ->title('Main Menu')
    ->option('1', 'Check balance')
    ->option('2', 'Buy airtime')
    ->option('0', 'Exit')
    ->continueSession()
    ->build();
```

Validation rules:
- Option keys must match `[0-9*#]+` only.
- Labels must not contain control characters (`\r`, `\n`, `\x00`–`\x1f`).
- Duplicate option keys throw.
- If `maxOptions` is set (via transport config `max_options`), exceeding it throws.
- Empty keys or labels throw.

Lines are joined with `\n`. `title()` is an alias for `line()`.

### Transports

Every transport implements `TransportInterface`:

```php
interface TransportInterface
{
    public function parseRequest(array $payload, array $context = []): Request;
    public function formatResponse(Response $response): string;
    public function getName(): string;
}
```

All bundled transports extend `AbstractUssdTransport`, which provides:
- Callback authentication via `CallbackAuthenticator`.
- Field mapping via `Request::fromArray()`.
- Prefixing and encoding validation in `formatResponse()`.

The bundled transports (`AfricasTalkingTransport`, `AirtelMalawiTransport`, `TNMMalawiTransport`) differ only by `getName()` today — they exist as extension points for provider-specific quirks (custom field names, encoding rules, prefix tokens) that you can add without touching the abstract base.

---

## Session Management

Sessions are stored via `SessionStoreInterface`:

```php
interface SessionStoreInterface
{
    public function load(string $sessionKey): array;
    public function save(string $sessionKey, array $record, int $ttlSeconds): void;
}
```

The default `CacheSessionStore` wraps a `CacheManager`:

```php
new CacheSessionStore($cacheManager, 'ussd:session:');
```

### Session key derivation

```php
$sessionKey = hash('sha256', $driver . "\0" . $sessionId . "\0" . $phoneNumber);
```

Namespacing by **driver** prevents session collision if the same `sessionId`/`phoneNumber` pair appears across two providers (rare but possible in aggregator setups). Hashing keeps cache keys bounded and avoids leaking PII into key names.

### Persisted record shape

```php
[
    'state' => [...],            // UssdSession::all(), or [] if session ended
    'last_input_hash' => '...',  // hash('sha256', serviceCode . "\0" . text)
    'last_response' => [
        'continue' => bool,
        'text' => '...',
    ],
]
```

### Retry deduplication

When `deduplicate_retries` is `true` (default), the manager compares `last_input_hash` against the current request's input hash. On a match:

- The cached `last_response` is reconstructed via `restoreResponse()`.
- It is re-validated through `formatResponse()` (protects against config changes mid-session).
- The **flow is not executed** — no side effects, no double-charging.
- The cached response is returned.

Disable this per-transport if your flow is intentionally non-idempotent (e.g., a "resend OTP" endpoint) *and* your provider already deduplicates upstream.

> **Why this matters:** USSD providers aggressively retry callbacks when they don't receive a 200 within ~10 seconds. Without dedup, a slow flow can execute twice, debiting a wallet twice. This is the single most common USSD bug in production.

---

## Security

### HMAC signature verification

When `callback_auth.secret` is set, `CallbackAuthenticator` verifies the request body against the signature header:

```php
$signature = $headers['X-USSD-Signature']; // e.g. "sha256=abc123..."
$valid = WebhookSignatureVerifier::verifyHmac(
    $rawBody, $secret, $signature, 'sha256', 'sha256='
);
```

The raw body **must** be passed in `$context['raw_body']` — do not re-encode `$_POST`, as key ordering and whitespace will break the signature.

### Timestamp tolerance (replay prevention)

When `timestamp_tolerance_seconds` is set, the verifier expects the signature to embed a timestamp and rejects signatures older/newer than the tolerance:

```php
$valid = WebhookSignatureVerifier::verifyHmacTimestamp(
    $rawBody, $secret, $signature, 'sha256', '', 300
);
```

The manager validates the tolerance is a positive integer at config time.

### IP allowlisting

`allowed_ips` accepts CIDR ranges, **IPv4 and IPv6**:

```php
'allowed_ips' => ['196.201.214.0/24', '2001:db8::/32', '10.0.0.1'],
```

The implementation packs addresses with `inet_pton()` and does a **byte-wise prefix comparison**, comparing whole bytes first and bit-masking only the trailing partial byte. This correctly handles non-octet-aligned prefixes (e.g. `/22`, `/13`) and mixed address families — mismatched families simply skip rather than error.

### Failure mode

Authentication failure throws `USSDException::unauthorized()` — a `401`-style, opaque error that does **not** leak which check failed. This is deliberate: revealing "wrong IP" vs "bad signature" helps attackers.

---

## Error Handling

All domain errors derive from `USSDException`, which exposes a `getCategory()` for structured logging:

| Factory | Category | When thrown |
| --- | --- | --- |
| `USSDException::configError($msg)` | `config` | Invalid configuration, unsupported driver/encoding. |
| `USSDException::validationError($msg)` | `validation` | Malformed input, oversized payload/response, invalid menu. |
| `USSDException::unauthorized()` | `unauthorized` | Signature or IP check failed. |
| `USSDException::storageError($msg)` | `storage` | Session store read/write failure. |

### Flow failure isolation

`USSDManager::handle()` wraps your flow in a `try/catch (\Throwable)`. On any exception:

1. The exception is logged with `exception::class` and the session hash.
2. A safe `END` response (`error_message`) is returned.
3. The session is cleared.
4. The cached response is written so a retry replays the safe message instead of re-running the broken flow.

This means **a buggy flow never returns a 500 to the provider** — a 500 typically causes providers to retry, which amplifies the bug.

### What is *not* caught

`USSDException::configError()` thrown during `parseRequest()` (before flow execution) *is* re-thrown — the manager only logs it as a rejected callback and propagates. This is intentional: configuration errors are operator errors that should surface loudly, not be masked as user-facing failures.

---

## Extending the Component

### Custom transport

Subclass `AbstractUssdTransport` and override as needed:

```php
namespace App\USSD;

use Mlangeni\Machinjiri\Core\Transport\USSD\Transports\AbstractUssdTransport;

class TwilioTransport extends AbstractUssdTransport
{
    public function getName(): string
    {
        return 'twilio';
    }

    // Override to map Twilio's field names
    public function parseRequest(array $payload, array $context = []): \Mlangeni\Machinjiri\Core\Transport\USSD\Request
    {
        return parent::parseRequest($payload, $context);
    }
}
```

Register it directly:

```php
$ussd->addTransport(new TwilioTransport([...]), 'twilio');
```

Or via config by extending the `match` in `USSDManager::fromConfig()`.

### Custom session store

Implement `SessionStoreInterface` for Redis, DynamoDB, database, etc.:

```php
final class RedisSessionStore implements SessionStoreInterface
{
    public function __construct(private \Redis $redis) {}

    public function load(string $key): array
    {
        $raw = $this->redis->get("ussd:{$key}");
        return $raw === false ? [] : json_decode($raw, true, flags: JSON_THROW_ON_ERROR);
    }

    public function save(string $key, array $record, int $ttl): void
    {
        $this->redis->setex("ussd:{$key}", $ttl, json_encode($record, JSON_THROW_ON_ERROR));
    }
}
```

Pass it to the constructor directly (the `fromConfig` factory only wires the built-in `CacheSessionStore`):

```php
$ussd = new USSDManager(
    transports: $transports,
    defaultTransport: 'africastalking',
    sessionStore: new RedisSessionStore($redis),
    logger: $logger,
);
```

---

## API Reference

### `USSDManager`

| Method | Description |
| --- | --- |
| `__construct(iterable $transports, ?string $defaultTransport, array $transportConfigs, ?SessionStoreInterface $sessionStore, ?Logger $logger, int $sessionTtl, string $errorMessage)` | Direct construction. Prefer `fromConfig`. |
| `static fromConfig(array $config, ?CacheManager $cache, ?Logger $logger): self` | Build from config array with full validation. |
| `addTransport(TransportInterface $transport, ?string $name): void` | Register a transport at runtime. |
| `screen(?string $transport): ScreenBuilder` | Get a builder configured with the transport's `max_options`. |
| `parseRequest(array $payload, ?string $transport, array $context): Request` | Authenticate + parse. Context needs `headers`, `raw_body`, `remote_address`. |
| `formatResponse(Response $response, ?string $transport): string` | Prefix + validate encoding + return wire string. |
| `handle(Request $request, callable $flow, ?string $transport): Response` | Execute flow with session load/dedup/save/error isolation. |
| `getTransport(?string $name): TransportInterface` | Resolve transport or throw `configError`. |

### `Response`

| Method | Description |
| --- | --- |
| `static continueSession(string $text): self` | Mark session as continuing. |
| `static endSession(string $text): self` | Mark session as ended. |
| `shouldContinue(): bool` | Whether the session continues. |
| `getText(): string` | Response text (unprefixed). |

### `Request`

| Method | Description |
| --- | --- |
| `static fromArray(array $payload, array $fieldMap, ?int $maxInputBytes, array $serviceCodes, ?string $phonePrefix, string $inputDelimiter): self` | Validated factory. |
| `getSessionId() / getServiceCode() / getPhoneNumber() / getText(): string` | Accessors. |
| `getInputHistory(?string $delimiter): list<string>` | Cumulative input split by delimiter. |
| `getCurrentInput(?string $delimiter): ?string` | Last input segment or `null`. |

### `ScreenBuilder`

| Method | Description |
| --- | --- |
| `__construct(?int $maxOptions)` | Optionally enforce max option count. |
| `title(string) / line(string)` | Append a line. |
| `option(string $key, string $label)` | Append a validated `key. label` line. |
| `continueSession() / endSession()` | Set continuation state. |
| `build(): Response` | Produce the `Response`. |

---

## Best Practices

1. **Branch on `getInputHistory()` count, not `getCurrentInput()`.** A user re-submitting the same value at a different step must be distinguishable.
2. **Never assume session state exists.** `UssdSession` starts empty on first request — and stays empty if a previous request ended the session. Always `$session->get('key', $default)`.
3. **Keep flows idempotent.** Retry deduplication is a safety net, not a substitute for idempotent design. If a provider retries with a *different* `sessionId` (rare but happens), dedup won't help.
4. **Respect byte limits.** Malawi carriers commonly cap responses at 182 bytes. Compute limits against the *prefixed* string (`CON ` / `END `), which is what the transport does.
5. **Use `max_options`.** Most USSD handsets display ~5 options before scrolling; users get lost beyond that. Enforce it in config.
6. **Pass the raw body.** `file_get_contents('php://input')` — not `json_encode($_POST)`. Signatures are computed over the wire bytes.
7. **Log the session hash, not the session ID.** The manager already hashes it; if you log around the manager, do the same. Session IDs can leak phone numbers in some providers.
8. **Don't catch `USSDException` around `parseRequest()`.** Let config errors surface. Only catch `unauthorized` if you need to return a custom provider-specific error body.
9. **Set `deduplicate_retries: false` only with intent.** Document why in config comments — future maintainers will assume it's a mistake.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `The USSD session storage is not configured.` | Called `handle()` without a `sessionStore`. | Pass `cacheManager` to `fromConfig`, or construct directly with a store. |
| `USSD transport is not registered: X` | `default` points to an unconfigured transport. | Check `transports` config keys vs `default`. |
| `The USSD service code is not allowed.` | `service_codes` allowlist is set and doesn't include the incoming code. | Add the code, or empty the allowlist. |
| `USSD input exceeds the configured byte limit.` | `max_input_bytes` too low for cumulative history. | Raise it, or check if the provider is sending unexpected characters. |
| `USSD response exceeds the configured encoding-unit limit.` | Response too long for GSM-7/UTF-8 limit. | Shorten text or paginate with `continueSession()`. |
| Flow runs twice on slow responses | Dedup disabled or `sessionId` differs between retries. | Ensure `deduplicate_retries: true`; verify provider retries reuse `sessionId`. |
| Signature always fails | Passing `json_encode($_POST)` instead of raw body. | Use `file_get_contents('php://input')`. |
| IP allowlist rejects valid IP | Behind a proxy; `REMOTE_ADDR` is the proxy. | Pass the real client IP in `context['remote_address']` from a trusted header. |
