# claude-code-regulated-finance

**Regulated-finance systems, built with Claude Code.** One of a series documenting how I work with Claude Code on high-stakes, regulated-data systems — each repo focused on a topic. This one: a monthly **project cost forecasting** platform (bitemporal, audit-immutable, as-of reconstruction).

> **TL;DR (EN).** A production monthly **project cost forecasting** system for a
> regulated-finance context (~1,000 users, 5,000+ projects, ~30k forecast lines/month),
> and — more to the point of this repo — the `.claude/` **methodology** used to build it
> with Claude Code. Frontier models don't fail such work at the model level; they fail at
> the **integration layer**, where an agent meets bitemporal data, row-level security,
> immutable audit and money-correctness. This setup exists to make the model reliable
> exactly there. Start with `CLAUDE.md`, then `.claude/CONVENTIONS.md`.

Sistema interno di forecast mensile dei costi di progetto (React/TS + FastAPI + PostgreSQL, solo open-source).

## La tesi che questo setup incarna
I modelli di frontiera non falliscono su lavoro enterprise regolamentato *al livello del
modello*. Falliscono al **layer di integrazione** — dove l'agente incontra dati bitemporali,
row-level security, audit immutabile e correttezza monetaria. Un modello capace ma non guidato
produce con sicurezza codice *plausibile e sbagliato* proprio lì: un gap RLS silenzioso che
ritorna zeri invece di un errore, un `float` dove serve un `Decimal`, una query as-of che legge
il valore corrente invece di quello alla data di competenza. Lo strato `.claude/` esiste per
rendere un LLM **affidabile esattamente in quel punto**: quasi ogni regola è la cicatrice di un
bug reale, appaiata all'anti-pattern che l'ha causato.

## Architettura in una riga
Append-only + tabelle **bitemporali** + **snapshot mensili** hash-chained; audit immutabile; ricostruzione *as-of*; restatement non distruttivo.

## Struttura
- `CLAUDE.md` — invarianti non negoziabili (leggere per primo).
- `.claude/CONVENTIONS.md` — il contratto di formato per skill/agent/command (leggere per secondo).
- `.claude/agents` — subagenti per sviluppo multi-agent (reviewer read-only; model tiering opus/sonnet/haiku).
- `.claude/commands` — slash command di progetto (`/plan-feature`, `/implement-feature`, `/pr-preflight`, …).
- `.claude/skills` — pattern riusabili e dominio (bitemporal, RLS/FLS, money-decimal, audit, …).
- `docs/` — PRD, requisiti, architettura, roadmap, tech stack, **feature-list**, pianificazione.
- `backend/` — FastAPI + SQLAlchemy + Alembic + Celery.
- `web/` — React + TS + Vite.
- `infra/` — OpenTofu, container.

> **Scope di questo repo pubblico.** È pubblicato **solo lo strato di metodo** — `CLAUDE.md`
> e `.claude/`. Il codice applicativo (`backend/`, `web/`, `infra/`) e i dati **non** sono
> inclusi: il dominio è generico e client-independent, senza nomi di clienti né dati personali.
> Gli identificatori interni (nomi tabella, numeri di migration, pattern RLS) sono interni a
> questo sistema e non rivelano nulla di esterno — sono il valore.

## Da dove iniziare (multi-agent)
1. Leggi `CLAUDE.md` e `.claude/CONVENTIONS.md`.
2. `/plan-feature F1.1` → poi `/implement-feature F1.1`.
3. Gate di Fase 0: `/asof-check` deve passare prima dell'ampiezza.
4. Prima di ogni push: `/pr-preflight` verde (scope → lint → typecheck → test → review).

## Decisioni aperte (chiedere, non assumere)
Policy FX, arrotondamento monetario, SoD su master data; scelta team/scope/timeline.

---
*A cura di Svitlana Matsutska. Questo repository mostra un modo di lavorare con Claude Code su
sistemi ad alto rischio e a dati regolamentati, dove correttezza, auditabilità e privacy non
sono negoziabili e il modello va guidato a rispettarle.*
