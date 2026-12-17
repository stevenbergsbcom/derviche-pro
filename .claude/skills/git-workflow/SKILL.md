---
name: git-workflow
description: Workflow Git du projet. À utiliser avant tout commit, push, merge ou création de branche, quand l'utilisateur dit "commit", "push", "merge", "PR" ou "release", quand on prépare une feature ou un correctif à intégrer, et avant de modifier un fichier qui peut contenir un secret.
---

# Git workflow

## Règles absolues

1. **Jamais de commit direct sur `main`.**
2. **Jamais de merge sur `main` sans accord explicite de l'utilisateur pour CE
   commit.** Un "go merge" passé ne vaut pas pour les commits suivants.
3. **Chercher les secrets avant chaque commit** (commande ci-dessous).
4. **Aucun fichier d'environnement ajouté**, sauf `.env.example`.
5. **Pas de `git add -A` à l'aveugle.** Lister les fichiers explicitement.
6. **Pas de `git push --force`** sans `--with-lease`, et jamais sur `main`.
7. **Pas de `git rm`, de `git reset --hard` ni de `git clean`** sans
   confirmation explicite.

## Recherche de secrets

Avant `git commit`, sur ce qui est indexé :

```bash
git diff --cached | grep -nE 'sk-ant-|eyJhbGc|ghp_|github_pat_|sb_secret_|(^|[^A-Za-z0-9_])re_[A-Za-z0-9]{20,}|password[[:space:]]*=' || echo "OK"
```

Si la commande renvoie des lignes, les lire une à une : un nom de variable
n'est pas un secret, une valeur en est un.

Motifs à bloquer :
- `sk-ant-` (clé Anthropic)
- `eyJhbGc` suivi d'une longue chaîne (JWT, dont la clé `service_role` Supabase)
- `sb_secret_` (clé secrète Supabase)
- `ghp_`, `github_pat_` (jetons GitHub)
- `re_` suivi d'une longue chaîne (clé Resend), jetons Vercel
- mots de passe et clés privées en clair

Si un secret apparaît : **STOP**. Ne pas commiter, prévenir l'utilisateur,
proposer de passer la valeur en variable d'environnement.

Vérifier une fois en début de projet que les fichiers d'environnement sont
bien ignorés :

```bash
git check-ignore .env.local && echo "OK : ignoré" || echo "PROBLÈME : pas dans .gitignore"
```

## Convention de commits

Format : `<type>: <description en français à l'impératif présent>`

- Types : `feat`, `fix`, `chore`, `docs`, `refactor`, `perf`, `ci`.
- Minuscule au début, 72 caractères au plus, pas de point final, pas d'emoji.
- Jamais de tiret cadratin (U+2014) ni demi-cadratin (U+2013) : le tiret
  simple `-`.
- `Co-Authored-By: Claude Code <noreply@anthropic.com>` sur les commits de
  Claude.

Corrects :
- `fix: signup bloque par le middleware sur la route auth`
- `feat: ajoute le filtre par categorie dans la liste`

À corriger :
- `Fix: bug.` (majuscule, point final, description vide de sens)
- `update stuff` (pas de type, anglais, vague)
- `feat: ajout du filtre` (nom au lieu de l'impératif)

## Granularité

Un commit = une unité logique cohérente, qui compile et fonctionne seule.
Idéalement 3 à 10 commits par fonctionnalité. Un commit qui touche 20 fichiers
sans rapport entre eux est mal découpé.

## Cadence de push

Par jalon naturel : migration ou configuration créée, push ; fonctionnalité
complète et validée (lint, types, build), push ; bug trouvé en test, correctif
et push immédiat.

## Checklist avant chaque commit

- [ ] Bonne branche ? (jamais `main`)
- [ ] Recherche de secrets passée sur le diff indexé ?
- [ ] Plus de code de debug (`console.log`, `debugger`, TODO temporaires) ?
- [ ] Message conforme à la convention ?
- [ ] Le commit forme une unité logique ?
- [ ] Tous les fichiers ajoutés sont voulus ? (pas de fichier d'environnement,
      pas de `node_modules`, pas de fichier généré)

## En fin de session

- [ ] Tous les commits ont un message conforme
- [ ] Aucun secret commité
- [ ] `docs/STATUT.md` mis à jour si une fonctionnalité a avancé

## Signaux d'alerte

- Envie de `git push --force` : stop, comprendre pourquoi.
- Commit de 50 fichiers : découper.
- Fichier inconnu dans le diff : vérifier avant d'ajouter.
- Commit parti sur `main` : le signaler tout de suite, ne pas pousser.
- Merge sur `main` sans signal explicite : stop, demander.

## Branches de ce projet : `dev` et `main` seulement

Pas de branche de fonctionnalité, pas de pull request. On travaille sur `dev`,
on merge en fast-forward sur `main` après l'accord explicite de l'utilisateur.

- `main` : production.
- `dev` : intégration. Chaque push peut déclencher une preview à montrer au
  client.

### Travail courant

```bash
git checkout dev && git pull --ff-only origin dev
# travailler, commiter par unités logiques
git add fichier1 fichier2 && git commit -m "feat: ..."
# vérifier la santé du code (lint, types, build ou tests selon le projet)
git push origin dev
```

### Merge `dev` vers `main`

**Demande explicite de l'utilisateur requise. Jamais en autonomie.**

```bash
git checkout main
git merge --ff-only dev   # fast-forward uniquement
git push origin main
git checkout dev
```

Si `--ff-only` échoue, `main` a divergé de `dev` : stop, comprendre, ne pas
forcer.

## Pour ce projet

Ce bloc prime sur les sections génériques ci-dessus quand elles divergent.

- **Merge `dev` vers `main` : commit de merge, pas de fast-forward.** Tout
  l'historique de `main` est fait de merges `--no-ff` avec un message
  `merge: <résumé>` :
  ```bash
  git checkout main
  git merge --no-ff dev -m "merge: <résumé du changement>"
  git push origin main
  git checkout dev
  ```
- **Format des commits** : le scope est d'usage, `type(scope): description`
  (ex. `fix(pwa): ...`, `docs(statut): ...`, `feat(reservations): ...`).
- **Un push sur `main` déploie la production** (Vercel, www.derviche-pro.fr).
- **Avant un push** : `npm run type-check && npm run lint && npm run build`.
- **Avant un merge sur `main`** :
  - si le changement contient une migration, Steven l'a appliquée à la main
    et l'a confirmé (Claude ne l'exécute jamais) ;
  - la documentation utilisateur est à jour dans le même commit
    (`CLAUDE.md`, « Documentation utilisateur ») ;
  - `docs/STATUT.md` est à jour.
- **À ne jamais commiter** : `.claude/settings.local.json` ;
  `supabase/.temp/cli-latest` (fichier suivi que la CLI Supabase modifie
  toute seule : le restaurer avec `git checkout -- supabase/.temp/cli-latest`).
- La branche `feature/database-schema` date de décembre 2025 et est déjà
  dans `main` : ce n'est pas un modèle de travail.

> À COMPLÉTER : ce que déclenche un push sur `dev` (preview Vercel ou non).
