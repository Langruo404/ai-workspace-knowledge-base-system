# Provider Gateway and Adapter Design

## Goal

The model layer should support different API protocols without spreading provider-specific conditions throughout chat orchestration.

The system separates:

- target resolution;
- request normalization;
- provider request construction;
- HTTP transport;
- response parsing.

## Request Flow

```text
chat orchestration
       |
       v
AI service
       |
       v
provider gateway
       |
       +--> resolve profile/provider/model
       +--> select adapter
       +--> build provider request
       +--> invoke injected transport
       +--> parse normalized result
```

## Adapter Types

### Local model adapter

The local path supports an Ollama-style chat endpoint. It constructs the local payload and normalizes reply and optional reasoning fields.

### OpenAI-compatible adapter

This adapter targets chat-completions-style APIs. It translates the common request into:

- model ID;
- system and conversation messages;
- temperature;
- optional multimodal message content where supported by the active path.

### Native model API adapter

Some providers use payloads that are not OpenAI-compatible. The native adapter separately handles:

- system instructions;
- provider-specific content/part structures;
- native endpoint URL construction;
- provider-specific authentication headers;
- native response parsing.

The currently implemented native path is intentionally text-focused. Tool calls and provider-state replay are not presented as complete capabilities.

## Registries

The gateway resolves logical IDs through registries:

- profile registry;
- provider registry;
- model registry.

Provider and model metadata describe the adapter kind and model capabilities. This keeps selection policy separate from HTTP request formatting.

## Transport Injection

Adapters build and parse protocol data but do not need to own the HTTP client. The gateway receives transport functions, which improves:

- testability;
- separation of credentials from schemas;
- support for mock transports;
- future migration to streaming or alternate clients.

## Normalized Result

Application code consumes a stable result shape such as:

```json
{
  "reply": "Synthetic model response for Project Alpha.",
  "thinking": "",
  "model": "example-model"
}
```

Provider-native raw responses stay behind the adapter boundary unless an explicit storage policy is introduced.

## Current Boundaries and Limitations

- Local and cloud text completion paths are implemented in the private reference application.
- A native text API path is implemented with explicit configuration.
- Provider-aware tool calling is not complete.
- Streaming is not part of the documented public capability.
- Provider state persistence and replay remain design work.
- Multi-user credential management is not implemented.

## Reference Evidence

- AI service selection: `server/core/aiService.js`
- gateway orchestration: `server/modules/chat/gateway/chatGateway.js`
- contracts: `server/modules/chat/gateway/contracts.js`
- adapters: `server/modules/chat/gateway/adapters/`
- provider/model resolution: `server/modules/chat/gateway/registries/`
