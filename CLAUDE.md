# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Nature du repo

Application Symfony 8 **Forge Board** : un kanban **lecture seule** qui scanne les `docs/story/` de repos suivant le workflow forge (cf. `docs/vision.md`) et projette chaque story en carte.

Le plugin Claude Code `forge`, dont cette application projette les artefacts, vit dans un dépôt séparé : `gabrielmustiere/forge` (marketplace + site public [forge.mustiere.fr](https://forge.mustiere.fr)). Ne rien éditer ici qui relève du plugin.

DA : design system **« Nova · Midnight »** (voir `DESIGN.md`) — thème sombre dense inspiré de Linear, accent iris. Tokens dans `assets/styles/app.css` (bloc `@theme`), point d'entrée unique du re-thème.

## Principes de travail

**Réfléchir avant de coder** : énoncer les hypothèses, exposer les tradeoffs, demander en cas d'ambiguïté plutôt que choisir en silence.
**Simplicité d'abord** : le minimum de code qui résout le problème, rien de spéculatif, aucune abstraction pour un usage unique.
**Modifications chirurgicales** : ne toucher que ce que la demande impose, respecter le style existant, ne pas refactorer ce qui n'est pas cassé.
**Le code d'abord, le commentaire en dernier recours** : un commentaire ne se justifie que si l'info ne peut pas vivre dans le code (contrainte externe, raison d'un choix non évident, invariant hors typage). Ce qu'un nom ou une signature dit déjà ne se commente pas. Pas de commentaire de section, pas de paraphrase, pas de docblock qui répète les types.
**Piloté par l'objectif** : transformer chaque tâche en critère vérifiable (« corriger le bug » → « écrire un test qui le reproduit, puis le faire passer »).

## Stack

- PHP 8.5+ (`declare(strict_types=1)` partout), SQLite (`var/data.db`), Symfony 8.0, Symfony Messenger (Doctrine)
- Frontend : Tailwind CSS 4, Stimulus, Symfony UX (Live Components, Turbo, Icons), Flowbite 4
- Tests : PHPUnit 13 + Playwright (E2E)
- Qualité : PHPStan level 10 + PHP-CS-Fixer
- AI : serveur MCP `symfony-ai-mate` configuré dans `mate/` ; extensions maison dans `App\Mate\` (`mate/src/`)

## Commandes

Toutes les commandes PHP passent par `symfony` CLI — jamais `php` directement.

```bash
make init                                 # Installation complète (deps + DB + fixtures)
make serve                                # Serveur Symfony (Mailpit : docker compose up -d)
make db-reset                             # Reset DB complet (drop + migrate + fixtures)
symfony console make:migration            # Après modif d'une entité
make phpunit                              # PHPUnit (Unit + Functional)
make playwright                           # Playwright (E2E)
make quality                              # CS-Fixer + PHPStan + build
make ci                                   # Lint + tests unitaires
```

La QA tourne **en local** : le dépôt n'a pas d'intégration continue.

## Règles critiques

- Fixtures dans `fixtures/` (PSR-4 : `DataFixtures\`) — **PAS** dans `src/DataFixtures/`
- Ne jamais modifier une migration commitée — en créer une nouvelle
- Ne jamais modifier `vendor/`
- Pas de `dump()`, `var_dump()`, `dd()` dans le code commité
- Toute modif de schéma = migration générée par `symfony console make:migration`
- PHPUnit 13 : `createStub()` sans attentes, `createMock()` avec `expects()`
- Playwright : sélecteurs `data-test="..."`, config dans `playwright.config.ts`
- Enums : backed string enums dans `src/Enum/Type/`
- Mailer : classes dédiées dans `src/Mailer/` avec `TemplatedEmail`

## Identifiants de test

- `admin@example.com` / `password` (ROLE_USER)

## Architecture

```
Request → Controller → Service/Manager → Repository → Entity → Response
```

**Interdit** : QueryBuilder hors repository, logique métier dans controller/entity/repository, `new Service()`, entity qui injecte un service.

## Développer le Board avec le workflow forge

Le Board se développe **avec le plugin forge lui-même** (dogfooding) : `/forge:vision`, `/forge:product-backlog`, `/forge:stack` (phase 0, déjà faits → `docs/`), puis les tracks feature/refacto/tech. Pour les recettes framework, s'appuyer sur les skills `symfony:*` de la marketplace `gabrielmustiere/skills` (controllers, doctrine, forms, events, messenger, validation…) — les préférer aux conventions ad hoc.
