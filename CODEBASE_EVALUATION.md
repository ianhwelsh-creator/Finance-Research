# Codebase Evaluation and Recommendations

## Executive Summary

**Dexter** is a well-architected autonomous AI financial research agent. The codebase demonstrates solid design patterns including modular architecture, async generators for real-time UI updates, context compaction for token management, and multi-provider LLM support.

However, there are several areas where improvements would enhance reliability, maintainability, and security.

---

## Current Strengths

1. **Modular Architecture**: Clean separation between agent core, tools, skills, and UI
2. **Context Management**: Smart token budget handling with LLM-based context selection
3. **Real-time Feedback**: Async generator pattern enables responsive UI
4. **Multi-Provider Support**: Flexible LLM integration (OpenAI, Anthropic, Google, xAI, OpenRouter, Ollama)
5. **Extensible Skills System**: Markdown-based skills with YAML frontmatter
6. **Graceful Degradation**: Soft limits with warnings rather than hard blocks

---

## Critical Recommendations

### 1. Add Test Coverage (High Priority)

**Issue**: No test files exist despite Jest being configured in `package.json`.

**Impact**: No automated verification of core functionality, making refactoring risky.

**Recommendation**:
```
src/
├── agent/__tests__/
│   ├── agent.test.ts         # Core agent loop tests
│   └── scratchpad.test.ts    # Scratchpad operations
├── tools/__tests__/
│   ├── finance/api.test.ts   # API client tests (mocked)
│   └── registry.test.ts      # Tool discovery tests
└── model/__tests__/
    └── llm.test.ts           # LLM provider tests
```

Priority test cases:
- Agent iteration loop behavior
- Tool execution and error handling
- Scratchpad read/write operations
- Token budget management
- Context compaction logic

---

### 2. Improve Error Handling (High Priority)

**Issue**: Multiple `catch {}` blocks silently swallow errors without logging.

**Locations**:
- `src/utils/config.ts:28` - Config read failures
- `src/utils/config.ts:41` - Config write failures
- `src/skills/registry.ts:47` - Skill loading failures
- `src/utils/ollama.ts:30` - Ollama connection failures
- `src/utils/in-memory-chat-history.ts:78,164` - LLM call failures

**Recommendation**: Add structured logging for all error cases:

```typescript
// Before
} catch {
  return {};
}

// After
} catch (error) {
  logger.warn('Failed to read config file', { error, path: SETTINGS_FILE });
  return {};
}
```

Consider adding a centralized error tracking utility in `src/utils/errors.ts`.

---

### 3. Add Input Validation (Medium Priority)

**Issue**: Limited validation on tool inputs and user queries.

**Locations**:
- `src/tools/finance/api.ts` - No validation before API calls
- Tool handlers accept `Record<string, unknown>` with minimal validation

**Recommendation**:
- Validate ticker symbols (format, length)
- Validate date ranges (not future, reasonable span)
- Sanitize query strings before external API calls
- Add runtime validation using Zod schemas (already a dependency)

Example:
```typescript
const TickerSchema = z.string()
  .min(1)
  .max(10)
  .regex(/^[A-Z0-9.]+$/, 'Invalid ticker format');
```

---

### 4. Add API Rate Limiting (Medium Priority)

**Issue**: No rate limiting for external API calls (financialdatasets.ai, LLM providers).

**Impact**: Risk of hitting API limits, especially during evaluation runs.

**Recommendation**: Implement a simple rate limiter:

```typescript
// src/utils/rate-limiter.ts
export class RateLimiter {
  private queue: Array<() => void> = [];
  private lastCall = 0;

  constructor(private minInterval: number) {}

  async throttle<T>(fn: () => Promise<T>): Promise<T> {
    const now = Date.now();
    const wait = Math.max(0, this.minInterval - (now - this.lastCall));
    await new Promise(r => setTimeout(r, wait));
    this.lastCall = Date.now();
    return fn();
  }
}
```

---

### 5. Extract Configuration Constants (Medium Priority)

**Issue**: Magic numbers and hardcoded values throughout the codebase.

**Locations**:
- `src/agent/agent.ts:14` - `DEFAULT_MAX_ITERATIONS = 10`
- `src/agent/scratchpad.ts:68-71` - Limit config defaults
- `src/utils/tokens.ts` - Token budget (150k)
- `src/model/llm.ts:33` - Retry attempts (3)
- `src/model/llm.ts:39` - Retry backoff (500ms)

**Recommendation**: Create a centralized config:

```typescript
// src/config/constants.ts
export const AGENT_CONFIG = {
  maxIterations: 10,
  tokenBudget: 150_000,
} as const;

export const RETRY_CONFIG = {
  maxAttempts: 3,
  baseDelayMs: 500,
} as const;

export const TOOL_LIMITS = {
  maxCallsPerTool: 3,
  similarityThreshold: 0.7,
} as const;
```

---

### 6. Use Async File Operations (Low Priority)

**Issue**: `Scratchpad` uses synchronous file operations (`appendFileSync`, `readFileSync`).

**Location**: `src/agent/scratchpad.ts:398-413`

**Impact**: Blocks the event loop during file I/O.

**Recommendation**: Use async operations with caching:

```typescript
import { appendFile, readFile, mkdir } from 'fs/promises';

private cache: ScratchpadEntry[] | null = null;

private async append(entry: ScratchpadEntry): Promise<void> {
  await appendFile(this.filepath, JSON.stringify(entry) + '\n');
  if (this.cache) this.cache.push(entry);
}

private async readEntries(): Promise<ScratchpadEntry[]> {
  if (this.cache) return this.cache;
  // ... async read logic
}
```

---

### 7. Add CI/CD Pipeline (Medium Priority)

**Issue**: No automated testing or deployment pipeline.

**Recommendation**: Add GitHub Actions workflow:

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: oven-sh/setup-bun@v1
      - run: bun install
      - run: bun run typecheck
      - run: bun test
```

---

### 8. Improve Type Safety (Low Priority)

**Issue**: Some places use `unknown` or `any` types that could be refined.

**Locations**:
- `src/model/llm.ts:136` - `any` type with eslint-disable comment
- `src/tools/finance/api.ts:4` - Generic `Record<string, unknown>` for API responses

**Recommendation**: Define explicit API response types:

```typescript
// src/tools/finance/types.ts
export interface IncomeStatementResponse {
  income_statements: IncomeStatement[];
}

export interface PriceSnapshotResponse {
  snapshot: PriceSnapshot;
}
```

---

### 9. Remove Unused Parameter (Low Priority)

**Issue**: `getApiKey` function has unused `providerName` parameter.

**Location**: `src/model/llm.ts:52-58`

```typescript
function getApiKey(envVar: string, providerName: string): string {
  const apiKey = process.env[envVar];
  if (!apiKey) {
    throw new Error(`${envVar} not found in environment variables`);
  }
  return apiKey;
}
```

**Recommendation**: Either use `providerName` in the error message or remove it:

```typescript
function getApiKey(envVar: string, providerName: string): string {
  const apiKey = process.env[envVar];
  if (!apiKey) {
    throw new Error(`${providerName} API key (${envVar}) not found in environment`);
  }
  return apiKey;
}
```

---

### 10. Add Request Timeouts (Medium Priority)

**Issue**: No explicit timeouts on external API calls.

**Location**: `src/tools/finance/api.ts:27-31`

**Recommendation**: Add AbortController with timeout:

```typescript
export async function callApi(
  endpoint: string,
  params: Record<string, string | number | string[] | undefined>,
  timeoutMs: number = 30000
): Promise<ApiResponse> {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

  try {
    const response = await fetch(url.toString(), {
      headers: { 'x-api-key': FINANCIAL_DATASETS_API_KEY || '' },
      signal: controller.signal,
    });
    // ...
  } finally {
    clearTimeout(timeoutId);
  }
}
```

---

## Summary Priority Matrix

| Priority | Recommendation | Effort | Impact |
|----------|----------------|--------|--------|
| High | Add test coverage | High | High |
| High | Improve error handling | Low | High |
| Medium | Add input validation | Medium | Medium |
| Medium | Add API rate limiting | Low | Medium |
| Medium | Extract configuration | Low | Medium |
| Medium | Add CI/CD pipeline | Medium | Medium |
| Medium | Add request timeouts | Low | Medium |
| Low | Use async file operations | Medium | Low |
| Low | Improve type safety | Medium | Low |
| Low | Remove unused parameter | Low | Low |

---

## Recommended Next Steps

1. **Immediate**: Add error logging to all catch blocks
2. **Short-term**: Set up CI/CD with type checking and linting
3. **Medium-term**: Add unit tests for agent core and scratchpad
4. **Long-term**: Add integration tests for tool execution flows

---

*Generated: 2026-02-04*
