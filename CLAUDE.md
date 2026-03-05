# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm install          # Install dependencies
npm run compile      # Compile TypeScript to out/
npm run watch        # Watch mode for development
npm run lint         # Run ESLint on src/
npm run pretest      # Compile + lint (run before tests)
npm test             # Run tests with vscode-test (src/test/*.test.ts)
```

The compiled output goes to `out/`. The extension entry point is `out/extension.js`.

## Architecture

DebugMCP is a VS Code extension that wraps VS Code's Debug API and exposes it as an MCP (Model Context Protocol) server so AI assistants can programmatically control the debugger.

### Layer Overview

```
AI Agent (MCP Client)
        │
        ▼ HTTP POST /mcp  (Streamable HTTP transport, default port 3001)
┌─────────────────────────┐
│    DebugMCPServer        │  src/debugMCPServer.ts — registers tools & resources, delegates to handler
└─────────────────────────┘
        │
        ▼
┌─────────────────────────┐
│    DebuggingHandler      │  src/debuggingHandler.ts — orchestrates async debug ops, polls for state changes
└─────────────────────────┘
        │
        ▼
┌─────────────────────────┐
│    DebuggingExecutor     │  src/debuggingExecutor.ts — low-level VS Code Debug API + DAP protocol calls
└─────────────────────────┘
        │
        ▼
   VS Code Debug API / DAP
```

Supporting modules:
- `src/debugState.ts` — Immutable state snapshot (file, line, frameId, threadId, frameName); cloned for before/after comparison
- `src/utils/debugConfigurationManager.ts` — Reads `launch.json`, creates language-default and test-specific debug configs
- `src/utils/agentConfigurationManager.ts` — Auto-writes MCP config into Cline, GitHub Copilot, and Cursor settings on first activation
- `src/utils/logger.ts` — Logging utility
- `src/index.ts` — Barrel exports (note: `DebugConfigurationManager` is re-exported as `ConfigurationManager`, `IDebugConfigurationManager` as `IConfigurationManager`)
- `src/extension.ts` — VS Code activation entry point; starts MCP server, registers commands, triggers agent config popup

### Async State Change Pattern

Debugging is asynchronous. After any step/continue command, `DebuggingHandler` polls `DebuggingExecutor.getCurrentDebugState()` using exponential backoff until a "meaningful change" is detected — any difference in: session active status, file path, line number, frame name, or frame ID.

### Debug Configuration Flow

When `start_debugging` is called:
1. `DebugConfigurationManager.promptForConfiguration()` checks for `.vscode/launch.json`
2. If found: user picks from existing configs or "Default Configuration"
3. If not found: auto-generates based on file extension (`.py` → `python`, `.ts` → `pwa-node`, `.cs` → `coreclr`, etc.)
4. With a `testName` argument, generates test-specific configs (pytest, Jest/Mocha, JUnit, xUnit/NUnit/MSTest)

### .NET Special Case

For `coreclr` debug type, `DebuggingExecutor` opens the test file and runs `testing.debugCurrentFile` instead of the standard debug launch flow.

### MCP Transport

Uses `StreamableHTTPServerTransport` (stateless mode) from `@modelcontextprotocol/sdk`. Each `POST /mcp` creates a new transport instance, cleaned up on response close. The old SSE `/sse` endpoint returns 410; the extension auto-migrates old SSE agent configs to Streamable HTTP on activation.

### Extension Settings

- `debugmcp.serverPort` (default: `3001`) — MCP server port
- `debugmcp.timeoutInSeconds` (default: `180`) — Polling timeout for debug operations

## Code Conventions

- **Copyright header**: Every source file must start with `// Copyright (c) Microsoft Corporation.`
- **Naming**: camelCase for variables/functions, PascalCase for classes/interfaces, `I` prefix for interfaces (e.g., `IDebuggingHandler`)
- **Imports**: `import * as vscode from 'vscode'` first, then external packages, then internal modules
- **Logging**: Use `logger` from `./utils/logger` — never `console.log`
- **Formatting**: Semicolons required, curly braces for all control structures, tabs for indentation
- **TypeScript**: Strict mode, ES2022 target, Node16 modules. Prefer explicit types, avoid `any`
- **ESLint rules**: `eqeqeq`, `curly`, `semi`, `no-throw-literal`, `@typescript-eslint/naming-convention` (imports: camelCase or PascalCase)
- **Error handling**: try-catch with descriptive messages, throw `Error` objects (not literals)
- **Async**: Use async/await; retries use exponential backoff

## Documentation Maintenance

`docs/architecture/*.md` contains high-level docs for each major class. **Keep these in sync when modifying component responsibilities.** These docs cover purpose, motivation, responsibility scope, key concepts, and code pointers — not full implementation details.

`docs/agent-resources/` contains files served to AI agents at runtime via MCP resources and the `get_debug_instructions` tool. Only 4 troubleshooting languages are currently registered as MCP resources: python, javascript, java, csharp (see `setupResources()` in `debugMCPServer.ts`).
