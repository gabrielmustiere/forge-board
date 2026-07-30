# Forge Board

**Forge Board** est une application Symfony 8 : un tableau kanban **lecture seule** qui scanne les documents produits par le workflow [forge](https://github.com/gabrielmustiere/forge) (`docs/story/NNN-<f|r|t>-<slug>/`) et projette chaque story en carte le long d'un pipeline visuel — pour répondre en quelques secondes à « où en est le projet X ? ».

Vision complète : [`docs/vision.md`](docs/vision.md). Stack détaillée : [`docs/stack.md`](docs/stack.md).

> Le plugin Claude Code `forge`, dont cette application projette les artefacts, vit dans son propre dépôt : [`gabrielmustiere/forge`](https://github.com/gabrielmustiere/forge) — documentation sur [forge.mustiere.fr](https://forge.mustiere.fr).

## Stack

- **Framework** : Symfony 8.0 / PHP 8.5+ — serveur local via Symfony CLI (proxy HTTPS `*.wip`)
- **Base de données** : SQLite (fichier local, zéro infra)
- **Design system** : « Nova · Midnight » (voir [`DESIGN.md`](DESIGN.md)) — thème sombre dense inspiré de Linear, accent iris. Tokens dans `assets/styles/app.css`
- **Front** : Tailwind CSS 4, Flowbite 4, Symfony UX (Stimulus, Icons, Live Component, Turbo, Toolkit) + AssetMapper
- **Tests** : PHPUnit 13 (Unit + Functional) + Playwright (E2E)
- **Qualité** : PHPStan level 10 + PHP-CS-Fixer
- **Async** : Symfony Messenger (transport Doctrine)
- **E-mails (dev)** : Mailpit

## Prérequis

- [PHP 8.5+](https://www.php.net/), [Composer](https://getcomposer.org/), [Symfony CLI](https://symfony.com/download)
- [Docker](https://www.docker.com/) (uniquement pour Mailpit)
- [Node.js 22+](https://nodejs.org/) (Playwright et Tailwind)

## Démarrer

```bash
make init              # Installation complète (deps PHP/JS + DB + fixtures)
docker compose up -d   # Mailpit (capture des e-mails)
make serve             # Serveur Symfony
```

L'application est accessible sur `https://forge-board.wip` (domaine configurable dans `.symfony.local.yaml` et `.env`).

## Workflow Makefile

| Commande          | Description                                                |
|-------------------|------------------------------------------------------------|
| `make init`       | Installation complète (deps + DB + fixtures)               |
| `make serve`      | Lance le serveur Symfony (arrière-plan)                    |
| `make stop`       | Arrête le serveur Symfony                                  |
| `make db-reset`   | Recrée la base from scratch (drop + migrate + fixtures)    |
| `make migration`  | Génère une migration depuis le diff d'entités              |
| `make phpunit`    | Tests PHPUnit (Unit + Functional)                          |
| `make playwright` | Tests E2E Playwright                                       |
| `make quality`    | CS-Fixer + PHPStan + build                                 |
| `make ci`         | Lint + tests unitaires                                     |

`make help` liste toutes les cibles.

La QA de l'application tourne **en local** : le dépôt n'a pas d'intégration continue.

## Accès aux services

- **Application** : `https://forge-board.wip`
- **Mailpit (UI web)** : http://localhost:8027
- **Base SQLite (dev)** : `var/data.db` (via `sqlite3 var/data.db`)
- **Identifiants de test** : `admin@example.com` / `password`

## Serveurs MCP (Claude Code)

`.mcp.json` configure trois serveurs MCP pour l'assistance IA : **symfony-ai-mate** (profiler, logs, container), **playwright** (automatisation navigateur), **chrome-devtools**.

## Licence

Distribué sous licence [Apache 2.0](LICENSE). © 2026 Gabriel Mustiere.
