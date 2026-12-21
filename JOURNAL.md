# JOURNAL: Code-Wes Engineering Portfolio

> random notes on decisions, pivots, bugs, and whatever else is worth remembering later.
> newest stuff at the top.

## 2026-10-24: prepped WesNest Search dev workflow after graduation splits #scaffold #roadmap

cleaned up `ROADMAP.md` after Comment Lens and Piano Tool graduated to standalone repos, closing out old v1.1 issues (#38, #39, #41) so v1.2 WesNest Semantic Search (#47) is the active track. added a zero-dep dev server (`scripts/dev-server.mjs`), `.env.example`, and contributor docs in `apps/wesnest-search/` for the Code_Wes team.

## 2026-09-05: graduated Comment Lens and Piano Tool out of the monorepo #architecture #decoupling

moved Comment Lens (`Builder106/comment-lens`) and Piano Tool (`Builder106/piano-tool`) into their own standalone repos, removing their trees and pipelines here so the pnpm workspace focuses on WesNest Search and Proposal Email.

## 2026-09-01: made main the canonical production branch #decision #deployment

switched to `main` as the single production branch across Vercel apps (each using its own `Root Directory`), removing the shared `staging` branch and earlier per-project branch gates.

## 2026-08-31: set up Comment Lens database baseline and task-first UI #database #design

found the Comment Lens prod DB empty, so i replaced partial hand-written migrations with a Drizzle baseline (`pg` in devDeps; raw Neon string needed locally since Vercel's masked export won't validate). also replaced the old landing layout with a task-first review queue, Tree-sitter + Pygments fallback, owner-scoped persistence, and opt-in Gemini scoring.

## 2026-08-28: dropped WesNest Vercel ignoreCommand #decision #architecture

removed the old WesNest `ignoreCommand` because it kept leaving canceled deployment records for every ignored branch.

## 2026-08-19: folded WesNest Search and Piano Tool into the monorepo #architecture #milestone

built `apps/wesnest-search/` (Gemini embeddings over Wesleyan's WesNest directory since WesNest's own search only matches exact club-name words) and subtreed `apps/piano-tool/` (Flutter YIN pitch detection + SMuFL staff rendering) as a Code-Wes hub project.

## 2026-07-17: pivoted to a permanent Code-Wes hub #pivot #milestone

with two years left at Wesleyan and code transferring to the Code-Wes org eventually, keeping live app code solely under my personal account wouldn't scale. turned this repo into a hub for pitches, architecture docs, and club projects.

## 2026-06-01: Portal 2 web bridge idea #decision #inspiration

got the Portal 2 Web Bridge idea after watching someone hack Source's `-netconport` flag into an HTTP server, seemed like a great semester project for Wesleyan CS Club with a proper web UI and command queuing (`proposal-email/`).
