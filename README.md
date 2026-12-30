# U-Investors · Deal flow architecture

**10 agents · 30 minutes to 5 minutes per file · 575 internal and 2,000 external startups**

The investment team needs to compare incoming files with companies already in its pipeline. I designed the workflow to collect evidence before a reviewer opens a file. The investment decision stays with the team.

| Measure | Before | After |
| --- | ---: | ---: |
| Reported review time per file | 30 min | 5 min |
| Time saved per file | | 25 min (83.3%) |

The startup counts describe the two sources. They are not a count of unique records or a claim that every file was timed.

## Architecture

```mermaid
flowchart TD
  A["Team member · Google OAuth"] --> B["Next.js 15 and TypeScript · Vercel"]
  C["Drive API and Airtable"] --> D["Webhooks and intake"]
  D --> E["Supabase PostgreSQL · row level security"]
  B <--> E
  E --> F["Ten-agent workflow"]
  F --> G["Extract evidence"]
  G --> H["Compare against prior records"]
  H --> I["Validate structured fields"]
  I --> J["Partner review"]
  J --> B
  K["Gemini · Groq · Mistral · Ollama"] <--> F
```

The diagram groups the agents by responsibility. Role-based access applies at the data layer. The architecture separates incoming documents, model output and the reviewer’s decision.

## Example review contract

This illustrative Zod schema makes evidence mandatory for a proposed field. Missing information can go to a reviewer without an invented value.

```ts
import { z } from "zod"

const Evidence = z.object({
  page: z.number().int().positive(),
  field: z.enum(["market", "stage", "traction"]),
  value: z.string().trim().min(1)
}).strict()

const Review = z.discriminatedUnion("state", [
  z.object({
    state: z.literal("ready_for_review"),
    evidence: z.array(Evidence).min(1)
  }).strict(),
  z.object({
    state: z.literal("needs_clarification"),
    missing: z.array(z.string().min(1)).min(1)
  }).strict()
])
```

## Illustrative trace · synthetic file

| Step | Observation | Decision |
| --- | --- | --- |
| Intake | A pitch deck and a second upload have the same synthetic file ID | Process a single record |
| Extraction | Page 3 identifies a market. Page 6 shows customer logos without dates. | Attach page 3 to the market field |
| Cross-check | No source establishes how many customers are paying | Leave traction unset |
| Validation | A required field is missing | Return `needs_clarification` |
| Review | The analyst sees the evidence and unresolved question together | Request dated customer figures |

The trace and schema are original documentation examples. This repository contains no proprietary implementation, deal documents, internal prompts or live records.
