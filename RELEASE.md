# Release History

*****************

## Release ONDEWO VTSI Csharp Client 9.8.0

### Improvements

* Tracking API Version [9.8.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.8.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Csharp Client 9.7.0

### Improvements

* Tracking API Version [9.7.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.7.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Csharp Client 9.6.0

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Every speech-to-speech and SIP setting that changes
  how a call behaves is settable per call through `CommonServicesConfig`. Every new scalar is `optional`: left unset
  it keeps the deployment's setting, a set value wins over it. New fields: `InterruptionHandlingConfig` 10-15,
  `TurnDetectionConfig` 16-20, `ResponseTimingConfig` 6-9, `NluVtsiConfig` 11-13,
  `S2tVtsiConfig.failure_sip_trigger = 3`, `DtmfConfig` 5-6, the new `BotTransferConfig`
  (`VoiceInteractionConfig.bot_transfer_config = 7`) and the new `SipVtsiConfig`
  (`CommonServicesConfig.sip_vtsi_config = 6`).
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) `Call.dialed_number = 30` (output only): the inbound
  number a carrier-trunk caller dialled.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The AI Teams push backlog
  `NluVtsiConfig.ai_teams_push_max_age_seconds = 14` (default 30 s) and `ai_teams_push_max_spoken = 15` (default 2),
  `0` switching each off; `T2sVtsiConfig.synthesize_timeout_seconds = 4` and `cache_retention = 5`;
  `ResponseTimingConfig.nlu_call_stream_turn_timeout_seconds = 10` and `nlu_call_stream_turn_quiet_seconds = 11`; and
  `CommonServicesConfig.max_call_duration_seconds = 7`.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Documented: the dictation hold of ondewo-csi is on by
  default only for a turn whose NLU answer asks for a value (`DictationConfig.hold_enabled` unset), and
  `expected_input_enabled` defaults to `true`.

### Improvements

* Tracking API Version [9.6.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.6.0)
  ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) ). Field names are the proto names; the accessors
  follow each language's naming.

*****************

## Release ONDEWO VTSI Csharp Client 9.5.2

### New Features

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Offline-token start-up, as the python ondewo-vtsi-client 9.5.2 has it: the client config accepts a Keycloak *offline* refresh token (`RefreshToken`) instead of a password. The token provider then starts with one `grant_type=refresh_token` exchange, auto-refreshes exactly as on the password path and never sends a password grant, not even as a fallback for a refused token.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) A Keycloak config needs a password OR a refresh token; when both are set the token wins. The token is redacted from every rendering of the config like the password, and it takes part (hashed) in the key of the shared-provider registry, so two configs of different tenants never share a provider. The `token_expiration_in_s` window is armed on both paths.

### Bug Fixes

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Keycloak token refresh: a failed refresh no longer ends the background refresh; it survives every failure and retries with one full-jitter backoff (5 s doubling up to 300 s) that the background refresh and the per-call path share, and a success resets it. Concurrent callers share one in-flight refresh. A still-valid token keeps being served while its refresh fails; only an EXPIRED token raises.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Every token failure is a `KeycloakAuthenticationError` with the cause kept: a network error, a non-2xx status, a body that is not JSON or not a JSON object, a missing `access_token` and a non-numeric `expires_in`. A malformed response changes no provider state, and a token response without an `access_token` is reported by its field names only, never by its values. A password login whose response carries no `refresh_token` is accepted, as in the python SDK.
* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) The token-endpoint request timeout is 10 s, and quoted Keycloak error bodies are cut at 500 characters.

### Improvements

* [[OND236-120]](https://ondewo.atlassian.net/browse/OND236-120) Behaviour aligned with the python SDK and every other ONDEWO client SDK, pinned by the shared cross-SDK test catalogue (T01-T62) and its edge cases.
* Tracking API Version [9.5.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.5.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Csharp Client 9.5.0

### Improvements

* Tracking API Version [9.5.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.5.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )
* Generated with ondewo-proto-compiler 5.17.0; runtime floors: Google.Protobuf 3.35.1, Grpc.Core.Api / Grpc.Net.Client 2.85.0, Google.Api.CommonProtos 2.17.0.

*****************

## Release ONDEWO VTSI Csharp Client 9.3.0

### Improvements

* Tracking API Version [9.3.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.3.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Csharp Client 9.2.0

### Improvements

* Tracking API Version [9.2.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.2.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Csharp Client 9.1.0

### Improvements

* Tracking API Version [9.1.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.1.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Csharp Client 9.0.0

### Breaking Changes

* Generated from [ONDEWO VTSI API 9.0.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.0.0), a major
  release that is binary wire-compatible in both directions but **source-breaking**:
  * `AsteriskConfigsFiles.SipConfFileString` is renamed to `PjsipConfFileString` (field number 1 and type
    unchanged; the JSON key moves from `sipConfFileString` to `pjsipConfFileString`). Migration: rename every
    use of `SipConfFileString` / `SipConfFileStringFieldNumber` to `PjsipConfFileString` /
    `PjsipConfFileStringFieldNumber`, and move any hand-written JSON mapping to the new key.
  * Eleven singular scalars in `calls.proto` gained explicit presence (`optional`):
    `InterruptionHandlingConfig.TranscribeOnDisabledInterruptions`,
    `TurnDetectionConfig.TurnDetectionSystemPrompt` / `TurnDetectionUserPrompt`,
    `AudioObjectStorageConfig.ActivateAudioObjectStorage`, `AudioObjectStorageServicesActivationConfig.ActivateS2T` /
    `ActivateT2S`, `MessageBrokerConfig.ActivateMessageBroker` and
    `MessageBrokerServicesActivationConfig.ActivateS2T` / `ActivateNlu` / `ActivateT2S` / `ActivateSip`. Each now
    has `Has*` / `Clear*` members, and assigning the default value explicitly now puts it on the wire. Migration:
    existing assignments compile unchanged; code that relied on "default == unset" should check `Has*` instead,
    and a client must be regenerated against 9.0.0 before an explicit default reaches the server as such.

### New Features

* New services, each with a generated `<Service>.<Service>Client` that takes the same `GrpcChannel` (including
  the TLS / mutual TLS channel from `OndewoChannelFactory.Create`):
  * `Softphones` (`softphones.proto`, marked "unreleased, in development" by the API): softphone SIP accounts,
    their credentials and certificates, and provisioning.
  * `Campaigns` (`campaigns.proto`): campaigns of outbound calls with a parallel-call limit, lifecycle,
    statistics, retries and the `StreamCampaignStatus` server stream.
  * `Events` (`events.proto`): VTSI event subscriptions, webhooks and the `SubscribeVtsiEvents` server stream.
* `Calls` gained `AddCallersToCampaign`, `AddScheduledCallersToCampaign`, the status streams
  `StreamCallerStatus` / `StreamListenerStatus` / `StreamScheduledCallerStatus`, call control (`InviteToCall`,
  `RemoveCallParticipant`, `SetCallMediaControl`) and live call audio (`StreamCallAudio`, bidirectional, and
  `ListenCallAudio`, server stream).
* Answering machine detection (`AnsweringMachineDetectionConfig`, `AmdAction`, `AmdSensitivity`), the redial
  marker and AMD end description on `Call`, client idempotency keys on the batch-creating `Calls` requests,
  typed transfers (`CallTarget`, `TransferMode`, `TransferOutcome`), and on `Call` the media-control state,
  participants, last transfer and SIP call id.
* `AsteriskConfigsVariables`: `SipTrunkTransport`, `SipTrunkSourceCidr`, `SipTrunkCaCertificatesPem`,
  `SipTrunkVerifyServer` and `SoftphonePermitCidrs`; `VtsiProject.TransferPhoneNumberAllowlist`.
* The vendored `ondewo.sip` stubs in this package are generated from ONDEWO SIP API 5.5.0, identical to
  `Ondewo.SIP.Client` 5.5.0.
* See the API release notes for the semantics, the compatibility notes for rolling updates and the
  permissions the supervision RPCs require.

### Improvements

* Tests: the VTSI-specific suite covers the three new services and all their RPCs, the 38 `Calls` RPCs with
  their streaming kinds, the `pjsip_conf_file_string` rename, the presence of the eleven scalars and the new
  SIP trunk fields.
* The stubs are generated by [ondewo-proto-compiler 5.15.5](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.15.5)
  (previously 5.15.2).
* Tracking API Version [9.0.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/9.0.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Csharp Client 8.7.1

### New Features

* TLS and mutual TLS: `OndewoClientConfig` and `OndewoChannelFactory.Create` (namespace
  `Ondewo.Vtsi.Client.Connection`) build the `GrpcChannel` the generated service clients take, with the rules of the
  ONDEWO Python client. **They exist only in the new `net10.0` target of the package**; the `netstandard2.0`
  target (.NET Framework, older .NET) does not contain them, because `SocketsHttpHandler`,
  `SslClientAuthenticationOptions` and `X509Certificate2.CreateFromPem` do not exist there.
  * `grpcCert`, `grpcClientCert` and `grpcClientKey` hold PEM content, not file paths; a certificate field
    without a PEM certificate in it is refused with `ArgumentException`.
  * With `grpcCert` set only those CAs are trusted, otherwise the platform trust store; the host is always
    checked against the certificate's SAN.
  * `grpcClientCert` / `grpcClientKey` are both-or-neither (refused in the constructor); empty strings on both
    mean plain TLS. The key must be an unencrypted PEM key (PKCS#8, PKCS#1 or SEC1).
  * `useSecureChannel: false` with a client identity is refused; a plaintext channel logs a warning naming
    `host:port` through `GrpcChannelOptions.LoggerFactory`.
  * No exception message renders a PEM or the key; `OndewoClientConfig.ToString()` redacts the key.
  * Bare IPv6 literal hosts are bracketed; CRLF PEMs work.
  * Channel defaults: keepalive ping every 30 s with a 20 s ping timeout, only while calls are active; 5 s maximum
    reconnect backoff; 2^31-1 maximum message size. Not configured (documented in the README): a per-method retry
    policy, `max_pings_without_data` and `TCP_USER_TIMEOUT`, which `Grpc.Net.Client` does not expose.

### Improvements

* The package now targets `netstandard2.0` and `net10.0`. The `netstandard2.0` target is unchanged: the
  generated stubs and `OndewoAuth`.
* README: new section "TLS, mutual TLS and certificates" (modes, rules, example, channel defaults, a test PKI
  with openssl, security notes, troubleshooting).
* Tests: real TLS and mutual TLS handshakes against an in-process Kestrel server with a PKI built at test time
  (custom CA, client chain, CRLF, IPv6, missing / unrelated client identity, wrong CA, wrong host name, system
  trust store, plaintext), and a test that pins the release-notes slice of `RELEASE.md` the GitHub release is
  cut from.
* The stubs are generated by [ondewo-proto-compiler 5.15.2](https://github.com/ondewo/ondewo-proto-compiler/releases/tag/5.15.2)
  (previously 5.15.1).
* Tracking API Version [8.7.0](https://github.com/ondewo/ondewo-vtsi-api/releases/tag/8.7.0) ( [Documentation](https://ondewo.github.io/ondewo-vtsi-api/) )

*****************

## Release ONDEWO VTSI Csharp Client 8.7.0

### New Features

* Initial release of the ONDEWO VTSI C# client. The package `Ondewo.VTSI.Client` ships the
  gRPC message and client stubs generated from the [ONDEWO VTSI API](https://github.com/ondewo/ondewo-vtsi-api)
  by the `ondewo-csharp-proto-compiler` image of
  [ondewo-proto-compiler 5.15.1](https://github.com/ondewo/ondewo-proto-compiler): one
  `<Message>.cs` per proto plus one `<Service>Grpc.cs` per proto that declares a service, nested by C# namespace
  under `api/` - 48 files in this release.
* The package targets `netstandard2.0`, so it is consumable from .NET Framework 4.6.1+, .NET Core 2.0+ and every
  modern .NET, and carries `Google.Protobuf`, `Grpc.Net.Client`, `Grpc.Core.Api` and `Google.Api.CommonProtos` as
  its only dependencies. The `google/api`, `google/rpc` and `google/type` descriptors the API imports come from
  `Google.Api.CommonProtos` rather than being generated a second time into this assembly.
* `make build` is the whole pipeline — submodule checkout at the pinned versions, compiler image build, stub
  generation and `dotnet pack` — and `make ondewo_release` cuts the GitHub and NuGet release from the same
  version number.
* The generated stubs are **committed** under `api/`, like every other ONDEWO client SDK, together with the
  generated `Ondewo.VTSI.Client.csproj` and a `Directory.Build.props` carrying a fallback for every MSBuild pin
  that project file reads — which is what lets a clone without the `ondewo-proto-compiler` submodule build.
  `make check_dotnet_properties` fails the build if the two ever disagree.
* `auth/OndewoAuth.cs` is the hand-written bearer-token surface of the package: call metadata, an auth
  interceptor and call credentials for the `authorization: Bearer <token>` entry an ONDEWO server expects.
* `tests/` is an xUnit suite (2137 tests) over the committed stubs — a reflection-driven half that
  round-trips every generated message through its wire format, checks every enum starts at its zero value and
  binds every generated service client to a channel asserting it exposes every RPC its descriptor declares, plus
  concrete ONDEWO VTSI cases and full coverage of `auth/`. `make test` gates on 100% line, branch and method
  coverage of the hand-written sources; `api/` is excluded from the metric but exercised by the suite.
* The VTSI API imports the NLU, QA, S2T, SIP and T2S APIs, so the assembly ships their stubs too
  (23 services in total). That is deliberate: a VTSI consumer reaches them without a second package
  reference.
* `.github/workflows/ci.yml` builds, tests and packs the committed stubs on `ubuntu-latest` without the
  submodules and without the compiler image. Nothing in it is guarded by a directory check that could turn an
  empty repository into a green run: a missing `Ondewo.VTSI.Client.csproj` or an empty `api/` fails the job.

*****************
