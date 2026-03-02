# AI in DEX: Responsible AI FAQ

## What is AI in DEX?

AI in DEX is a suite of AI-powered capabilities in the DEX Analyst Studio that help security analysts with investigation workflows. Using Azure OpenAI LLMs, these features take **analyst-authored investigation content and incident context data** as input and produce **refined text, quality assessments, or privacy concern alerts** as output. Results are returned directly to the analyst without being persisted to any database.

AI in DEX is an assistive tool — analysts always retain full control over final decisions and published content.

## What can AI in DEX do?

### Investigation Summary AI Rewrite

Generates a professionally formatted, customer-ready version of the analyst's investigation summary. The AI corrects grammar and formatting, defangs URLs/domains/IPs, formats Kusto queries, organizes content into standard sections (Executive Summary, Starting Point, IOCs, etc.), bolds incident artifacts, and converts dates to ISO format.

The rewritten summary appears in a **read-only side panel** alongside the original. The analyst reviews and manually incorporates desired changes — AI output is never auto-applied.

### Investigation Summary AI Scoring

Automatically evaluates published summaries for quality on a **1–5 scale**, with actionable improvement recommendations. May flag advanced threat actor involvement or exclusion from scoring. This is an **internal quality-tracking mechanism** — scores are logged as operational metrics, not displayed to analysts or customers. The scoring prompt is tuned with category-specific cybersecurity criteria (phishing, endpoint malware, identity attacks, BEC, etc.).

### AI Privacy Check

Detects potential **cross-tenant data leakage** before summaries are shared with customers by:

1. **Extracting entities** (emails, UPNs, device names, Azure AD User IDs, Windows SIDs) from the summary and incident context.
2. **Comparing** entity sets and **flagging** unmatched entities as potential privacy concerns.

### AI Annotations (Experimental)

Surfaces AI-generated insights (incident grading, agentic investigation summaries) from an external annotation service. Available to allowlisted users only.

## What are the intended uses of AI in DEX?

**Intended to:**

- **Improve summary quality** — well-structured, customer-ready summaries with consistent formatting.
- **Reduce cross-tenant data leakage risk** — detect entities that may not belong to the incident's tenant.
- **Track operational quality** — internal metrics for analyst training and process improvement.
- **Surface AI-generated insights** — supplementary context to support analyst decision-making.
- **Accelerate workflows** — reduce time on formatting, proofreading, and manual leakage checks.

**Not intended to:**

- Replace analyst judgment or decision-making.
- Auto-publish or modify customer-facing content without analyst review.
- Serve as the sole safeguard against privacy violations.
- Provide legal, compliance, or regulatory determinations.

## How was AI in DEX evaluated?

### Testing and validation

- **Deterministic outputs**: All LLM calls use temperature 0 for reproducibility.
- **Iterative prompt refinement**: Prompts tuned based on analyst feedback, including category-specific cybersecurity criteria.
- **Feature-flag-gated rollout**: Controlled rollouts, and rapid disablement via feature flags and allowlists.

### User feedback

Binary **thumbs up/down** is collected for AI Rewrite and Privacy Check results, logged to internal telemetry (not sent to Azure OpenAI).

## What are the limitations of AI in DEX?

| Limitation | Impact | Mitigation |
| --- | --- | --- |
| **AI content may be incorrect** | Inaccurate rewrites, missed formatting, or hallucinated content. | Disclaimer displayed; analysts must review before use. |
| **Privacy check is advisory only** | May produce false positives or miss entities; non-blocking. | Treat as supplementary — verify flagged entities against incident context. |
| **Incomplete incident context** | API errors may cause the privacy check to miss context entities. | Warning displayed; re-run or verify manually. |
| **Limited entity types** | Only checks Email, UPN, DeviceName, AzureAdUserId, and UserSId. | Manually review for uncovered types (IPs, file hashes, etc.). |
| **No hyperlinks in AI Rewrite** | Hyperlinks not preserved due to conversion limitations. | Re-add hyperlinks after incorporating suggestions. |
| **Read-only suggestions** | Cannot edit AI output inline. | By design — ensures active analyst review. |
| **English only** | Non-English performance not evaluated. | Use for English content only. |
| **Scoring is internal** | Scores not visible to analysts. | Informs dashboards and training; does not gate actions. |

### Steps users can take

1. **Always review** AI-generated content before use.
2. **Verify** flagged privacy concerns against incident context.
3. **Re-run** the privacy check if context data was incomplete.
4. **Provide feedback** via thumbs up/down buttons.
5. **Report issues** to the DEX engineering team.

## Operational factors and settings

### Feature flags and access control

All features are controlled through feature flags and allowlists via ECS (Experimentation and Configuration Service), enabling gradual rollout, rapid disablement, and allowlist-based access for sensitive capabilities.

### Data handling and privacy

- **No data persistence**: AI outputs exist only in browser session/RTK Query cache, discarded on session end.
- **Metadata-only telemetry**: Logs operational metadata (token counts, durations, orgId, incidentId) — never prompt content or AI responses.
- **Azure OpenAI processing**: Operates under [Microsoft's data, privacy, and security commitments](https://learn.microsoft.com/en-us/legal/cognitive-services/openai/data-privacy).

## How do I provide feedback?

- **In-product**: Use thumbs up/down buttons after AI Rewrite or Privacy Check results. Feedback is logged anonymously.
- **Bug reports**: Use your team's standard channels (Teams, ADO).
- **Privacy incidents**: If the Privacy Check fails to detect genuine cross-tenant leakage, report immediately through the incident response process.
- **Feature requests**: Contact the DEX engineering team for prompt improvements, new entity types, or other enhancements.
