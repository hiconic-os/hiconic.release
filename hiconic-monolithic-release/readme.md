# Hiconic Monolithic Release Notes 3.2.12

Changes since **3.2.11**, released on **2026-11-30**. Scope: the artifact versions in the current `repositoryview.yaml`.

## Web server and configuration

- Access logs now distinguish the logical client address (`client=`, resolved using proxy headers) from the direct transport peer (`peer=`). The caller context uses the same configured remote-address resolver. The default access-log format has changed; installations parsing that format should update their parsers. Custom formats can use the `hiconic.remoteClientAddress` request attribute.
- Assembled configuration now preserves explicit empty/default values that override model initializers. For example, `enabled: false` remains effective when the model initializer is `true`, including after serialization and reload.

Sources: [client and peer addresses](https://github.com/hiconic-os/hiconic.platform.reflex/commit/84c6eb18fd), [configuration values](https://github.com/hiconic-os/hiconic.platform.reflex/commit/7aac751f09).

## Maven resolution and build tooling

- Added native support for resolving Maven repositories through `ResolvingMavenHttpRepository` and the new Pocidade MC client. This includes freshness scopes, change cursors, transitive descriptor preparation, verified cache writes, and bulk artifact-part downloads with fallback to individual requests.
- Added effective-artifact models and a YAML codec for resolved dependency descriptors, including compact dependency selectors and semantic fingerprints. Shared extended Maven API and reason models are now provided by Devrock.
- Resolver APIs now accept an explicit `OperationContext` to carry attributes and shared state through resolution, compilation, traversal, and downloads. Existing signatures remain available; custom implementations need to forward the new context to participate in state sharing.
- CI build options now expose `resolutionScope`, allowing commands within a pipeline run to share a freshness identity. The scope is propagated through build steps, parallel workers, and child processes.

Sources: [Maven protocol and MC integration](https://github.com/hiconic-os/com.braintribe.devrock/commit/99316bbfb0), [CI scope propagation](https://github.com/hiconic-os/com.braintribe.devrock.cicd/commit/25b27c5906).

## Generic Model and YAML

- Added `resolve()` convenience methods to `Maybe`, `Reason`, and `ReasonBuilder` for propagating modeled failures to a reason-aware framework boundary. `Maybe.resolve()` preserves the original incomplete result, including its partial value.
- YAML marshalling now supports scalar entity formatters alongside parsers, with structured fallback for complex values and preservation of shared entity identity.
- Compact YAML output now omits empty primitive properties while retaining explicitly set boxed values such as `Boolean.FALSE`. Configuration assembly explicitly writes empty properties to preserve effective overrides.

Sources: [reason-aware resolution](https://github.com/hiconic-os/com.braintribe.gm/commit/53ae8478ed), [partial results](https://github.com/hiconic-os/com.braintribe.gm/commit/3a876d3efd), [YAML formatting](https://github.com/hiconic-os/com.braintribe.gm/commit/145ee1c852).

## Wire

- Fixed primitive parameter boxing in the Class File API enrichment backend, including narrow primitive types. Expanded parity tests across the ASM, Class File API, and comparison backends; MC Core tests now exercise all three backends as well.

Sources: [Wire fix and parity tests](https://github.com/hiconic-os/com.braintribe.wire/commit/2c694a9db7), [MC Core backend tests](https://github.com/hiconic-os/com.braintribe.devrock/commit/44db2daef0).
