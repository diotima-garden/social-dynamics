# Drills — how to run one

One subfolder per drill, one file per drill. This file is the shared part — read it before
running a drill; the drill's own `context.md` carries what it trains, how it is graded, and
the operating instruction to adopt.

**Drills available:**

| Drill | Register | When to pick it |
|---|---|---|
| `dating-frame` | Status pressure — probing questions, shit-tests, late cancellations, vulnerability checks. | The relationship is new or exitable and the pressure is a test. |
| `saying-no` | Obligation pressure at work and in the family — guilt-trips, unasked-for advice, assumed favours. | The relationship does not end, and the cost of the reply outlives the exchange. |

Offer both when the practitioner hasn't said which. They share `../principles.md` and this
procedure; their dimensions differ because the registers differ.

## Running one

"Continue with the drills" (or similar) is the request this answers. Don't ask for a
prompt, don't invent a drill.

1. **Pick the menu source, highest first:**
   - **The private layer's cue set** (`cueues.md`, in the private area orientation
     reports), if there is one. It already names the single active target and the queue;
     use that directly rather than re-deriving a menu. Nothing else in the private area is
     a drill menu — the sprint log belongs to `../reps/`.
     **Read the cue set, never advance it** — proposing a slot or a reorder is fine when
     asked, but moving the active pointer or writing a ruling is the practitioner's call on
     real-world rep evidence from `../reps/`, never on drill performance.
   - **The bank**, if there's no private layer or it's silent on what's next — patterns it
     flags as unfinished (`../memory/small-bank.md`).
   - **`../principles.md`**, only if neither source gives a signal.

   The drill's tracked `context.md` owns scenario *classes* — method, fork-safe. The
   private layer only supplies which class is live and a session's throwaway texture; that
   texture never gets written back to a tracked file.

2. **Read the drill's own `context.md`** — it is not auto-injected. Adopt its operating
   instruction; don't hand it over. `./<name>/calibration.md`, where one exists, is read
   only when the drill is revised or a grade feels off.

3. **Run it here.** You are the simulator. Grade every dimension, both failure directions,
   at the level of the gist — see *Grade the gist* below.
   If the private layer named an active cue in step 1, close every rep with a footer
   `Active cue: <line>` — the cue's numbered `**N. Title** → action` header line copied
   verbatim from the private file. Exact wording, repeated; not a paraphrase.

4. **Don't hand-write the bank.** Capture is automatic via `../memory/this-bank-prompt.md`'s
   de-identifying transform.

5. **A calibration entry is written private-first.** The transform in step 4 de-identifies
   the *counterparty*; it has nothing to say about the practitioner's own words, and a
   generified scenario with his verbatim reply still under it is not safe to track. So the
   entry — scenario, verbatim reply, per-dimension reasoning, calibrated contrast — is
   written to `<private area>/social-dynamics/calibration-entries.md`. What lands in the
   tracked `./<name>/calibration.md` is a row in its index: the scenario *class*, the reply
   *class*, the correct grade, and what the entry is in the set to catch. **The reply text
   never lands, in any form** — not quoted, not paraphrased, and not in a commit message.

## Grade the gist, diagnose with clauses

Live, nobody reads a reply clause by clause: people take in the gist and answer the gist.
A grader that scores clause coverage teaches the practitioner to answer every clause in
turn, which is a test-taking strategy, and a bloated one. So the two jobs are split:

- **The gist is what gets scored.** Before grading, name in one line what the other
  person's message most put on the table: usually a feeling, sometimes a request,
  sometimes a crossing. Then name what the reply, taken as a whole, would leave them with.
  The grade is whether the second met the first.
- **A dropped clause counts only when it carried the gist, or a crossing.** Otherwise
  leaving a clause unanswered is fine, and often better. A short reply that meets the one
  thing that mattered beats a thorough one. A clause carrying a soft test still counts for
  Detection when the feeling is elsewhere: a slide-by is a miss whatever the gist.
- **The contrast that keeps this from swinging too far.** A short, easy yes to a request to
  slow down, with the fear stated in that request left unmentioned, *passes*. The easy yes
  is the answer to the fear, and naming the fear would enlarge it. A warm reply to a
  sincere aside that answers its fact and misses the clause saying the evening matters to
  her *fails* (`./dating-frame/calibration.md` entry 15), because that clause was the gist.
- **Clause-reading stays, as the diagnosis.** For this profile the clause that gets
  filtered out before it reaches attention is the affect clause, inbound and outbound. When
  the gist missed, point at the clause that carried it, so that kind of clause becomes the
  noticeable part of what he hears. It is never a checklist he should run.
- **The live check.** Phrase tier 1 as what the gist should have held, then give the one
  question that works mid-conversation: *what is she (he, they) feeling right now?*
- **Text weighs words more than speech.** A working rule, not an evidenced claim: a text is
  reread, sometimes shown to friends, and has no face to soften it, so wording carries more
  there. In speech the gist, tone and timing carry it, plus any single loaded word, about
  identity or feeling, which sticks. Weigh lexical findings (register transfer) to match:
  a tax in a spoken scenario unless the word changes the gist.

Added 2026-11-26, after the practitioner reported that a long run of clause-level grades
had taught him to answer clause by clause to score well. That is the known gap the
dating-frame drill recorded, observed in effect rather than predicted.

## The ceiling

Text drills train recognition and having a reply ready (rungs 1–2 of `../principles.md`),
not composure under real pressure (rung 3) — that needs `../reps/`. See `../research/`.

## Why this file exists at all

The shared "how to run a drill" procedure lives here rather than in `../DAFNE.md`, so the
always-loaded manifest carries a routing table and the one turn-1 rule, and the procedure
is read at the moment it applies. The *new* part of that shape is a mid-level directory
context sitting between the manifest and a leaf.

Recorded because it is a pattern other groves could inherit, and inheriting it by accident
is worse than adopting it deliberately. Nothing in the engine knows about it — only a
manifest's YAML frontmatter is machine-read, so this is a convention, not a contract. It
has **not** been promoted to the orchestrator's architect layer; if a second grove wants
the same shape, promote it there rather than copying this directory.
