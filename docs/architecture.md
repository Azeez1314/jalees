# Jalees — System Architecture (MVP)

Optimized for one builder coding with Claude: a single repo, one deploy target, managed services everywhere, no infrastructure to babysit.

## Stack

| Layer | Choice | Why |
|---|---|---|
| App framework | **Next.js (App Router, TypeScript)** | One repo for UI + API routes; best-documented stack for AI pair coding; deploys to Vercel in minutes |
| Database / Auth / Storage | **Neon** (Postgres + Neon Auth + object storage) | Chosen over Supabase for pay-as-you-go pricing with scale-to-zero (no $25/mo floor). Neon Auth is beta; sign-in is email OTP. Per-user isolation is enforced in app queries (every user-owned query filters by `user_id`) |
| LLM (brain) | **OpenAI API (gpt-6-luna)** | Cheapest current frontier-family tier ($0.10/$0.50 per MTok) — chosen for cost over Claude; re-evaluate quality per Phase 0 results before committing |
| STT | **`gpt-4o-mini-transcribe`** ($0.003/min), `language: "ar"`, no vocab prompt | Behind `web/src/lib/ai/stt.ts`. The only STT this API key can reach; the transcript is shown for confirmation because recognisers tend to "fix" learner errors. Benchmark vs Munsit on real learner speech is still open |
| TTS | **`gpt-4o-mini-tts`** (≈$0.015/min), voice `marin` + teacher-style `instructions` | Behind `web/src/lib/ai/tts.ts` — swap to SILMA / ElevenLabs Arabic if listening tests find the Fus'ha unnatural (voices are "optimized for English"). Fed fully diacritized text. Scenario openers are pre-rendered static files |
| Payments | **Stripe** (built, Phase 4) | Hosted Checkout + Customer Portal; the 7-day free trial is app-managed (no card), so Stripe only handles paying customers. Webhook re-reads subscription state from Stripe on every event (events arrive duplicated and out of order) |
| Hosting | **Vercel** | Zero-ops; API routes handle the voice pipeline |

Rule: every external AI service sits behind a thin internal interface (`stt.ts`, `tts.ts`, `llm.ts`) so vendors are swappable without touching app logic.

## Component overview

```mermaid
flowchart LR
  subgraph Browser
    UI[Conversation UI\npush-to-talk + transcript]
  end
  subgraph "Next.js API routes"
    TURN[/api/turn/]
    RECAP[/api/recap/]
    PLACE[/api/placement/]
  end
  subgraph Services
    STT[STT provider]
    LLM[OpenAI API]
    TTS[TTS provider]
  end
  subgraph Neon
    DB[(Postgres)]
    AUTH[Auth]
    STORE[Audio storage]
  end
  UI -->|audio blob| TURN
  TURN --> STT --> TURN
  TURN -->|prompt: lesson constraints + memory + history| LLM --> TURN
  TURN -->|diacritized reply| TTS --> TURN
  TURN -->|audio + transcript + correction| UI
  TURN --> DB
  RECAP --> LLM
  RECAP --> DB
  UI --> AUTH
```

## The voice turn (core loop)

1. Browser records via `MediaRecorder` (push-to-talk), posts blob to `/api/turn`.
2. **STT** → learner transcript. Show it to the learner ("Did I hear you right?") — this is the mitigation for ASR error-normalization.
3. **Prompt assembly** (see below) → the LLM returns structured JSON: `{reply_diacritized, reply_display, recast: {original, corrected, error_type} | null, prompt_repeat: bool}`.
4. **TTS** on `reply_diacritized` → audio URL.
5. Response to browser: audio + display text + recast card. Turn row saved to DB; mistakes saved to `mistakes`.

Turn-based means no streaming infra: each turn is one stateless API call. Target < 4s round trip; play a subtle "thinking" sound to cover latency.

## Prompt assembly (the real IP of the app)

System prompt built per-turn from:

- **Persona**: warm buddy, Fus'ha only, Islamic adab, speaks slightly above learner level
- **Lesson constraints**: allowed vocab + grammar list for current Madinah lesson (from `lessons` table) + explicit "do not use structures beyond lesson N"
- **Scenario**: current dialogue goal (e.g., "learner is buying fruit; guide them to use numbers + colors")
- **Memory facts**: top facts from `memory_facts`
- **Recent mistakes**: from `mistakes`, so the buddy engineers chances to retry them
- **Conversation history**: this session's turns

Output is always **fully diacritized internally**; display layer strips tashkeel per user level setting. TTS always receives the diacritized version.

## Data model (Postgres)

```
users            (Neon Auth, neon_auth schema; user_id stored as text)
profiles         user_id, display_name, level_book, level_lesson, tashkeel_pref, streak, created_at
lessons          id, book, lesson_no, vocab jsonb, grammar jsonb, scenario_ids
scenarios        id, lesson_id, title, goal, opening_line, target_structures jsonb
sessions         id, user_id, scenario_id, started_at, ended_at, minutes_used
turns            id, session_id, role, audio_url, transcript_raw, text_display, text_diacritized, recast jsonb
mistakes         id, user_id, session_id, error_type, original, corrected, review_due_at, review_count
memory_facts     id, user_id, fact, source_session_id, last_referenced_at
subscriptions    user_id, stripe_customer_id, status, plan, trial_ends_at
usage_daily      user_id, date, voice_seconds   -- enforces 10-min cap
```

Isolation: every user-owned table is keyed by `user_id` and every query filters on it (`web/src/lib/queries.ts`). Neon RLS is a possible later hardening.

## Supporting flows

**Placement** (`/api/placement/*`): about 55 short English → Arabic production prompts, one or two per lesson, escalating; stops at the first miss and starts the learner at that lesson, writing `level_lesson` to the profile. **Scored deterministically** (word slots + the gender-agreement detector), not by an LLM — a deliberate change from the original design: it is free, can't hallucinate a grade, and is unit-testable. Covers Books 1-3 so far (69 lessons, ~72 items). The walk **skips ahead** while the learner keeps passing (every 3 passes the stride grows by one), always asks the last item before concluding, stops at the first miss, and starts the learner one past the highest lesson they passed — so a strong learner answers ~15 questions.

**Session recap** (`/api/recap`): on session end, one LLM call over the session's turns + mistakes → recap card (patterns, not one-offs) + updates `memory_facts` (extract new personal facts) + schedules mistakes into spaced review (`review_due_at`: 1d/3d/7d/21d).

**Qur'an/hadith**: **out of scope for MVP conversations** — the buddy discusses daily-life scenarios and doesn't quote scripture. When added later: retrieval-only from Tanzil/verified hadith DB, exact rendering, real recitation audio. Never model-generated, never synthetic TTS.

**Cost control**: `usage_daily` gate before each turn; TTS responses for fixed scenario openers cached in storage; STT/TTS spend logged per turn.

## Build order (each phase is shippable)

- **Phase 0 — Constraint eval (no app).** Script that runs the LLM against 20 test conversations per lesson and flags vocabulary/grammar leaks above lesson N. If this fails, the product concept needs rework — test it before building anything. → [`phase0-eval/`](../phase0-eval)
- **Phase 1 — Text conversation loop.** Auth, lessons/scenarios tables (hand-author Book 1; now all 23 lessons), `/api/turn` text-only, recast + display. Usable product for testing pedagogy with 5–10 real learners.
- **Phase 2 — Voice.** MediaRecorder capture, STT/TTS behind interfaces, transcript confirmation UI, session cap.
- **Phase 3 — Memory + recap + mistake review.** The retention layer. → built in `web/` (see its README, "Retention"). Recap patterns are deterministic with curated tips; buddy-side Arabic memory is OFF because measured leakage tripled (13% → 39%).
- **Phase 4 — Placement + Stripe + polish.** Trial → subscription; landing page; creator-partnership launch. → built in `web/` (README: *Billing and access*, *Placement*, *Your data*, *Pre-launch*). Remaining before launch is in `npm run check:launch` — chiefly legal review, live Stripe, hosting, and **content beyond Book 3 lesson 15 (Book 3 lessons 16-34 and the further books)**.

## Top technical risks (watch continuously)

1. **Lesson-constraint leakage** — Phase 0 eval, re-run on every prompt change.
2. **STT on accented learner speech** — benchmark Whisper vs Munsit on real recordings from your test learners, not native-speaker samples.
3. **Latency** — if turn round-trip exceeds ~5s, stream the LLM text to screen while TTS generates.
4. **Diacritization quality** — The LLM's tashkeel is generally good but verify per-lesson — cheaper models drift more; a small post-check pass (e.g., CAMeL Tools) can flag anomalies.

## Speaking track (prototype)

A second mode for learners who understand Arabic but speak hesitantly (Books 1-3 and beyond). Same engine (auth, sessions, turns, TTS/STT,
scripture guard), different turn function: `generateSpeakingTurn` has no lesson whitelist and instead steers the buddy toward longer,
more varied answers (open questions, follow-ups, one correction per turn, optional "upgrade"). Scenarios are by situation
(`src/content/speaking.ts`, `sp-` ids, `lesson_id` NULL in the scenarios table). Evaluate with `npm run report:speaking`. Deliberately not
built until the prototype shows demand: spoken placement, passive/active vocabulary tracking, level ceiling checks, speaking-specific
recap. Pre-work for Books 2-3 (multi-book lesson addressing, verb lemmas instead of exact forms, prompt size) is tracked separately.

## Multi-book content and the verb engine

Lessons carry a book-local number and a global **position** (Book 1 = 1-23, then Book 2, …); cumulative vocabulary, grammar, verbs, noun
genders, a learner's level and placement results are all keyed by position. Book 1 hand-lists exact verb forms; from Book 2 verbs are root +
class entries and `lib/verbs.ts` generates normalized conjugations for the slots (tense × person) a lesson unlocks. The vocabulary checker
matches exact generated forms, allowing a fused و, the future سـ, the yes/no أ before an unmistakable verb form, and object pronouns once
taught. Known heuristic limits are listed in `content/lessons.ts` and the web README.

**Book 2 is complete (all 31 lessons).** The generator covers the sound, assimilated, hollow, defective and doubled classes in Forms I, IV and VIII;
irregular verbs (جاء، رأى، قرأ/بدأ with the hamza seat changes, أكل/أخذ imperatives) carry explicit per-slot overrides. A lesson unlocks tense × person
slots, so the checker is exact about which conjugation of which verb has been taught.

**Book 3 (lessons 1-15 authored).** The generator now covers the passive voice and the active/passive participles (nouns, stored under their own
marker). Book 3 is taught in Arabic and is largely case-parsing, which is not part of conversation: the tables keep only constructions a learner
can say. The vocabulary checker also learned `هل` (taught in Book 3 lesson 2, so the prompt allows it from there), stacked noun suffixes
(أخواك), and لـ / فـ before exact-listed verbs. Prompt size was the main scaling concern; it is handled by giving grammar in full only for the 8 most recent lessons and by title for earlier ones (~15k tokens at Book 3 lesson 15, down from ~27k, with unchanged leak rates).
