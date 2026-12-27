# Azure AI extraction architecture

## Speech voice discovery

```mermaid
flowchart LR
    Host["Application host<br/>endpoint + TokenCredential"] --> HTTP["HttpClient + BearerTokenHandler"]
    HTTP --> Speech["Azure Speech voices/list"]
    Host --> Listing["AzureVoiceListingService"]
    Listing --> HTTP
    Listing --> Cache["Per-service successful-response cache"]
    Listing --> Caller["Filtered VoiceInfo results"]
```

The host supplies an absolute HTTPS endpoint, HTTP transport, credential, and logger. Discovery tries the Azure AI Services TTS endpoint first and the legacy Cognitive Services path second; failures are not cached. The host chooses the credential source, including managed identity or workload identity. No credentials or application settings are included in packages.

## Voice Live sessions

```mermaid
flowchart LR
    Host["Application host<br/>endpoint + TokenCredential + defaults"] --> Provider["VoiceLiveCredentialProvider"]
    Provider --> Warmup["Optional warmup hosted service"]
    Provider --> Conversation["VoiceLiveConversationService"]
    Host --> Conversation
    Host --> Assistant["VoiceLiveVoiceAssistant"]
    Audio["KiteKey.AI.Abstractions.Voice.IVoiceAudioClient<br/>host audio/transcripts"] <--> Assistant
    Handler["VoiceFunctionHandler<br/>host tool executor"] <--> Assistant
    Assistant --> Conversation
    Conversation --> Target{"Session target"}
    Target --> Agent["Foundry agent + project"]
    Target --> Model["Ephemeral model + instructions/tools"]
    Agent --> SDK["Azure.AI.VoiceLive SDK"]
    Model --> SDK
    SDK --> Session["VoiceLiveSession owned by conversation"]
```

The conversation service applies per-call `VoiceSessionSettings` overrides to host-provided defaults, validates voice/VAD values, lazily creates a Voice Live client, and disposes its session. The assistant pipes microphone input into the session, routes synthesized audio and transcript updates to a host-provided transport, handles user barge-in, sends function results back to Voice Live, and terminates both concurrent loops on disconnect. The host retains Azure Functions triggers, application-specific agent lookup, tool execution, audio I/O, credentials, and environment-based registrations.

## Extraction boundary

Migrated and adapted from the Delphinium AI library:

| Package | Original source files |
| --- | --- |
| KiteKey.AI.Azure | `Voice/AzureVoiceListingService.cs`, `Voice/BearerTokenHandler.cs` |
| KiteKey.AI.Azure.VoiceLive | `Voice/VoiceLiveVoiceAssistant.cs`, `Voice/VoiceLiveConversationService.cs`, `Voice/VoiceLiveCredentialProvider.cs`, `Voice/VoiceLiveCredentialWarmupService.cs`, `Voice/VoiceSessionSettings.cs`, `Voice/EphemeralFunctionTool.cs` |

The VoiceLive package depends on the published `KiteKey.AI.Abstractions` 0.2.0 package for `IVoiceAudioClient`, `VoiceTranscript`, and `VoiceToolCall`. The package-local `VoiceFunctionHandler` and `VoiceFunctionResult` remain specific to handling Voice Live function results. The host maps its own transcript entity to `VoiceTranscript` and implements the shared audio interface; no Delphinium domain entity or settings/config file is shipped. CI restores the package from NuGet.org, not a sibling-project reference.

`KiteKey.AI.Azure` 0.1.0 and `KiteKey.AI.Azure.VoiceLive` 0.2.0 were published to NuGet.org from CI-green `main` commit `79263a8` by the [manual OIDC release run](https://github.com/Kite-Key/azure/actions/runs/36471753389). Both versions are indexed. The initial VoiceLive 0.1.0 build was only a CI artifact, not a published package. `KiteKey.AI.Azure.VoiceLive` 0.2.1 (tag `KiteKey.AI.Azure.VoiceLive-v0.2.1`, commit `7cc09db`, [release run](https://github.com/Kite-Key/azure/actions/runs/52124428002)) adds a direct `Azure.Core` 1.65.1 reference so consumers no longer resolve the older transitive 1.64.0. `KiteKey.AI.Azure.VoiceLive` 0.2.2 and `KiteKey.AI.Azure` 0.1.1 (tags `KiteKey.AI.Azure.VoiceLive-v0.2.2` and `KiteKey.AI.Azure-v0.1.1`, commit `cb45707`, release runs [52129373799](https://github.com/Kite-Key/azure/actions/runs/52129373799) and [52129377142](https://github.com/Kite-Key/azure/actions/runs/52129377142)) publish dependency updates that were already in source but not in the published metadata: 0.2.2 declares `KiteKey.AI.Abstractions` 0.2.0 (0.2.1 still declared 0.1.0), and 0.1.1 declares `Azure.Core` 1.65.1 and `Microsoft.Extensions.Logging.Abstractions` 10.0.16 (0.1.0 declared 1.57.0 and 10.0.9). Both are indexed, and a clean consumer restore resolves them with no vulnerable packages, including transitive ones.

### API migration from Delphinium

| Previous API/behavior | New Azure package API/behavior |
| --- | --- |
| `VoiceLiveVoiceAssistant` required `IFunctionExecutor`, `IAssistantService`, and `IOptions<AzureAISettings>` | Constructor takes `VoiceLiveConversationService`, logger, and optional `VoiceFunctionHandler` delegate; host maps its executor and conversation ID to this delegate. |
| `StartConversation(assistantId, IHumanAudioClient, allowInterrupts, cancellation, initialMessage, settings)` | `StartConversationAsync(IVoiceAudioClient, allowInterrupts, assistantId, settings, cancellationToken)`. The previously ignored `initialMessage` and unsupported `threadId` overload are removed. |
| Delphinium `IHumanAudioClient` sent `ConversationTranscriptMessage` | Implement `KiteKey.AI.Abstractions.Voice.IVoiceAudioClient.SendTranscriptAsync(VoiceTranscript, ...)` and map fields in the host. `VoiceToolCall` holds optional tool details; this package does not depend on the host's persistence model. |
| Hard-coded host context keys and a native stop-function handler | Host receives `conversationId` in `VoiceFunctionHandler` and chooses its own trusted context keys. Return `VoiceFunctionResult(..., EndConversation: true)` for a farewell. |
| Assistant disposed audio client and exposed thread/initial-message parameters that did not work | Host retains audio-client ownership; assistant owns a single conversation and disposes its session. |

Deferred: Delphinium `IVoiceAssistant`, `IHumanAudioClient`, `ConversationTranscriptMessage`, other agent/assistant/chat services, app settings/config files, Azure Functions host, and application credential registrations remain in Delphinium. They require a host-side adapter when Delphinium is integrated with the new packages.

### Future extraction candidates

| Component in Delphinium AI library | Reusable boundary |
| --- | --- |
| `Agents/AzureAgentService.cs` | Next candidate: it already accepts Azure SDK clients and has no `Data.Shared` dependency. Move agent management with an Azure-agent DTO; leave the locally stored `AgentInfo.Voice` preference in the host. Test list/detail/create/update/delete and copy-then-delete rename. |
| `Assistants/AssistantService.cs` | Extract after replacing app settings and constructed client-secret credentials with injected clients or `TokenCredential`, endpoint and agent ID. It already uses shared function-handler contracts. Correct its unused conversation/user parameters and bound tool-call recursion before shipping a reusable conversation API. |
| `Chats/ChatAssistant.cs` | Keep the current UI/domain facade in Delphinium: its request and response types depend on Delphinium assistant models. A later neutral chat orchestrator could use the published `KiteKey.AI.Abstractions.Chats.IChatClient` contract. |
| `LanguageProcessing/ChatGpt*.cs` | Not an Azure extraction: these obsolete direct-OpenAI implementations rely on app API-key settings and development placeholder responses. Shared text-processing interfaces already live in `KiteKey.AI.Abstractions`; provider implementations need separate redesign and tests. |

## Build and publishing

CI restores, tests, and packs both source packages independently of the Delphinium repository. The separate **manual-only** `publish.yml` workflow uses NuGet Trusted Publishing via GitHub OIDC (`id-token: write`) instead of stored API keys. The NuGet.org trusted-publishing policy must match GitHub owner `Kite-Key`, repository `azure`, workflow `publish.yml`, and environment `nuget`. **The `NuGet/login` `user` is the NuGet.org account that created that policy (`taylorchasewhite`), not the package's organization owner (`KiteKey`).** The repository variable `NUGET_USER` is set to the policy creator; if the policy is recreated by another account, update that variable to match.

Each package is versioned and released independently (`KiteKey.AI.Azure` currently 0.1.1; `KiteKey.AI.Azure.VoiceLive` currently 0.2.2). The published first release used the earlier manual workflow on `main`; the tag/version safeguards below apply to **future** releases. For a new version, update only the selected project's `<Version>`, merge and verify CI on `main`, then create a tag named `<PackageId>-v<Version>` at that commit (for example `KiteKey.AI.Azure-v0.2.0` or `KiteKey.AI.Azure.VoiceLive-v0.3.0`). After coordinated approval for that release, manually dispatch `publish.yml` **on that tag** with the matching package and `expected_version` inputs and the confirmation checkbox. The workflow rejects branch dispatches, mismatched tags or project versions, tags not on `main`, and versions already indexed on NuGet.org; it packs and pushes only the selected package without `--skip-duplicate`. A simultaneous publisher can still win the indexing race, in which case NuGet.org rejects the duplicate push. Protect the `nuget` environment with approval rules. No tag or NuGet publication is performed by ordinary build/CI.
