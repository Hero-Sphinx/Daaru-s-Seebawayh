# Daaru-s-Seebawayh: System Analysis & Design

> **What this document is.** The analysis and design of the platform *as built*.
>
> The functional requirement IDs (FR-1.1 … FR-5.1) come from the original project brief, which the build tracked in [ROADMAP.md](../ROADMAP.md). Requirements added later because of stakeholder feedback carry the prefix **CR-** (change request).
>
> Every requirement points to the code that satisfies it. Section 10 lists the open items.

---

## 1. Problem statement

Students of Arabic and the Qur'an learn grammar (*i'rāb*) and vocabulary from books, teachers and scattered apps. Two things go wrong:

1. **Wrong answers stated confidently.** General AI chatbots will "parse" a sentence and give a confident but wrong grammatical analysis. For a learner, a wrong rule taught as fact is worse than no answer.
2. **Nothing connects.** Reading, vocabulary review, grammar practice and quizzes live in separate tools, so progress in one doesn't feed the others.

**Goal:** one platform where:
- every grammar or morphology claim is **deterministic and verifiable** (rule engine, CAMeL Tools, Quranic Arabic Corpus), never an LLM;
- AI is used only where no deterministic method exists (summaries, comprehension questions, OCR), and is **always labelled "AI-generated"**;
- reading, vocabulary, spaced repetition and quizzes share one data model and one learner record.

## 2. Stakeholders and actors

| Actor | Goal |
|---|---|
| **Learner** (registered user) | Read and analyse Arabic, build vocabulary, practise, track progress |
| **Document collaborator** | View or annotate a document someone shared (*viewer* / *annotator*) |
| **Admin** (`users.is_admin`) | Publish flashcard decks and manage content releases |
| **Testers and class users** | Gave feedback and requests that shaped the product (see the CR- requirements) |
| *External systems* | CAMeL Tools (self-hosted FastAPI service), Quranic Arabic Corpus, Quran.com (translations, word audio), QuranEnc (tafsīr), Google Gemini, Gmail SMTP |

## 3. Scope

**In scope:**
- the I'rab workspace (curated and free-text);
- the Qur'an reader with word morphology, meanings, audio and tafsīr;
- the PDF library with summaries, Fawā'id, search, sharing and annotations;
- vocabulary with SM-2 or Leitner spaced repetition;
- quizzes;
- stories and flashcard decks;
- accounts with secure sessions and password reset.

**Out of scope:**
- EPUB import;
- real-time co-editing;
- grammar parsing of sentence patterns outside the rule engine's coverage (reported as "can't determine", never guessed).

## 4. Functional requirements

| ID | Requirement | Implemented in |
|---|---|---|
| FR-1.1 / 1.3 | Parse a user-typed, fully vowelled sentence into words, roles and dependencies, deterministically; refuse what it can't parse, with a reason. | `src/helpers/irab/freeTextParser.ts`, `POST /api/irab/parse`, I'rab Workspace |
| FR-2.1 | Upload a PDF and extract its text page by page; scanned pages fall back to labelled AI OCR. | `POST /api/library`, `server/services/library/extractPdf.ts`, `extraction_jobs` |
| FR-2.2 / 2.3 | Chapter summaries and Fawā'id (linguistic gems), labelled AI-generated. | `POST /api/library/[id]/summarize`, `fawaid` |
| FR-2.4 | Click any word in a document to see its morphology. | Reader + CAMeL Tools service |
| FR-2.5 | Search the library, including root-aware search (one root finds every attested form). | `GET /api/library/search`, `rootSearch.ts`, pg_trgm indexes |
| FR-3.1 / 3.2 | Book quizzes: Fawā'id recall and in-context I'rab drills (deterministic), plus chapter comprehension (AI). | `/api/library/[id]/quiz`, `bookGenerate.ts`, `quizComprehension.ts` |
| FR-4.2 | Morphological enrichment (root, lemma, part of speech) from CAMeL Tools, with Quranic-corpus fallback. | `services/camel/`, `quranicCorpus.ts` |
| FR-5.1 | Quiz portals: a general Quiz Center (vocabulary, I'rab, ṣarf) and document-scoped book quizzes. | `/quizzes`, `/library/[id]/quiz`, shared `QuizPlayer` |
| FR-6 | Vocabulary bank with add, bulk/CSV import and auto-fill, reviewed with SM-2 spaced repetition. | `/api/vocabulary`, `/api/srs/review`, `helpers/srs/sm2.ts` |
| FR-7 | Accounts: sign-up, login, logout, password reset by email. | `server/actions/auth.ts`, `sessions`, `password_reset_tokens` |
| FR-8 | Dashboard with live stats (cards due, words mastered, 7-day quiz accuracy). | `user_quiz_stats`, `srs_cards` queries |
| CR-1 | Word-by-word English meaning for every Qur'an word, plus the root family. | `npm run quran:import-translations`, `helpers/quran/glosses.ts` |
| CR-2 | Real recitation audio per word and per verse (not TTS). | `helpers/quran/audio.ts` |
| CR-3 | Brief tafsīr under every āyah, Arabic/English, never AI-generated *(suggested by a tester)*. | `GET /api/quran/tafsir/[chapter]/[verse]`, migration 011 |
| CR-4 | Leitner boxes as a per-user alternative to SM-2. | `helpers/srs/leitner.ts`, `/settings` |
| CR-5 | Share documents as viewer/annotator; highlights with private or shared notes. | `library/access.ts`, `library_document_shares`, `library_annotations` |
| CR-6 | Flashcard decks for a class, unlocked chapter by chapter by an admin *(requested by a user for their class)*. | `/api/flashcards/releases`, `flashcard_releases` |
| CR-7 | I'rab reconstruction: the learner builds the analysis, then checks it against the verified answer. | `helpers/irab/reconstruction.ts` |

## 5. Business rules

| ID | Rule |
|---|---|
| BR-1 | A grammar or morphology claim (case, role, root, lemma, POS) must come from the rule engine, CAMeL Tools or the Quranic corpus. **Never from an LLM.** |
| BR-2 | Every AI output (summaries, Fawā'id, comprehension questions, OCR, word meanings looked up by AI) shows an "AI-generated / unverified" label in the UI. OCR text is also tagged `extraction_source = 'ocr'`. |
| BR-3 | The parser reports "can't determine" outside its coverage. A partially parsed sentence is never used as an answer key (CR-7, FR-3.2). |
| BR-4 | Third-party data is written only when sources agree: a verse's word meanings only if both sources agree on its word count; tafsīr only if the āyah text matches ours. Mismatches are reported, not guessed. |
| BR-5 | Document access: the owner can do everything; annotators add notes; viewers read; anyone else gets **404**, so even a document's existence isn't revealed. Only the owner can delete, summarise (spends AI quota) or share. |
| BR-6 | Private notes are visible only to their author. Owners may remove others' *shared* notes. |
| BR-7 | AI results are cached in the database so the free quota is never spent twice for the same input. |
| BR-8 | Sessions: a random 256-bit token in the cookie, and only its SHA-256 hash stored. 30-day sliding expiry. Logout or password reset revokes at once. |

## 6. User stories and acceptance criteria

**US-1: Trustworthy grammar** (FR-1.1, BR-1, BR-3)
*As a learner, I want to type a sentence and see its i'rāb, and be told honestly when the tool doesn't know.*
- **Given** a fully vowelled verb-subject-object sentence, **then** each word shows its role, case sign and the word it depends on, drawn as a dependency tree.
- **Given** a pattern outside coverage, or no vowels, **then** I see "can't determine" and the reason. No guessed analysis is shown.

**US-2: Read my own books** (FR-2.1, FR-2.4, BR-2)
*As a learner, I want to upload a PDF and click any word to learn it.*
- **Given** a text PDF, **then** each page becomes readable text. **Given** a scanned page, **then** its text comes from OCR and is labelled as OCR.
- Clicking a word shows its root, lemma and part of speech.

**US-3: Summaries I can trust the right amount** (FR-2.2/2.3, BR-2, BR-7)
*As a learner, I want chapter summaries and key linguistic points, clearly marked as AI.*
- The summary panel always shows the "AI-generated, unverified" badge.
- Summarising the same document again uses the cached result (no second AI call).

**US-4: Find every form of a root** (FR-2.5)
*As a learner, I want to search "ك ت ب" and find يكتبون, كتاب, etc. in my library.*
- Root, headword or inflected input all work; plain search ignores diacritics.
- Forms the Qur'an never uses aren't guessed (by design), and the UI offers "did you mean" suggestions.

**US-5: Remember what I learn** (FR-6, CR-4, FR-8)
*As a learner, I want my vocabulary reviewed at the right time.*
- `/vocabulary` shows only cards actually due (`due_at <= now()`). Each grade is saved and logged.
- I can switch to Leitner (5 boxes: 1/3/7/14/30 days); my cards keep their progress when I switch back.
- The dashboard shows live cards-due, mastered and 7-day accuracy.

**US-6: Learn a Qur'an word fully** (CR-1, CR-2, CR-3, BR-4)
*As a learner, I want to tap a Qur'an word and get its meaning, root family, real recitation and a short tafsīr.*
- All 77,429 words carry a meaning; tafsīr exists for all 6,236 āyāt, from verified sources only.
- Audio is real recitation from Quran.com, with word numbering verified against the corpus.

**US-7: Study together** (CR-5, BR-5, BR-6)
*As a learner, I want to share a book with a classmate who can annotate it.*
- **Given** I share as *annotator*, **then** they can add notes but can't delete, summarise or re-share.
- **Given** a user with no access, **then** the document returns 404.

**US-8: Test myself on a book** (FR-3.1/3.2, BR-3)
*As a learner, I want a quiz built from a book I uploaded.*
- Generation runs once per document and is cached. Fawā'id-recall and I'rab drills need no AI; comprehension questions use AI and are skipped (not failed) if AI isn't configured.

**US-9: Secure account** (FR-7, BR-8)
*As a learner, I want my account safe and recoverable.*
- Wrong logins are rate-limited (`auth_attempts`). A password reset link is single-use and time-limited, and resetting signs out every session.

## 7. Design

### 7.1 Architecture

```mermaid
flowchart LR
  U[Browser] --> N
  subgraph Vercel["Next.js 16 app (Vercel)"]
    N[Pages: server components<br/>auth check + service call] --> SV[Server services]
    A[API routes<br/>withAuth + zod] --> SV
    SV --> DB[(PostgreSQL / Neon<br/>via Prisma)]
  end
  SV --> CAMEL[CAMeL Tools service<br/>FastAPI + Docker on Render]
  SV --> GEM[Google Gemini]
  SV --> QC[Quran.com CDN<br/>word audio]
  SV --> SMTP[Gmail SMTP<br/>password reset]
```

**Design decisions:**
- **Server components for data, client components only for interaction.** This keeps pages fast.
- **One route pipeline.** Every API route runs `withAuth` (a real server-side session check), then a zod validator, then a service, and returns one `{ error }` shape with the right status.
- **`db/schema.sql` is the single source of truth.** The Prisma schema is introspected from it. Every change is also a numbered, idempotent migration (`db/migrations/001…011`).
- **Graceful degradation.** If the CAMeL service sleeps or is suspended, the site, database and AI features keep working, and only morphology shows a friendly 503.

### 7.2 Key data model (simplified)

```mermaid
erDiagram
  users ||--o{ sessions : has
  users ||--o{ library_documents : owns
  library_documents ||--o{ library_text_units : "pages"
  library_documents ||--o{ library_document_shares : "shared with"
  library_documents ||--o{ library_annotations : notes
  library_documents ||--o{ fawaid : "AI gems"
  users ||--o{ vocabulary_items : collects
  vocabulary_items ||--|| srs_cards : "review state"
  srs_cards ||--o{ srs_review_log : history
  users ||--o{ quiz_attempts : takes
  quiz_templates ||--o{ quiz_questions : contains
  quran_chapters ||--o{ quran_verses : contains
  quran_verses ||--o{ tokens : words
  tokens ||--o{ dependency_edges : "i'rab graph"
  lemmas }o--|| roots : "derived from"
  tokens }o--o| lemmas : "is form of"
```

### 7.3 Upload-and-summarise flow

```mermaid
sequenceDiagram
  participant L as Learner
  participant API as /api/library
  participant X as extractPdf (unpdf)
  participant G as Gemini
  participant DB as PostgreSQL
  L->>API: Upload PDF (multipart)
  API->>X: Extract text per page (NFKC-normalised)
  X-->>API: Pages (+ list of pages with no text layer)
  API->>G: OCR only the empty pages, batched
  API->>DB: library_text_units (tagged 'pdf' or 'ocr') + extraction_jobs audit row
  L->>API: Summarise (owner only)
  API->>DB: Cached summary? return it
  API->>G: Otherwise summarise + extract Fawā'id
  API->>DB: Save, labelled AI-generated
```

## 8. Non-functional requirements

| ID | Quality | Requirement | How it's met |
|---|---|---|---|
| NFR-1 | Correctness | Grammar claims are never AI-generated. | BR-1; architecture of the I'rab pipeline |
| NFR-2 | Security | Every API route is authenticated and validated; no unsafe patterns. | Architecture tests (`tests/architecture/rules.test.ts`) fail CI on a missing `withAuth`, raw `req.json()`, server code imported into the browser, `eval`, unsafe raw SQL or a committed secret. |
| NFR-3 | Data integrity | Schema changes and imports are safe to re-run. | Idempotent migrations; CI applies schema + all migrations to a throwaway Postgres and diffs against Prisma; imports run in transactions. |
| NFR-4 | Quality gate | Production changes only after checks pass. | GitHub Actions: type-check, lint, 280+ tests, build; a separate CAMeL image workflow smoke-tests real endpoints. Vercel deploys only after green CI. |
| NFR-5 | Cost | Stay within free tiers. | AI and TTS results cached (BR-7); CAMeL runs on Render free tier. |
| NFR-6 | Availability | An external outage degrades one feature, not the site. | Friendly 503 for morphology when CAMeL is down. |
| NFR-7 | Usability | Right-to-left Arabic typography, mobile-first, dark mode. | Tailwind RTL utilities, Amiri font; tested on Android and iOS. |
| NFR-8 | Privacy | Document existence isn't leaked; private notes stay private. | BR-5, BR-6 |

## 9. Feedback-driven changes

| Feedback | Source | Change |
|---|---|---|
| "Show a short tafsīr under each āyah." | Tester | CR-3: verified tafsīr in Arabic/English, remembered per device |
| Flashcard decks for a class | A user, for their class | CR-6: decks unlocked by an admin as the class progresses |
| Devices with no Arabic TTS voice | Testing | Qur'an-linked words fall back to real recitation audio |

## 10. Open items (backlog)

| # | Item | Why it's open |
|---|---|---|
| O-1 | EPUB import | Not attempted; PDF only. |
| O-2 | Background job queue for very large scanned books | Extraction runs inside the request today, which is fine for browser-sized uploads. |
| O-3 | Email invitations for sharing | The other person must already have an account. |
| O-4 | Ibn Kathīr tafsīr | The English abridgement is copyrighted, so it needs permission. |
| O-5 | Arabic review of the stories by a fluent reader | Content quality check before wide sharing. |
| O-6 | Wider parser coverage | Three sentence patterns today, by design (BR-3). |

## 11. Traceability

| User story | Requirements | Rules | Tests (in `tests/`) |
|---|---|---|---|
| US-1 | FR-1.1/1.3 | BR-1, BR-3 | `helpers/irab/*` |
| US-2 | FR-2.1, FR-2.4 | BR-2 | `server/services/library/extractPdf` |
| US-3 | FR-2.2/2.3 | BR-2, BR-7 | `server/services/library/summarize` |
| US-4 | FR-2.5 | – | `server/services/library/rootSearch` |
| US-5 | FR-6, CR-4, FR-8 | – | `helpers/srs` (SM-2, Leitner) |
| US-6 | CR-1, CR-2, CR-3 | BR-4 | `helpers/quran/*` |
| US-7 | CR-5 | BR-5, BR-6 | `helpers/library/annotations` |
| US-8 | FR-3.1/3.2 | BR-3 | `helpers/quiz/bookGenerate` |
| US-9 | FR-7 | BR-8 | `constants/auth`, `safeRedirect`, architecture rules |
