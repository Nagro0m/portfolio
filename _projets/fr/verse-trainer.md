---
title: VerseTrainer
accroche: Une plateforme d'entraînement inspirée de LeetCode, dédiée à Verse, le langage d'UEFN et d'Unreal Engine 6. Projet personnel conçu et mis en ligne seul.
role: Solo, de l'idée à la mise en ligne
equipe: Solo
duree: 1 mois

resume: >-
  Epic a annoncé que Verse deviendrait le langage central d'Unreal Engine 6, mais aucun outil ne permettait de s'y entraîner en dehors d'UEFN. VerseTrainer répond à ce besoin avec des défis courts inspirés du jeu vidéo, corrigés instantanément dans le navigateur, ainsi qu'un parcours progressif pour les débutants.

  J'ai développé le site avec l'aide de Claude, et un mois complet de production a été nécessaire pour aboutir à un résultat réellement concluant.

contributions:
  - "Conception du produit : une banque de défis numérotés à la manière de LeetCode, dont chaque énoncé est présenté comme un problème de gameplay (butin, dégâts, vagues d'ennemis), accompagné d'une solution expliquée."
  - Développement d'un interpréteur d'une partie du langage Verse en TypeScript, exécuté dans le navigateur afin de corriger le code sans serveur.
  - Création d'un parcours d'apprentissage composé de leçons, d'exercices guidés et de quiz, complété par un test de niveau pour ceux qui connaissent déjà Verse.
  - Mise en place des comptes, de la progression, de l'XP, des séries et du classement.
  - Développement d'un panneau d'administration permettant de rédiger, vérifier et planifier de nouveaux défis.
  - Intégration d'une offre Premium via Stripe et traduction complète du site en anglais et en français.
---

### Pourquoi le site a son propre interpréteur Verse

Il n'existe pas de compilateur Verse autonome : le langage ne tourne que dans UEFN, et
Unreal Engine 6 le garde dans l'éditeur. Impossible donc de faire comme les juges en ligne
classiques, où le serveur compile et exécute le code dans le vrai langage.

VerseTrainer embarque donc son propre interpréteur du cœur du langage, `verse-lite` :
un lexer, un parser qui construit l'arbre syntaxique, et un interpréteur qui le parcourt.
Il tourne dans un Web Worker avec une limite de pas et un délai maximum, pour qu'une boucle
infinie ne bloque jamais la page.

Il couvre ce qui surprend vraiment quand on vient de Blueprint ou du C++ : le contrôle par
échec (`?`, `if` dans un contexte d'échec), le type `option`, les tableaux et les maps,
`for` et `loop`, les classes et les structs. Les API propres à Fortnite sont volontairement
laissées de côté, puisqu'aucun juge ne peut les exécuter sans UEFN.

L'intérêt est réel : aucun coût serveur pour exécuter le code, aucun risque de sécurité lié
à l'exécution de code inconnu sur un serveur, et un retour instantané.

### Organisation du projet

- Un monorepo avec deux paquets : `apps/web` pour le site Next.js et `packages/verse-lite` pour l'interpréteur
- Supabase pour la base de données, l'authentification et la sécurité au niveau des lignes
- Les défis et les leçons sont stockés en base et gérés depuis le panneau d'administration
- Déployé sur Vercel
