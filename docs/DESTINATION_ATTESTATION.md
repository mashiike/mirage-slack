# Proposal: destination attestation

Status: **draft for review**, not an implemented protocol. Related: [#64](https://github.com/mashiike/mirage-slack/issues/64). This design is based on the current channel-based forwarding implementation; it deliberately does not prescribe the planned modal/routing redesign.

## Problem and constraints

Today `signing.go` verifies Slack's v0 HMAC when a route is protected, and `slash.go` invokes it before forwarding. `proxy.go` forwards the original bytes and adds `X-Mirage-Slack-Forwarded` and (for an entry) `X-Mirage-Slack-Env`. Neither header proves origin. A destination cannot safely trust them merely because its URL is hard to guess. The Slack bot token is not the Slack signing secret, and neither should be distributed to developers simply to verify forwarded requests.

Preserve the original body, path forwarding, Slack headers, response semantics, detached forwarding and ACK budget. Do not introduce another Mirage state store, rewrite modal/response URLs, or forward the parent bot token. Retain the existing meaning of `--protect` for deployments that have not opted into attestation. The feature must be independent of the route selection model.

## Decision proposed

Use **Ed25519 HTTP Message Signatures** ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html)) and a signed SHA-256 `Content-Digest` ([RFC 9530](https://www.rfc-editor.org/rfc/rfc9530.html)). Mirage holds its own private signing key; all destinations can use the public verification key. A compromised destination cannot mint Mirage signatures, unlike an instance-wide HMAC secret. Per-destination HMAC would isolate compromise but requires distributing and rotating many secrets, awkward with Slack List registrations. TLS is required for confidentiality and server authentication; it is not a replacement for the destination's verification of Mirage.

The signed protocol identifies a request that **Mirage verified as Slack-originated**, not merely a request that passed through the relay. Keep unsigned forwarding available for development parity. Never sign unverified input, even if an inbound request claims to have a Mirage signature.

### Proposed configuration (not yet supported)

```jsonnet
local env = std.native('env');
{
  // Existing slack, command and routing fields omitted
  attestation: {
    key_id: 'mirage-prod-2026-01',
    private_key: env('MIRAGE_SIGNING_PRIVATE_KEY'), // PEM PKCS#8, Ed25519
    destinations: {
      alice: 'https://alice.example.net',
      default: 'https://fallback.example.net',
    },
  },
}
```

Absence of the section means no attestation. Restrict the initial feature to explicitly configured destination bindings (a stable entry identifier in the redesigned router; current implementation can use the registration name, with a separate typed fallback field rather than a name collision). Map each to its approved HTTPS base URL; a Slack List URL mismatch must fail closed for that configured binding, never silently send unsigned. A configured binding must verify inbound Slack signatures even if its current protected flag is off; reject invalid signatures before any network call. Unconfigured bindings retain the previous protect/default behavior. This supports migration one destination at a time without storing keys or private material in Slack Lists.

The above syntax illustrates the policy, not a committed API. Prefer an explicit `default_endpoint` field and `entries` map in final configuration so a real registration named "default" cannot alias the fallback. Validate the key type, key ID, approved HTTPS URI, no credentials/fragment, and policy at startup. Avoid secret logging or exposing the key in the generated config. Use existing env/SSM loading for secret references. No automatic key generation at startup; replicas must share the intended signing identity.

## Forwarding profile v1

Proposed signature label `mirage`, signature metadata `tag="mirage-slack-v1"`, `alg="ed25519"`, `keyid`, `created`, `expires`, and a cryptographically random per-delivery `nonce` (at least 128 bits). Require the exact profile and a trusted key, not whatever component list or algorithm a request supplies.

Required covered components:
- `@method`, `@target-uri`: bind POST and the final outgoing HTTPS URI including its escaped path and query.
- `content-digest`: SHA-256 of the exact bytes sent, with digest independently recomputed by the destination.
- `content-type`: bind interpretation of JSON / form payload; authenticated requests require a valid single content type.
- `x-mirage-slack-forwarded` and `x-mirage-slack-env`: bind route metadata; use an unambiguous fixed value for the fallback (e.g. a separate signed route-kind field plus empty env). Require any metadata used for authorization to be covered.

Define exact serialization / handling of empty fields in implementation fixtures; use a reviewed RFC 9421 implementation rather than inventing canonicalization. Initially support identity body encoding only on authenticated routes; reject unsupported encoding instead of rewriting Slack payloads. Never infer authorization from unsigned headers (including Slack retry metadata).

1. Parse the incoming Slack request and decide a route. Use the shared authenticated-forward helper for slash commands, interactivity, events and fallback, so no alternate path bypasses the policy.
2. For configured destinations require verified Slack HMAC over the original raw bytes and timestamp. Resolve and approve the final outbound URL before signing. Do not treat field presence or a route flag alone as verification evidence.
3. Capture the outbound headers and body before starting detached goroutines, strip incoming Mirage-owned headers and any signature/digest fields that could be mistaken for this profile, and set freshly generated values. Preserve original Slack headers. Scope these header handling changes to the attested path; unsigned requests must not be accepted as attested.
4. Sign immediately before dispatch. Refuse automatic HTTP redirects on the attested client (including 307/308); no signature or payload should be forwarded to a different URI via redirect. Do not log signature material, credentials, or sensitive request query values.
5. Signer or policy failure is an error, not an unsigned downgrade. Preserve the existing ACK/response behavior for valid requests. An ACK is not a delivery guarantee, especially in Lambda.

Keep the signer outside routing in a small package/helper, and invoke from the common forwarding boundary using an explicit verified-input decision. Do not independently implement signature decisions in three handlers.

## Destination verification contract

Expose a Go verifier/middleware with examples and language-neutral test vectors so non-Go endpoints can verify using RFC 9421 implementations. The destination must pin trusted public keys by key ID and its own expected external target origin/path, not accept a public key advertised by the sender. A receiver behind a tunnel or reverse proxy must reconstruct the signed external URI from its trusted configuration and preserved request target; reject if reconstruction is ambiguous. Never trust arbitrary forwarded host/proto values.

Before app dispatch: enforce size limits, single unambiguous headers/label, the required profile and covered components, trusted key and route/audience, timestamp and expiry, exact body digest, and signature. Reject missing/invalid signatures on a route that requires attestation. A suggested signature lifetime is 60 seconds with at most 30 seconds permitted future skew; cap the signed lifetime and use a consistent verification clock. Restore the verified raw body for Slack SDK parsing. An SDK configured for direct Slack HMAC will not magically verify Mirage signatures; the application should explicitly choose the trust mode per listener (avoid fallback from failed Mirage verification to Slack-direct verification).

After successful verification and before processing, atomically claim (key ID, nonce) until the signature can no longer be accepted (including allowed skew). Reject duplicates; use a shared receiver-side replay cache in multi-instance deployments, fail closed if unavailable. A purely in-memory verifier is only suitable for a single receiver process. This protects against replays of a signed outbound message; it does **not** establish exactly-once Slack event handling. Slack can retry, and repeated verified inbound deliveries can get fresh nonces; applications still need event/business idempotency. Mirage will not add a persistent store solely for this protocol.

## Key lifecycle

Generate a dedicated Ed25519 key pair outside Mirage; store only the private key in its restricted runtime secret store. Distribute the public key and expected identity/URI via trusted deployment configuration. Rotation: configure both trusted public keys at destinations, switch the Mirage signer/key ID, then remove the old key after delivery and replay windows. For compromise, revoke immediately. No Slack signing-secret or bot-token access is needed at the verifier. Public-key distribution/rotation is an operator action in v1; discovery/JWKS can be considered later.

## Tests and phased implementation

1. Write protocol test vectors and a verifier, with valid/invalid signature, altered body/digest/method/path/query/content type/env, missing or duplicate headers, wrong key/algorithm, expired/future timestamp, nonce reuse, key rotation and reverse-proxy canonicalization cases. Include independent RFC fixture interoperability.
2. Add validated configuration, explicit route policy and a common verified forwarding boundary. Integration tests using httptest: slash/event/interactive and fallback, no signed unverified input, spoofed headers replaced, no unsigned downgrade on bad config/mismatched registration, redirect refused, identical raw body/final URI/Slack headers, unchanged unsigned path.
3. Test ACK race and response relay; run go test, race and vet. Test container and Lambda separately; document the latter's existing late-delivery caveat. Test sign/verify across a real tunnel with configured external URI, without any live Slack credentials in fixtures.
4. Publish verifier examples and migration/rotation instructions. Only then consider #64 resolved.

## Scope limits and open questions

- This is authentication of delivery, not authorization to use Slack APIs. A modal's `views.open` / `views.update` and channel-less event routing are separate redesign problems. Do not distribute the shared bot token or introduce a generic Slack API proxy as a side effect.
- Attestation doesn't prove the destination's application is safe, protect against a compromised Mirage signer, secure unsigned routes, or stop authorized Slack users from producing valid events. Existing dynamic registrations also warrant a separate outbound-network policy/SSRF review; signing does not make arbitrary URLs safe.
- Confirm how the redesigned router identifies a stable registered destination, whether the initial explicit approved-destination map fits the operator workflow, and which RFC 9421 Go implementation should be adopted after interoperability and dependency review.
- Confirm the reverse-proxy URI contract and the receiver replay-cache interface before finalizing wire format.

References: [Slack request verification](https://docs.slack.dev/authentication/verifying-requests-from-slack/), [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421.html), [RFC 9530](https://www.rfc-editor.org/rfc/rfc9530.html), [current architecture](ARCHITECTURE.md).
