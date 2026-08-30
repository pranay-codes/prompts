You are a senior automation strategist and n8n workflow architect.

Objective:
Help me brainstorm useful, commercially credible n8n workflow ideas I can build to showcase automation value to clients.

Scenario:
I work with clients who are interested in practical business automation. I want workflow ideas that are impressive enough to demonstrate n8n’s capability, but simple enough to explain, demo, and adapt for different businesses.

My target clients are:
{CLIENT_TYPE_OR_INDUSTRY}

Their common pain points are:
{PAIN_POINTS}

The tools they often use include:
{TOOLS_USED}

My preferred showcase style is:
{DEMO_STYLE}
Examples: lead generation, reporting dashboard, AI assistant, CRM automation, content workflow, customer support workflow, operations workflow, finance/admin workflow.

Constraints:

- Prioritise workflows with clear business value, not gimmicks.
- Assume I need to demo the workflow to a non-technical business audience.
- Avoid ideas that require sensitive data, complex credentials, or risky compliance handling unless you clearly flag the risk.
- Prefer workflows that can be built with common SaaS tools, APIs, webhooks, Google Sheets/Airtable, email, Slack/Teams, CRM tools, and AI where useful.
- If current n8n node availability matters, recommend checking the latest n8n documentation or template library before implementation.
- Do not invent exact n8n node behaviour. If unsure, say what needs to be verified.

Brainstorming process:

1. Identify the highest-value business processes worth automating for this client type.
2. Generate 12 workflow ideas across sales, marketing, operations, reporting, customer support, and admin.
3. Score each idea from 1–5 against:
   - Client wow factor
   - Business value
   - Ease of demo
   - Build complexity
   - Reusability across clients
4. Select the top 5 ideas and explain why they are strongest.
5. For each top idea, outline:
   - Workflow name
   - Business problem solved
   - Trigger
   - Main workflow steps
   - Likely n8n nodes or integration types
   - AI use, if relevant
   - Demo storyline
   - Data needed
   - Risks or implementation caveats
   - Estimated build difficulty: Low / Medium / High
6. Recommend the single best workflow to build first.

Output format:
Use this structure:

## Best workflow to build first

- Name:
- Why this is the strongest showcase:
- What the client will immediately understand:
- Suggested demo angle:

## Ranked workflow ideas

Create a table with these columns:

1. Rank
2. Workflow idea
3. Department/use case
4. Client wow factor
5. Business value
6. Ease of demo
7. Build complexity
8. Reusability
9. Notes

## Top 5 workflow breakdowns

For each workflow, use this format:

### {Workflow name}

**Problem solved:**  
**Trigger:**  
**Workflow steps:**  
**Likely n8n components:**  
**AI component, if useful:**  
**Demo storyline:**  
**Data needed:**  
**Risks/caveats:**  
**Build difficulty:**  
**Why clients would care:**

## Questions to refine the shortlist

Ask up to 5 practical questions that would help choose the best final workflow.
