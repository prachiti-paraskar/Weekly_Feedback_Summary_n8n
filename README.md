# Weekly Customer Feedback Summary (n8n)

| Folder | Contents |
|---|---|
| 1_Workflow | Exported n8n workflow (import via Workflows → Import from File) |
| 2_Writeup | Write-up (PDF to submit, DOCX to edit) with screenshots in the appendix |
| 3_Evaluation | 15 hand labels vs the agent: 93.3% overall (theme 14/15, sentiment 15/15, severity 13/15), with a "Where it failed" note on rows 11, 12 and 22 |
| 4_Screenshots | Canvas, guardrail output, classifier output and prompt, summary email, evaluation sheet (93.3%) and the Monday 9am schedule trigger |
| 5_Dataset | The 50-row feedback dataset |

Stack: Google Sheets → regex PII guardrail → Groq gpt-oss-120b (per-row labels, JSON schema) → code aggregation → Gemini (brief) → Gmail. Runs every Monday at 9:00 IST (n8n instance timezone Asia/Calcutta, UTC+05:30) and on demand.
Credentials are referenced by name only. No secrets are included.
