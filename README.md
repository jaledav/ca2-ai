# Ca2

Ca2 is sell-side intelligence for the voluntary carbon market. It helps carbon project developers and brokers find the corporate buyers most likely to buy their credits, using a cleaned buyer database, emissions-target data, and an always-on research agent that watches the market around a project.

**Live: [ca2-ai.com](https://www.ca2-ai.com)**

> © 2026 Jack David. Ca2 is a private product, solo built at Peak3. This page describes it and links to the live app. The source code is not public.

## What it does

The voluntary carbon market is a market where the sellers struggle to find the buyers. A developer spends years and real capital creating carbon credits, then works out who might buy them only after the design decisions are locked. The buyer side is fragmented and the transaction data is scattered across registries. Most tools give you a static database and a CRM. They give you a list. They do not tell you who is actually in the market right now.

Ca2 turns a carbon project into a living, ranked shortlist of likely buyers. You describe a project once. Ca2 generates a buyer shortlist immediately, explains why each buyer belongs on it, and then keeps re-running in the background as the market moves. It sits on a cleaned data foundation:

- 250,000+ verified carbon offset transactions, resolved to roughly 11,800 corporate buyers
- 4,000+ corporate emissions targets, used as demand-pressure signals
- Buyer-level signals such as Whale, Growing, In-Market, and SBTi commitment status

## Who it is for

- **Project developers** who want a ranked buyer shortlist from the first design stage, not after capital is committed
- **Brokers and intermediaries** who need repeatable origination instead of relying on memory and relationships
- **Commercial and origination teams** deciding which accounts deserve attention right now
- **Market operators** tracking demand shifts across project types and geographies

## Why it is useful

- **It watches the market instead of storing it.** The scout re-runs for active projects, refreshes market intelligence, re-ranks buyers, and surfaces new companies, rather than making you start a search from zero each time.
- **It explains every match.** Each buyer on the shortlist comes with a reason, real activity signals, and a status, so a non-expert can act on it with confidence.
- **It is built on evidence, not claims.** The point is not who says they care about climate. It is who has actually retired credits, who looks likely to buy again, and what changed in the latest run.
- **One person can do the work of a team.** Ca2 replaces slow, manual buyer-matching guesswork with a structured, defensible shortlist that used to take hours of expert judgement.

## Using it

Ca2 is a hosted web app with a free trial. There is nothing to install. Try it at [ca2-ai.com](https://www.ca2-ai.com):

1. Start a free trial and create a project.
2. Describe the project once: type, volume, vintage, registry, geography, and any market notes.
3. Ca2 runs a scout and returns a Scout Brief, a market snapshot, and a ranked buyer shortlist with reasons.
4. Review and pin the buyers that matter, or browse the full buyer database directly with filters and signals.
5. For active projects, the scout keeps re-running on a schedule and keeps the shortlist current.

## Tech stack

- **Frontend**: Next.js, serverless functions on Vercel
- **Database**: Supabase (Postgres, auth, storage)
- **Background processing**: Modal.com (Python)
- **Data**: OffsetsDB transactions, GLEIF legal-entity registry, corporate emissions targets
- **LLM**: DeepSeek for ingest extraction, structured reasoning for match explanations
- **Billing**: Stripe

## How it was built

Ca2 was solo built: product strategy, data engineering, and the full agent system. Three decisions shaped it.

**Transparent scoring beat semantic search.** The first version of matching used embeddings: each buyer embedded as a profile vector with OpenAI's text-embedding-3-small, stored in Postgres with pgvector and an HNSW index, retrieved by cosine similarity, then reranked by a weighted scorer of six business factors worth up to 127 points, where vector similarity was deliberately only 20 of those points. I then removed the embedding pipeline entirely and scored in transparent SQL. For this product a seller needs to know exactly why a buyer is on the list, and "the vectors were close" is not an answer they can sell with. Knowing when not to use the fancier technique is the actual skill.

**The model stays out of the ranking.** Buyers are scored against a project on an Eligibility, Activity, and Fit framework. Eligibility and activity run on deterministic rules over real transaction history. The language model handles the qualitative fit assessment and the written reasoning. The ranking itself is deterministic on purpose, so minor model noise cannot reshuffle a buyer list between runs. Trust in an AI product comes from it not changing its mind for no reason.

**The data foundation is the moat.** Anyone can wrap an API. The hard part was turning 250k messy transaction records into a clean, entity-resolved buyer graph: resolving buyers against the GLEIF registry to get a legal entity, headquarters, and parent chain, then rolling subsidiaries up to their ultimate parent so the data is usable for real B2B sales. The intelligence of the product comes from that foundation far more than from any clever prompt.

---

Built by Jack David.
