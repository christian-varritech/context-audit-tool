# Context Audit Tool

Core library for auditing AI agent context quality.

## Usage

```typescript
import { ContextAuditor } from './index';

const auditor = new ContextAuditor({
  agentId: 'production-agent-1',
  logPath: './logs/context',
  qualityThreshold: 0.75,
});

// Audit context before agent decision
const result = await auditor.audit({
  context: messages,
  query: userQuestion,
  metadata: { sessionId: 'abc123' },
});

if (result.qualityScore < 0.75) {
  console.warn('Low quality context detected');
  console.log('Gaps:', result.gaps);
}
```

## API

### `ContextAuditor.audit(options)`

Returns:
- `qualityScore` (0-1): Overall context quality
- `gaps`: Array of missing critical information
- `relevanceScores`: Per-item relevance weights
- `recommendations`: Suggestions for improvement

### `ContextAuditor.log(decision, context)`

Logs a decision with its context for later analysis.

### `ContextAuditor.report(timeRange)`

Generates a quality report for the specified time range.

## Installation

```bash
npm install @varritech/context-audit
```

## License

MIT
