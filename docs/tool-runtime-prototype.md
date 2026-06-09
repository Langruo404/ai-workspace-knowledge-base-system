# Tool Registry and Runtime Prototype

## Status

This component is a **prototype and architecture exploration**.

It is not:

- a production MCP server;
- an external MCP integration;
- a complete model-to-business-tool execution loop;
- evidence that real workspace actions are currently exposed to models.

## Design Goal

The prototype explores how provider-neutral tool definitions and execution policies could sit between model adapters and application services.

```text
normalized tool call
        |
        v
tool registry lookup
        |
        v
argument validation
        |
        v
exposure and safety checks
        |
        v
optional user confirmation
        |
        v
executor lookup
        |
        v
bounded execution
        |
        v
normalized result + audit metadata
```

## Tool Registry

A tool definition includes:

- stable provider-neutral name;
- description;
- input schema;
- optional output schema;
- safety policy;
- exposure policy;
- optional executor reference;
- non-secret metadata.

Definitions are validated before registration. Fields that could leak raw provider state, secrets, or executable functions are rejected from the declarative definition.

## Argument Validation

The runtime accepts normalized calls and validates:

- call ID;
- tool name;
- argument object shape;
- required fields;
- allowed properties;
- basic property types.

This is intentionally smaller than full JSON Schema support.

Synthetic example:

```json
{
  "id": "call-example-1",
  "name": "project.lookup",
  "arguments": {
    "project": "Project Alpha"
  }
}
```

## Exposure Policy

Definitions can be restricted by:

- provider allowlist;
- model allowlist;
- mode allowlist;
- enabled/disabled state;
- default visibility.

Exposure metadata is separate from the final permission decision.

## Safety Policy

The prototype represents:

- `low`, `medium`, or `high` risk;
- whether a tool affects the physical/external world;
- whether confirmation is required;
- whether dry-run behavior is supported;
- allowed effect categories.

High-risk or external-effect tools are expected to require explicit confirmation.

## Confirmation

The runtime can call an injected confirmation resolver. A call may end as:

- approved and executed;
- denied;
- waiting for confirmation;
- rejected by policy.

This keeps user consent in the execution lifecycle instead of relying on prompt wording.

## Executor Separation

Tool definitions and executable functions live in separate registries:

- the definition registry describes what a tool is;
- the executor registry stores the actual function;
- the runtime connects them only after validation and policy checks.

This reduces the chance of executable behavior or secrets entering model-facing schemas.

## Timeout and Audit Metadata

Execution is wrapped with a configurable timeout. Results include bounded metadata such as:

- tool call ID and tool name;
- status;
- start and completion timestamps;
- provider/tool call references when available;
- summarized arguments;
- normalized error codes.

Raw provider reasoning state is explicitly excluded from tool results.

## Missing Integration

The prototype does not yet include:

- real business tools registered for the public project;
- provider-specific function schema conversion;
- model tool-call parsing in the main chat path;
- iterative tool-result replay to the model;
- durable tool-call records;
- an MCP transport or MCP server lifecycle.

These are roadmap items, not current claims.

## Reference Evidence

- definitions: `server/modules/chat/tools/toolRegistry.js`
- executor registry: `server/modules/chat/tools/toolExecutorRegistry.js`
- validation and execution lifecycle: `server/modules/chat/tools/toolRuntime.js`
- prototype checks: `scripts/check-tool-registry.js`, `scripts/check-tool-runtime.js`
