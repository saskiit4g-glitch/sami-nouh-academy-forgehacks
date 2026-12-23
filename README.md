# Sami Nouh Academy — ForgeHacks December 2026

> 🚧 **Work in progress during the hackathon week** — features are being
> added daily until submission on Dec 26. This is a live build, not a
> final product.

**Judge demo:** https://saskiit4g-glitch.github.io/sami-nouh-academy-forgehacks/?demo=judge

## The problem

Saudi school students study from a fixed curriculum, but generic AI tutors
hallucinate: they invent explanations, answer questions from outside the
student's grade and syllabus, and need internet access plus a paid API key.
A student who cannot tell a confident invention from a real explanation
learns the wrong thing — and a student with no budget or weak connectivity
gets nothing at all.

## What this is

Sami Nouh Academy is a Flutter learning app built around original lessons
mapped to the Saudi curriculum. For ForgeHacks we added a **smart teacher
that never invents**:

- **Every explanation shows its source.** Answers are retrieved (BM25) from
  the academy's own original lesson text, and the exact source passage,
  lesson name, and concept are displayed with the answer.
- **Out-of-curriculum questions are refused, explicitly.** If a question is
  not covered by the student's grade curriculum, the teacher says so instead
  of guessing. (Try asking about the ideal gas law as a grade-11 student —
  it is refused; Newton's third law is answered from the mutual-gravitation
  passage in the student's own gravity lesson.)
- **Mastery is computed, not claimed.** A Bayesian Knowledge Tracing (BKT)
  model tracks each concept; the diagnostic journey, colour mastery map,
  spaced review queue, and confidence calibration all read from it.
- **No internet, no API key, no account.** Everything runs on-device with
  local algorithms. The judge demo seeds a demo grade-11 student locally —
  no personal data, no keys.

## Judge journey (2 minutes)

Open the demo link above (`?demo=judge`) and you land in the Study Hub as a
demo grade-11 student with partial mastery already seeded:

1. **Diagnostic** — 10 questions across subjects. Answer one wrong: you get
   the named misconception behind the distractor you picked, the common
   mistake, and the source passage from the lesson.
2. **Mastery map** — weak / growing / mastered concepts, weakest first,
   plus confidence calibration (confident vs. not-confident accuracy).
3. **Review queue** — concepts due today, ordered by decayed mastery, each
   with a check question from the same concept.
4. **Smart teacher** — ask something inside the curriculum (answered with
   its source) and something outside it (refused).
5. **Path tab** — a game-style path map (lesson / training / game / review /
   checkpoint nodes) for the student's grade only: 34 lessons, 8 subject
   books. No other grades leak in.
6. **Whiteboard tab** — one step at a time ("one thread" interface): the
   drawing first, one clear Next button, no text-to-speech, nothing else
   competing for the student's eye.

## Honest declaration: before vs. during the hackathon

ForgeHacks rules require stating what existed before the event. Here it is,
plainly:

**Existed before the hackathon (not hackathon work):**
- Sami Nouh Academy itself: 93 original lessons / 1,271 multiple-choice
  questions in total across the whole app — secondary school 1,053 +
  Qudurat aptitude 156 + Tahsili 62 (not the entire Saudi curriculum, and
  not one grade: the demo grade, 2nd secondary, has 34 lessons / 477
  questions). Every question is tagged with a concept explained in its
  lesson.
- The base smart-teacher layer, built on the morning of 2026-12-20 before
  the official build start (20:00 Riyadh): per-concept BKT mastery tracking,
  local BM25 search over the lessons, and next-lesson recommendation.

**Built during the hackathon (2026-12-20 → 2026-12-27):**
- 10-question diagnostic journey ending in a colour mastery map, with
  named-misconception distractors, common-mistake feedback, and source
  passages shown on every wrong answer.
- Spaced concept review queue with forgetting decay (BKT-F style).
- Declared-parameter simulation evaluating BKT prediction vs. a naive
  baseline (AUC 0.7546 vs. 0.7267; simulated data, a sanity check — not
  evidence of real-student impact, and we say so).
- Strict grade isolation on every surface, subject books for all 8 subjects
  of the student's grade, correct fraction/exponent rendering.
- "One thread" interface: one-step whiteboard, lesson thread, 3-second
  motion-only game introductions with no written instructions.
- Confidence calibration, full question audit, and this judge demo.
- Content expansion (2026-12-23): +1,488 new original questions authored
  from the curriculum concepts explained in each lesson (16 per lesson,
  every question concept-tagged and retrieval-audited: 2,742/2,759 return
  their own lesson first, 2,759/2,759 within top hits), bringing the app
  to 93 lessons / 2,759 questions (secondary 2,253 + Qudurat 364 +
  Tahsili 142; demo grade 2nd secondary: 34 lessons / 1,021 questions).
  Honest scope: this is selected core topics, not the entire Saudi
  curriculum (estimated need ~10,620 questions; see declaration ledger).
- Saudi secondary track selection (general / CS & engineering / health &
  life / sharia / business): the student picks a track at onboarding and
  sees only that track's subjects on every surface; 1st secondary is the
  common year with all subjects.

## Notes on this repository

This repository contains the compiled web build of the judge demo only — not
the academy's source code. All lesson content is original. Third-party PDF
links were removed from the public demo. CanvasKit is bundled locally in
this repository (no CDN); the demo is self-contained and works offline
after first load.

Built by Sami Nouh, a Saudi secondary-school student, for ForgeHacks
December 2026 (AI + Education track).
