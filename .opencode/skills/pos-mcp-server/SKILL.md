---
name: pos-mcp-server
description: Use when editing the POS Harmoni MCP server, adding or changing MCP tools, tool schemas, caller header forwarding, downstream order/menu/customer adapters, read caps, or write-confirmation safeguards for LLM access.
---

# POS MCP Server

## Role

MCP tool adapter for POS Harmoni. Exposes catalogue, order, promotion, customer, and report
operations to MCP clients. It has no datasource and no DB dependency; every operation calls the
existing order/menu/customer services.

Pair with `pos-platform` and the owning service skill when changing tool behavior.

## Architecture

```text
src/main/java/.../
├── domain/                 # records and exceptions
├── application/port.in     # use cases
├── application/port.out    # downstream client interfaces
├── application/service     # orchestration
├── adapter/in/mcp/         # @McpTool methods
├── adapter/in/web/         # caller header filter
├── adapter/out/client/     # order/menu/customer HTTP adapters
└── config/                 # HTTP clients and properties
```

## Build and run

There is no Maven wrapper in this repo.

```bash
mvn test
mvn spring-boot:run
```

Default port: `8087`. Gateway route: `/api/v1/mcp/**`.

## Contracts and invariants

- No database, no SQL, no local business state.
- MCP clients send `X-Username`, `X-Roles`, `X-Permissions`, `X-Scopes`; forward them downstream.
- Reuse existing REST APIs and their RBAC/scope behavior.
- Read tools cap broad result lists (currently 30) and nested lists (currently 5).
- Write tools require explicit confirmation (`confirmed == true`) before downstream calls.
- Order operations use existing order endpoints; there is no separate quote or order-session API.
- `pos_calculate_order` calculates without persisting; `pos_create_confirmed_order` creates a
  `CONFIRMED` order; payment is separate.
- Do not expose unsupported cart/session mutations or persistent promotion application.

## Workflows

### Add an MCP tool

1. Add an application use case/port method if the operation is not already present.
2. Add the downstream client call using the existing adapters and header forwarding.
3. Add the `@McpTool` method with a narrow, explicit parameter schema.
4. Apply read caps or write confirmation according to the operation.
5. Add unit tests for mapping, validation, and confirmation.
6. Update the README tool table.

### Change downstream contracts

1. Verify the owning service endpoint and request/response shape.
2. Update the outbound adapter and DTOs.
3. Check identity/scope forwarding still occurs.
4. Add contract tests or mocked adapter tests.
5. Update AI-service prompts/tool expectations only if needed.

## Pitfalls

- Never add a datasource or query a database directly.
- Never perform a write because an LLM inferred intent; require explicit confirmation.
- Do not invent business data or prices; return downstream data as-is.
- Do not expose customer PII in tool output.
- Do not return unbounded lists.
- Do not add a tool for an endpoint that does not exist downstream.

## Verification

- `mvn test`
- Start the service and confirm MCP SSE endpoints.
- Call read and write tools through an MCP client with caller headers.
- Verify header forwarding against a local downstream service.
- Check read caps and write-confirmation rejection paths.
