---
title: VerseTrainer
accroche: A LeetCode-inspired training platform dedicated to Verse, the language behind UEFN and Unreal Engine 6. Personal project designed and launched on my own.
ordre: 4
categorie: perso
annee: 2026
moteur: Next.js, TypeScript
plateforme: Web
role: Solo, from the idea to the launch
equipe: Solo
duree: 1 month

apercu: /assets/video/versetrainer-apercu.mp4
video: /assets/video/versetrainer.mp4

resume: >-
  Epic announced that Verse would become the core language of Unreal Engine 6, but no tool made it possible to practice it outside of UEFN. VerseTrainer meets that need with short game-inspired challenges graded instantly in the browser, along with a progressive track for beginners.

  I developed the site with the help of Claude, and a full month of production was needed to reach a truly convincing result.

contributions:
  - "Product design: a bank of numbered challenges in the style of LeetCode, each prompt framed as a gameplay problem (loot, damage, enemy waves), with an explained solution."
  - Development of an interpreter for a subset of the Verse language in TypeScript, running in the browser to grade code without any server.
  - Creation of a learning track made up of lessons, guided exercises and quizzes, complemented by a placement test for those who already know Verse.
  - Implementation of accounts, progress, XP, streaks and the leaderboard.
  - Development of an admin panel to write, check and schedule new challenges.
  - Integration of a Premium plan through Stripe and full translation of the site into English and French.

technos: [Next.js, TypeScript, Monaco Editor, Supabase, Stripe, Vercel]

liens:
  - nom: Visit VerseTrainer
    nom_fr: Voir VerseTrainer
    url: https://versetrainer.dev
---

### Why the site runs its own Verse interpreter

There is no standalone Verse compiler: the language only runs inside UEFN, and Unreal
Engine 6 keeps it inside the editor. That rules out the usual online judge setup, where the
server compiles and runs the code in the real language.

So VerseTrainer ships its own interpreter for the core of the language, `verse-lite`:
a lexer, a parser that builds a syntax tree, and a tree-walking interpreter. It runs in a
Web Worker with a step limit and a timeout, so an infinite loop can't freeze the page.

It covers what really surprises people coming from Blueprint or C++: failure-based control
flow (`?`, `if` in a failure context), the `option` type, arrays and maps, `for` and `loop`,
classes and structs. Fortnite-specific APIs are left out on purpose, since no judge can run
them without UEFN.

The upside is real: no server cost to run code, no security risk from executing user code
on a server, and instant feedback.

### Project structure

- A monorepo with two packages: `apps/web` for the Next.js site and `packages/verse-lite` for the interpreter
- Supabase for the database, authentication and row-level security
- Challenges and lessons stored in the database and managed from the admin panel
- Deployed on Vercel
