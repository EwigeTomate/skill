# Production AI Product Integration Template

## 1. Purpose
This template defines the reference architecture, database schemas, and integration code for production AI applications. Implementing LLM features requires patterns to handle network timeouts, rate limit constraints, security vulnerabilities (prompt injection), semantic search capabilities, and cost auditing. This blueprint focuses on standardizing LLM interactions and `pgvector` search patterns.

## 2. Core Principles
* **Structured Output Enforcement:** APIs must enforce schema verification (e.g., Zod) on LLM-generated string responses before passing payloads to downstream application logic.
* **Failover and Retries:** Wrap LLM API integrations in exponential backoff policies to handle rate limits (`HTTP 429`) and upstream server timeouts.
* **Traceable Generation Spans:** Log token usage counts, response durations, and prompt templates under OpenTelemetry trace graphs to allow cost auditing.
* **Prompt Isolation:** Treat user-submitted data as untrusted text inputs. Never compile prompt structures by direct string concatenation of user inputs.

## 3. Decision Framework

```mermaid
graph TD
    A[Determine Vector Database Strategy] --> B{Does the project already use PostgreSQL?}
    B -->|No| C[Deploy Qdrant / Pinecone / Milvus]
    B -->|Yes| D{Are you indexing less than 10M embeddings?}
    D -->|Yes| E[Use PostgreSQL pgvector - Recommended default]
    D -->|No| C
```

### Embedding Search Options
| Vector Store Choice | Max Scalability | Operational Complexity | Index Rebuilding Costs | Hosting Environment |
| :--- | :--- | :--- | :--- | :--- |
| **pgvector (Postgres)** | High (Up to 10M vectors) | Very Low (Same DB instance) | Low (SQL Commands) | Same RDS / VPS node |
| **Pinecone (SaaS)** | Extremely High | Low (Managed Service) | Paid (Automatic) | Cloud Network |
| **Qdrant (Dedicated)** | Extremely High | Medium (Separate Container) | High (Requires memory tuning) | Docker / VM |

---

## 4. Recommended Defaults

### PostgreSQL pgvector Schema Setup (Prisma/SQL)
Prisma doesn't natively generate the `pgvector` extension declarations automatically; require manual helper setup or database pre-steps:
```sql
-- Run inside migration script
CREATE EXTENSION IF NOT EXISTS vector;
```

```prisma
model Document {
  id        String   @id @default(uuid())
  title     String
  content   String
  // Vector array representing 1536 dimensions (standard OpenAI text-embedding-ada-002 model)
  embedding Unsupported("vector(1536)")? 
  createdAt DateTime @default(now())
}

model TokenAuditLog {
  id             String   @id @default(uuid())
  modelName      String
  promptTokens   Int
  completionTokens Int
  totalTokens    Int
  latencyMs      Int
  userId         String
  createdAt      DateTime @default(now())
}
```

---

## 5. Tradeoffs

### In-Database Vector Search (pgvector) vs. Dedicated Vector Database (Pinecone)
* **Pros of pgvector:** Atomic consistency. You can query vector similarity and join normal relational tables (e.g. `users`, `projects`) inside a single, fast SQL statement.
* **Cons of pgvector:** Calculating vector distances (cosine similarity) is highly CPU-bound. Heavy search traffic can degrade main database performance.

---

## 6. Anti-Patterns

### Unchecked User Input Interpolation in Prompts
Injecting user inputs directly into instructional prompts, permitting users to override system rules (Prompt Injection).
```typescript
// ❌ CRITICAL ANTI-PATTERN: Vulnerable to prompt override inputs
const prompt = `Translate the following text to Spanish: ${req.body.userInput}`;
```

### Unbounded Dynamic Prompts Loops
Allowing agents or internal LLMs to query APIs in infinite reasoning loops without setting max iteration limits, running up massive API bills.

---

## 7. Scaling Considerations
* **Semantic Caching:** Before calling expensive LLM endpoints for user questions, check if a similar query was processed recently. Query the vector database for matching questions with a high Cosine Similarity threshold (e.g., `similarity > 0.96`). If found, return the cached response.
* **Asynchronous Indexing:** Generate embeddings asynchronously using task queues (e.g., BullMQ + Redis) rather than blocking the main HTTP response threads during data ingestion.

---

## 8. Production Checklist
- [ ] pgvector extension installed and indexes (IVFFlat or HNSW) built.
- [ ] Retries with exponential backoff configured for LLM API calls.
- [ ] Zod schema verification validates LLM output JSON parsing.
- [ ] Prompt templates isolated from direct user input string injection.
- [ ] OpenTelemetry trace instrumentation captures token audits.
- [ ] Cost budgeting quotas configured on upstream provider portals (OpenAI/Anthropic).

---

## 9. Real-World Examples

Below is a production-grade TypeScript integration file (`ai-service.ts`) showing LLM integration with retries, Zod schema mapping, and pgvector cosine similarity lookup.

```typescript
import express, { Request, Response } from 'express';
import { OpenAI } from 'openai';
import { z } from 'zod';
import { PrismaClient } from '@prisma/client';
import pRetry from 'p-retry';

const prisma = new PrismaClient();
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
const router = express.Router();

// 1. Define Structured Output Schema
const RecommendedProductSchema = z.object({
  productId: z.string(),
  reason: z.string().min(10),
  confidenceScore: z.number().min(0).max(1),
});

const RecommendationResponseSchema = z.object({
  recommendations: z.array(RecommendedProductSchema),
});

type RecommendationResponse = z.infer<typeof RecommendationResponseSchema>;

// 2. LLM Call wrapper with retry backoff policy
async function generateStructuredRecommendations(userQuery: string): Promise<RecommendationResponse> {
  const systemPrompt = `You are a helpful product recommendation assistant. 
  Output your response strictly in JSON matching this schema:
  {
    "recommendations": [
      { "productId": "id-string", "reason": "reason description", "confidenceScore": 0.95 }
    ]
  }`;

  return pRetry(
    async () => {
      const response = await openai.chat.completions.create({
        model: 'gpt-4-turbo',
        messages: [
          { role: 'system', content: systemPrompt },
          { role: 'user', content: `Recommend items based on request: ${userQuery}` }
        ],
        response_format: { type: 'json_object' } // Force JSON output mode
      });

      const rawJson = response.choices[0].message.content || '{}';
      const parsed = JSON.parse(rawJson);

      // Validate structure matches expectations
      return RecommendationResponseSchema.parse(parsed);
    },
    {
      retries: 3,
      onFailedAttempt: (error) => {
        console.warn(`[LLM Attempt Failed] Attempt ${error.attemptNumber} failed. ${error.retriesLeft} retries left.`);
      }
    }
  );
}

// 3. API Vector Search Router using pgvector
router.post('/api/ai/search-documentation', async (req: Request, res: Response) => {
  const { queryText } = req.body;

  try {
    // A. Generate Query Vector Embedding
    const embeddingResponse = await openai.embeddings.create({
      model: 'text-embedding-ada-002',
      input: queryText,
    });
    const queryVector = embeddingResponse.data[0].embedding;

    // B. Query database using pgvector Cosine Distance operator (<=>)
    // We select documents sorted by distance and filter by similarity threshold
    const vectorString = `[${queryVector.join(',')}]`;
    const threshold = 0.3; // Maximum allowed distance (1 - similarity)

    const matches: any[] = await prisma.$queryRawUnsafe(`
      SELECT id, title, content, (embedding <=> ${vectorString}::vector) AS distance
      FROM "Document"
      WHERE (embedding <=> ${vectorString}::vector) < ${threshold}
      ORDER BY distance ASC
      LIMIT 5
    `);

    res.json({
      matches: matches.map((m) => ({
        id: m.id,
        title: m.title,
        content: m.content,
        similarity: (1 - m.distance).toFixed(4),
      }))
    });
  } catch (error) {
    console.error('[Vector Search Error]:', error);
    res.status(500).json({ error: 'Search execution failed.' });
  }
});

export default router;
```
