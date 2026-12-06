# Todd Zhang

**I build the layer that keeps AI agents honest — and the tooling that keeps data platforms running.**

Data/platform engineer turned agent engineer. I spend my days on Airflow, Snowflake and
Salesforce pipelines at enterprise scale, and my evenings on the part of the LLM stack nobody
demos: what happens when a model's output does not match the shape your harness expects.

---

### The thread through everything here

An agent fails loudest when it does not fail at all. A tool call leaks into the reply as plain
text and never runs. A planner drops half the question because its schema had no field for it.
In both cases there is no error, no stack trace, and a plausible-looking answer — which is
strictly worse than a crash, because nobody goes looking.

Most of my open source is some version of **catching the silent drop**.

---

### Agent reliability

| Project | What it is | Why it exists |
| --- | --- | --- |
| **[nl2jql-mcp](https://github.com/CloudsDocker/nl2jql-mcp)** | English → JQL compiler, zero deps, with an MCP server | A planner whose schema has no `reporter` field turns *"jiras assigned from Jenny"* into a bare assignee lookup and returns every ticket you own. Models all the slots, and reports every word that no filter used. 46-case corpus. |
| **[toolcall-unleak](https://github.com/CloudsDocker/toolcall-unleak)** | Recovers LLM tool calls from any text dialect | Open-weight models emit calls in their own shape — `<function=…>`, `[TOOL_CALLS]`, a fenced JSON block. Unrecognised, the call leaks into the reply and silently never runs. Six dialects, zero deps, conformance matrix. |
| **[AI-FDE-Playbook](https://github.com/CloudsDocker/AI-FDE-Playbook)** | Reference architecture for conversational financial QA | Naive RAG fails on 10-K filings: coreference drift across turns, tables read as prose, arithmetic hallucinated. AST-sandboxed execution, schema-enforced chain of thought. |

### Platform & data engineering

| Project | What it is |
| --- | --- |
| **[atc](https://github.com/CloudsDocker/atc)** | 🛰️ Airflow Traffic Control — a terminal control tower for Airflow 3 environments a browser cannot reach: private EKS, or MWAA with no public webserver. Self-healing port-forward, MWAA auth fallback, one tab per environment. |
| **[home-ai-stack](https://github.com/CloudsDocker/home-ai-stack)** | One-command private AI assistant on your own hardware |
| **[k9s-cheatsheet](https://github.com/CloudsDocker/k9s-cheatsheet)** | The k9s reference I kept re-deriving |

---

### How I build

- **Zero dependencies in the core.** A library you drop into an existing agent should not bring
  a dependency tree with it. Fuzzy matching is forty lines of capped Levenshtein, not a package.
- **A corpus, not a claim.** Every parser I ship has a conformance corpus and a generated table
  that CI checks is current, so the README cannot drift from the code. A failing sentence is the
  best issue anyone can file.
- **The bug that review misses.** `nl2jql` compiles its patterns with `re.I` for the English
  around a name, which quietly turned `[A-Z][a-z]+` into a case-insensitive match and made
  `bugs dave` a two-word reporter. The corpus found it. Review did not.
- **Honest refusals over convenient answers.** Asked *who* assigned a ticket, `nl2jql` says that
  lives in the changelog and JQL cannot filter on it — rather than answering a nearby question
  and letting you assume it was the one you asked.

---

### Currently

Open to **AI engineering roles in the US** — agent reliability, evaluation, LLM tooling, or
forward-deployed engineering where the model meets someone's real data.

[todzhang.com](https://www.todzhang.com) · [cloudsdocker.github.io](https://cloudsdocker.github.io)
