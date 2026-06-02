# Context Audit Tool for AI Agents

**Companion repo for LinkedIn post:** "The AI Context Gap — Why Your Agent Fails in Production"

## The Problem

Most AI agents fail in production not because the model is wrong, but because the **context pipeline is broken**.

In demos:
- Hand-picked context
- Perfect examples
- Clean, curated data

In production:
- Real user inputs (messy)
- Incomplete conversation history
- Missing critical information
- Noise drowning out signal

## The Solution

This tool helps you audit and improve your AI agent's context quality.

### Features

- **Context Logging** — Capture exactly what the agent sees before each decision
- **Relevance Scoring** — Weight context items by importance
- **Gap Detection** — Identify missing information before the agent guesses
- **Decision Tracking** — Link context snapshots to agent outputs

## Quick Start

```bash
npm install @varritech/context-audit
```

```typescript
import { ContextAuditor } from '@varritech/context-audit';

const auditor = new ContextAuditor({
  agentId: 'my-agent',
  logPath: './context-logs',
});

// Before agent makes a decision
const audit = await auditor.audit({
  context: conversationHistory,
  userQuery: query,
  metadata: { timestamp: Date.now() },
});

console.log(`Context quality score: ${audit.qualityScore}`);
console.log(`Missing info: ${audit.gaps}`);
```

## Metrics That Matter

Track these instead of just "output quality":

| Metric | What It Measures | Target |
|--------|------------------|--------|
| Context Quality Score | Relevance + completeness of input context | >0.8 |
| Gap Rate | % of decisions made with missing critical info | <10% |
| Context Drift | How much context changes between similar queries | <15% |
| Decision Confidence | Agent's self-reported confidence vs actual accuracy | Correlation >0.7 |

## Results

We used this internally and saw:
- Agent accuracy: 62% → 91%
- Debug time: 3 hours → 20 minutes
- Context-related bugs: -78%

## License

MIT — see LICENSE

---

**Built by Varritech** | [LinkedIn Post](https://linkedin.com/in/varritech) | [Contact](hello@varritech.com)
