# Hi, I'm Chau Huynh 👋

**AI Engineer · Helsinki, Finland**

I build applied AI systems that connect large language models to real business data: natural-language querying over ERP and data warehouses, autonomous agents with guardrails, and evaluation pipelines that keep them reliable.

~9 years in software: **IFS ERP administration → C#/.NET development → applied AI engineering** (Python, TypeScript, Claude API).

---

### 🔧 What I work on

- **LLM applications**: NL-to-SQL, RAG, structured outputs, tool use
- **AI agents**: decision loops, rule-based guardrails, risk controls, live API execution
- **Evaluation**: regression tests for prompts, backtesting, quality metrics
- **Enterprise + AI**: putting LLMs on top of ERP systems (IFS) and business data, via MCP servers with guardrails

### 🚀 Featured projects

| Project | What it does | Stack |
|---|---|---|
| [**docs-rag-evals**](https://github.com/ChauHuynh17071994/docs-rag-evals) | Q&A over company documents with validated citations and refusals. Hybrid retrieval + reranking + query rewriting reach recall@1 = 1.000 on a 33-question eval set; a query-coverage refusal lifts refusal accuracy to 0.970. Follow-up questions are condensed with the conversation (follow-up recall@4 0.800 → 1.000), and a prompt-injection guard stops all 6 instruction attacks in a poisoned-corpus eval. Streaming answers (SSE), API keys, per-key rate limits and Prometheus metrics; an in-process load test serves ~450 req/s offline. Bootstrap confidence intervals, per-question regression diff in CI, faithfulness judge, Docker, cost tracking | Python · Claude API · BM25 · embeddings · FastAPI · Docker |
| [**ifs-erp-mcp-server**](https://github.com/ChauHuynh17071994/ifs-erp-mcp-server) | MCP server that lets Claude answer ERP questions (orders, can-this-order-ship checks, inventory, shortages with PO cover, overdue POs and PO detail, supplier on-time rate) over IFS-shaped demo data or IFS Cloud OData (OAuth2, paging, retries, rate limiting); three MCP prompts; stdio or streamable HTTP. Read-only by construction, role-based tool access (planner, buyer, sales), cursor paging bound to the filters, optional TTL result cache, pydantic validation, escaped OData filters, column allowlist, PII masking, JSONL audit log with a latency/failure/denied/cache report; agent eval harness (22 scenarios, offline baseline + Claude tool-use loop over MCP), Docker image; 288 offline tests incl. a real MCP client session, an HTTP round trip and replayed OData responses | Python · MCP · OData · httpx · pydantic · Docker |
| [**llm-eval-dashboard**](https://github.com/ChauHuynh17071994/llm-eval-dashboard) | Compare prompts and models on accuracy, cost and latency from YAML suites: async prompt × model × case runner with retries, scorers (exact/regex/JSON-schema/field-level/LLM-as-judge), SQLite run history, Streamlit dashboard (leaderboard, regression diff, per-case drilldown), CI gate against committed baselines with McNemar significance and cost/latency budgets, Wilson confidence intervals, per-tag slices and confusion matrix with per-label F1, prompt versioning by content hash, SQLite response cache so re-runs do not pay twice, paired bootstrap CIs on run-to-run deltas, HTML/CSV/JSON reports, Docker image; offline mock provider so CI needs no API key | Python · Claude API · pydantic · SQLite · Streamlit · Docker |
| [**invoice-extraction-agent**](https://github.com/ChauHuynh17071994/invoice-extraction-agent) | Invoice PDFs → schema-validated JSON: Claude with a forced tool whose schema is the pydantic `Invoice` model, arithmetic and date checks (lines, subtotal, VAT, total), a self-correction loop that sends validation errors back to the model, per-field confidence with a human-review queue, Finnish Y-tunnus / viitenumero / IBAN check digits, credit notes, duplicate detection, a supplier register that holds invoices asking to be paid to a bank account not on file, purchase order matching (price above the order, more units than ordered, the same order billed twice) a three-way match against goods receipts (billing for goods not received yet), a payment run that pays on the early-payment discount date or the due date, nets credit notes and writes a SEPA pain.001 bank file, bank reconciliation against camt.053 statements (cleared, returned with the SEPA reason code, booked short, booked twice, not booked; returned transfers are released so the next run pays them again), a review CLI with a decision log, IFS-style CSV export, FastAPI `POST /extract` and a Docker image. Offline evals gate CI: field accuracy on 30 synthetic invoices (regex baseline: 73.3%) and error injection, where the review queue flags 436 of 461 known errors (94.6%) with the supplier register and 383 without, with no false alarms on those invoices; the purchase order match with goods receipts catches 242 of 242 seeded billing and delivery deviations end to end from PDF with no false alarms; the payment proposal built from PDFs pays nothing differently from the ground truth in 198 runs and hazard cases (68 of 91 runs identical, the rest held for review); reconciliation through a bank simulator gets 530 of 530 transfer outcomes right on 200 held-out invoices with no false clears; 421 tests, no API key needed | Python · Claude API · pydantic · pypdf · FastAPI · Docker |
| [**nl-to-sql-app**](https://github.com/ChauHuynh17071994/nl-to-sql-app) | Ask business questions in plain language → validated, read-only SQL over an enterprise PostgreSQL schema, with eval tests | TypeScript · Claude API · PostgreSQL · Docker |
| [**Autonomous-decision-agent**](https://github.com/ChauHuynh17071994/Autonomous-decision-agent) | Agent loop with structured decision outputs, layered guardrails, risk controls, and an eval/backtesting pipeline | TypeScript · LLM · Evals |
| [**ERP-AI-Assistant**](https://github.com/ChauHuynh17071994/ERP-AI-Assistant) | Ask your ERP data anything in plain English: purchase orders, inventory, supplier performance | Python · LLM |

### 🧰 Tech stack

**AI / LLM:** Claude API, prompt engineering, structured outputs, agents, evals<br>
**Languages:** Python, TypeScript, C#, SQL<br>
**Backend & data:** .NET, Node.js, PostgreSQL, Docker<br>
**Enterprise:** IFS ERP (admin & integration)<br>
**Currently learning:** Microsoft Fabric (DP-700 Data Engineer)

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/chau-huynh-28028714b/) · Open to **AI Engineer** roles in Finland / remote
