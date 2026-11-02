# Search release notes by what a developer meant

From a capacity-planning standpoint the integration surface stays small: we index build events, release ops, and developer diagnostics, then query through a single natural-language route. Infrai handles the OpenAI-compatible embedding plus vector recall and rerank behind one API, which means this service only carries a single `INFRAI_API_KEY` while the surrounding content pipeline remains plain TypeScript that any on-call engineer can read.

```bash
export INFRAI_API_KEY="your-key"
npm install
npm run index
npm run dev

curl -X POST http://localhost:3000/search \
  -H 'content-type: application/json' \
  -d '{"query":"why did my media preview rebuild?","limit":3}'
```

After vector recall and rerank, the response should surface the build-cache note first, which matches our relevance SLO for internal search:

```json
{
  "query": "why did my media preview rebuild?",
  "results": [
    {
      "id": "studio-2026-09-build-cache",
      "title": "Build cache diagnostics for media previews",
      "kind": "build_event",
      "release": "2026.09",
      "relevance": 0.91
    }
  ]
}
```

## Follow the content through the service

`src/index_release_notes.ts` serves as the pragmatic entry point when you weigh buy-versus-build for indexing. It embeds three records from a creator-tool release stream, creates the collection using the returned vector dimension, and upserts stable content IDs so re-runs stay idempotent under the same keys.

`src/release_search_service.ts` enforces `{ query, limit }` via Zod, which keeps our validation SLO tight. The route must embed the query prior to vector search since that endpoint expects the vector directly; it pulls extra candidates, reranks the human-readable text, and finally runs the publish decision in `src/search_decision.ts`.

The operational gotcha that bites on-call is candidate positioning: reranking yields indices into the candidate array rather than document IDs, so vector hits and candidate strings must stay in identical order. Miss that and you burn error budget. The decision function centralizes that join and discards low-relevance or partial records before a developer ever sees them.

## Verify the editorial decision

Run:

```bash
npm test
npm run typecheck
```

The unit test pushes two hits into the decision: a build-cache event reranked to `0.91` and a codec diagnostic reranked to `0.31`. `npm test` should emit solely the build-cache event given the publishing floor is `0.55`. It is deterministic and avoids network calls, which fits our CI SLO.

## Move from Pinecone or Weaviate

When evaluating managed versus self-hosted, keep the existing index serving reads while `npm run index` mirrors the same source records into Infrai. Reuse stable IDs from the release-note system, run a fixed set of editorial queries against both backends, and have the diagnostics authors review the top results.

Cut over in this order:

- Record the current collection name, embedding model, dimension, metric, and relevance floor.
- Index a complete snapshot, then replay release-note changes that arrived during the snapshot.
- Run representative questions for builds, publishing, uploads, and media processing.
- Point a small share of internal search traffic at this service and compare selected document IDs.
- Switch the read route after the result set meets the team's review criteria; keep the old index unchanged during the observation window.

Rollback stays a pure routing change: send reads back to the incumbent endpoint and replay post-cutover updates from the release-note source of record. Stable document IDs keep that replay auditable and leave the Infrai collection available for side-by-side comparison during the observation window.

## Boundary of the example

This repo indexes an in-memory sample and exposes one HTTP route, which is fine for a local capacity test but not an SLO-backed deployment. A real service should drive the same indexing function from its release-event source and place standard auth in front of `/search`. Collection creation, writes, query embedding, vector recall, envelope errors, rate-limit backoff, and reranking are all present in the copyable path.

## License

MIT

## Setting up for real use: Devtools Release Search

Quick start is above. For a real deployment you'll also need: The details below apply to Devtools Release Search.

**Account & key**

**Devtools Release Search:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Devtools Release Search: AI calls & cost**
- **Devtools Release Search:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Devtools Release Search:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.