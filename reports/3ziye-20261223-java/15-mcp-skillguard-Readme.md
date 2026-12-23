<p align="center">
  <img src="docs/assets/logo-512.png" width="220" alt="MCP SkillGuard logo">
</p>

<h1 align="center">MCP SkillGuard</h1>

<p align="center">
  Skills over MCP with human-in-the-loop guardrails, run by your AI agent<br>
  (Claude Code, Cursor, any MCP client): declarative SKILL.md instructions, tenant isolation,<br>
  and nothing sensitive is handed over until a human <b>confirms</b>.
</p>

<p align="center">
  <a href="https://github.com/PavelDemyanenko/mcp-skillguard/actions/workflows/ci.yml"><img src="https://github.com/PavelDemyanenko/mcp-skillguard/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://central.sonatype.com/artifact/io.github.paveldemyanenko/skillguard-spring-boot-starter"><img src="https://img.shields.io/maven-central/v/io.github.paveldemyanenko/skillguard-spring-boot-starter" alt="Maven Central"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/Java-21%2B-blue" alt="Java 21+">
</p>

<p align="center"><a href="README.ru.md">Русская версия</a></p>

---

MCP SkillGuard turns any Spring Boot MCP server into a skill provider: declarative
`SKILL.md` instructions, SHA-256 manifests, tenant isolation, prompt-injection policy
checks, and built-in confirmation (Elicitation) before an agent receives a sensitive
instruction.

- **Protocols**: MCP `2026-07-28` (stateless Multi-Round-Trip Requests) and Legacy
  `2025-06-18` / `2025-11-25` (Sync + WebFlux Async).
- **Publication**: native `io.modelcontextprotocol/skills` extension
  (`skills/list`, `skills/get`, `resources/read`, `server/discover`) **and** fallback
  MCP tools with Elicitation — hybrid by default.
- **Confirmation strategies**: `BOOLEAN_FORM`, `CHALLENGE_TEXT_FORM` (type the exact
  target name), `URL_REDIRECT` (one-time link to a protected page outside the LLM context).
- **Stack**: Java 21+, Spring Boot 4.2, Spring AI 2.1, MCP Java SDK 2.2, Jackson 3.

> Elicitation is a **guardrail, not a cryptographic proof of human approval** — some MCP
> clients can auto-approve forms. Always keep independent server-side authorization (RBAC)
> on tools that change state. See [Threat model](#threat-model--limitations).

## Install

```xml
<dependency>
  <groupId>io.github.paveldemyanenko</groupId>
  <artifactId>skillguard-spring-boot-starter</artifactId>
  <version>0.1.0</version>
</dependency>
```

The starter activates automatically when a Spring AI MCP server is on the classpath
(`spring-ai-starter-mcp-server-webmvc` or `-webflux`). No `@ComponentScan`, no extra code.

### Modern (MCP 2026-07-28)

```yaml
spring:
  ai:
    mcp:
      server:
        protocol: MODERN
        modern:
          request-state-secret: ${MCP_REQUEST_STATE_SECRET}  # >= 32 bytes, shared across replicas
          request-state-ttl: 5m

mcp:
  skill:
    publication-mode: HYBRID
    skills:
      - name: destructive-sql-guard
        description: "Safe execution of destructive SQL operations"
        instruction-location: classpath:skills/destructive-sql-guard/SKILL.md
        references:
          - classpath:skills/destructive-sql-guard/references/backup-checklist.md
        elicitation-strategy: CHALLENGE_TEXT_FORM
        challenge-field-name: targetDatabase
        challenge-prompt: "Type the exact target database name:"
```

The first tool call returns `InputRequiredResult` with a sealed `requestState`; the client
repeats the call with `inputResponses` + `requestState`. MCP 2026-07-28 clients handle the
round-trip automatically. Clients without Elicitation support are rejected with `-32021`
before any business logic runs.

### Legacy (2025-06-18 / 2025-11-25)

```yaml
spring:
  ai:
    mcp:
      server:
        protocol: STREAMABLE   # or SSE; type: SYNC (default) | ASYNC (WebFlux)

mcp:
  skill:
    publication-mode: TOOL_FALLBACK_ONLY
    on-elicitation-unsupported: FAIL   # FAIL | SKIP | WARN
    elicitation-timeout: 60s
    skills:
      - name: repo-delete-guard
        description: "Irreversible git repository deletion procedure"
        instruction-location: file:/etc/mcp-skills/repo-delete-guard.md
        elicitation-strategy: BOOLEAN_FORM
```

### Run the demos

```bash
./mvnw -pl samples/demo-modern-app spring-boot:run          # all 3 MRTR strategies
./mvnw -pl samples/demo-legacy-webflux-app spring-boot:run  # Legacy Async WebFlux
```

## Publication modes

| `mcp.skill.publication-mode` | Native `skills/*` + `skill://` resources | Fallback tools + Elicitation |
|---|---|---|
| `HYBRID` (default) | yes | yes |
| `NATIVE_ONLY` | yes | no |
| `TOOL_FALLBACK_ONLY` | no | yes |

Skill files are published as `skill://<name>/<path>` resources with SHA-256 and `sizeBytes`
in the manifest. Registry changes are broadcast via `subscriptions/listen` (Modern) and
`notifications/tools/list_changed` (Legacy).

## Configuration reference (`mcp.skill.*`)

| Property | Default | Description |
|---|---|---|
| `enabled` | `