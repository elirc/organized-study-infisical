# Architectural Cartographer

This suite is a top-down map for learning this Infisical codebase as a system. It starts with the app shape, then drills into frontend entry, backend entry, routing, API hooks, permissions, state, persistence, and the secrets-management flow. The core evidence comes from the Vite/TanStack Router frontend entry [frontend/src/main.tsx:1-100], the root provider route [frontend/src/pages/root.tsx:1-35], the Fastify backend bootstrap [backend/src/main.ts:35-148], the Fastify app factory [backend/src/server/app.ts:59-207], and the v4 secrets router [backend/src/server/routes/v4/secret-router.ts:47-248].

Read in this order:

1. `JOURNAL.md` for the inspection notes and why the chosen anchors matter.
2. `00-reading-map.md` for the shortest path through the repo.
3. `01-junior-engineer.md` for setup, folders, entry points, and basic anatomy.
4. `03-senior-engineer.md` for critique, risks, tests, and ownership. There is no `02-mid-level-engineer.md` in this snapshot. For mid-level contract and state tracing, use `../mission-learning-path/02-tier-2-mid-level-missions.md` and `../../fable-docs/01-codebase-cartography/05-key-flows.md`.
5. `04-reference-suite.md` when you are actively reviewing, debugging, or planning a feature.

## Snapshot notes (read before following anchors)

- **Files omitted from this import.** The study import's secret scanner removed some files that this suite cites (see `SECURITY_FILTERED_FILES.md` at the repo root): `frontend/src/hooks/api/secrets/queries.tsx`, `SecretDashboardPage/SecretMainPage.store.tsx`, `SecretListView/SecretItem.tsx`, `SecretListView/SecretDetailSidebar.tsx` and `OverviewPage/OverviewPage.tsx`. Line anchors into those files could not be re-verified. Read them upstream.
- **Which secrets table.** The v4 raw-secrets API persists through `secret-v2-bridge` into `secrets_v2` [backend/src/db/schemas/secrets-v2.ts:12-27]: a plaintext `key` plus KMS-encrypted `encryptedValue`. The legacy `secrets` table [backend/src/db/schemas/secrets.ts:10-34] (client-side ciphertext/IV/tag columns) serves only projects that are not on the v2 bridge [backend/src/services/secret/secret-service.ts:1713-1730]. Anchors in this suite now point at `secrets-v2.ts`. A migration for a new secret column (for example Story 9's owner note) belongs on `secrets_v2`.
- **Check:** open `secret-service.ts` at `createSecretRaw` and say which branch an upgraded project takes and which DAL it ends in. If your answer is the legacy `secretDAL`, re-read line 1730.

For checkpoints, answer before reading the rubric, then compare against the self-grade section. The goal is not memorization. The goal is to learn how a senior engineer asks, "Where does this data enter, who validates it, who is allowed to touch it, where is it persisted, and how does the UI recover when it changes?"

