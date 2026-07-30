# Changelog

Toutes les modifications notables de ce projet sont documentées dans ce fichier.

Le format est basé sur [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/),
et ce projet adhère au [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Chaque version porte un **titre** et distingue les **évolutions fonctionnelles**
(perceptibles à l'usage) des **évolutions techniques** (internes, outillage, plomberie).

## [Unreleased]

## [1.0.0] - 2026-07-30 — Forge Board dans son dépôt dédié

Forge Board a été développé du 4 au 12 juillet 2026 dans le dépôt de la marketplace
[`gabrielmustiere/forge`](https://github.com/gabrielmustiere/forge), où il partageait la
numérotation de version du plugin (4.1.0 → 6.9.0). Cette 1.0.0 consolide tout ce qui a été
livré durant cette période et ouvre une numérotation propre à l'application. L'historique
détaillé des 9 stories reste lisible dans `docs/story/`.

### ✨ Fonctionnel

- **Forge Board** — application Symfony 8 : un kanban de suivi des stories du workflow forge.
  Stack : Symfony 8 / PHP 8.5, Doctrine + SQLite, Symfony UX (Live Component, Turbo, Stimulus),
  Tailwind 4 + Flowbite 4, PHPUnit 13 + Playwright. Docs : `docs/vision.md`, `docs/stack.md`,
  `docs/adr/0001`.
- **Connexion locale mono-utilisateur** — l'application est protégée derrière une
  authentification : formulaire de login, option « rester connecté », déconnexion.
- **Direction artistique « Nova · Midnight »** — design system sombre de référence (tokens de
  thème, kit de composants Flowbite remappés) pilotant toutes les interfaces.
- **Gestion des projets forge** — déclarer un dépôt à suivre (provider GitHub/GitLab, URL, token
  de lecture chiffré au repos), consulter la liste, ouvrir un projet, éditer l'URL / renouveler le
  token et retirer un projet derrière confirmation. Le token n'est jamais réaffiché ni renvoyé au
  navigateur. Liste en Live Component (suppression sans rechargement) et sélecteur de provider aux
  couleurs de marque.
- **Vérification d'accès et d'éligibilité d'un dépôt** — à la déclaration ou l'édition d'un projet,
  l'application teste l'accès GitHub (token valide, dépôt atteignable) et confirme que le dépôt
  suit le workflow forge avant de l'accepter.
- **Kanban d'un projet forge** — à l'ouverture d'un projet, ses stories sont scannées en direct
  dans le dépôt et projetées en tableau lecture seule ordonné par étape du pipeline, trié par
  numéro décroissant, avec un bandeau « À vérifier ». Un drawer permet de consulter les documents
  markdown de chaque story (pitch, plan…), rendus sanitizés. Aucun état persisté : le tableau est
  recalculé à chaque affichage.
- **Déduction de l'étape d'une story depuis ses fichiers** — l'étape de chaque story
  (pitch → plan → livraison → vérification) est déduite automatiquement des fichiers présents dans
  son dossier `docs/story/`, sans aucune saisie manuelle.
- **Cartes de board enrichies** — les cartes affichent le vrai titre, la date de dernière activité,
  les tags et un badge de livraison (release/commit), lus depuis le `metadata.json` des stories en
  **un seul appel groupé** (GraphQL GitHub, nombre d'appels indépendant du nombre de stories). Le
  drawer expose le changelog consolidé.
- **Filtre par tag et tri par activité** — barre d'outils client-side pour isoler un thème à
  travers le pipeline et réordonner les cartes par date de mise à jour, sans round-trip. Le mur de
  chips a laissé place à un popover recherchable multi-sélection (OR), tags actifs en pills
  retirables ; les colonnes vidées par le filtre se rétrécissent.
- **Colonnes alignées sur le cycle de vie** — le pipeline passe de « Cadrage / Planifié / Review »
  à cinq colonnes : **Idée → Besoin → Cadré → Implémenté → Livré**. Une story qui n'a qu'un
  `brief.md` (idée dégrossie par interview) s'affiche en première colonne au lieu d'atterrir en
  « À vérifier », qui ne contient plus que les dossiers réellement non reconnus et gagne une
  couleur d'anomalie distincte.
- **Clone local du repo d'un projet** — depuis le kanban, un bouton clone (ou met à jour via
  `git pull --ff-only`) le dépôt d'un projet en local, en tâche de fond (job Messenger async), avec
  bascule d'état en direct (Live Component, sans reload). Auth git par `GIT_ASKPASS` (token jamais
  en argv ni dans `.git/config`). Premier maillon du pivot productif.
- **Expression d'un besoin en interview de cadrage** — depuis un projet cloné, l'utilisateur
  exprime un besoin en langage libre ; le skill `feature-interview` tourne en headless
  (`claude -p`, ADR-0002) dans le clone local et mène l'interview tour par tour, ancrée sur le code
  réel. Le `brief.md` produit est présenté pour relecture puis, à validation, poussé sur une
  branche dédiée et ouvert en **PR draft GitHub** (jamais de merge ni d'écriture sur la branche
  principale). Parcours asynchrone, une interview active par projet.
- **Documents du drawer dans l'ordre du workflow** — le drawer listait les documents du plus
  avancé au moins avancé ; il suit désormais la chronologie de production (brief → pitch → plan →
  estimate → review → report), et `brief.md` / `estimate.md` ne tombent plus dans le tri
  alphabétique. L'ouverture automatique porte sur le premier document produit.

### 🔧 Technique

- **Lecteur de dépôt bi-protocole** — le `RepositoryReaderInterface` expose `readStoryMetadata()`
  (lecture groupée du metadata) ; l'implémentation GitHub est bi-protocole REST + GraphQL. Une
  story sans `metadata.json`, ou avec un fichier invalide, dégrade gracieusement vers le slug
  humanisé. `StoryStageMapper` ignore `metadata.json` : la colonne reste déduite des seuls `.md`.
- **Serveur MCP `symfony-ai-mate`** — outillage MCP pour le développement du board (config
  `mcp.json`, worker dédié), complété par des extensions maison dans `App\Mate\` (`mate/src/`).
- **Extraction du dépôt de la marketplace** — l'application quitte
  [`gabrielmustiere/forge`](https://github.com/gabrielmustiere/forge), qui ne conserve que le
  plugin Claude Code et son site public. `README.md`, `CLAUDE.md`, `.gitignore` et `.gitattributes`
  sont recentrés sur l'application seule.
