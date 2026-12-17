---
name: code-audit
description: Use this skill when reviewing or auditing code without modifying it. Triggers include "review ce code", "audite", "vérifie ce que j'ai fait", "qu'est-ce qui ne va pas", "code review", "PR review", or when the user wants feedback before merging/deploying. Also use proactively after Claude Code has implemented a complex feature, to validate the work before commit. Do NOT use this skill to fix problems found (use refactor or feature work for that). The output is a STRUCTURED REPORT, not modifications to code.
---

# Code Audit

## Principe fondamental

**Un audit identifie les problèmes, il ne les corrige pas.** Le résultat d'un audit est un rapport structuré, pas un diff de modifications. Cela permet à l'utilisateur de décider quoi faire (corriger maintenant, plus tard, ignorer).

## Quand utiliser ce skill

### Bons cas d'usage
- Avant de merger une PR ou pousser sur prod
- Après que Claude Code a implémenté une feature complexe
- Pour évaluer la qualité d'un fichier ou module spécifique
- Avant un commit avec changements significatifs
- Pour vérifier qu'un refactor n'a pas introduit de problèmes

### Mauvais cas d'usage
- Pour faire un fix rapide (utiliser feature work directement)
- Sur du code de prototype jetable (overkill)
- Pour des changements triviaux (typo, rename)

## Workflow d'audit

### Étape 1 : Comprendre le scope
- Quels fichiers/changements auditer ? (diff PR ou fichiers spécifiques)
- Est-ce du code production ou prototype ?
- Y a-t-il des contraintes spécifiques (sécurité, perf, accessibilité) ?

### Étape 2 : Lire les fichiers concernés
- Lire **dans leur intégralité** chaque fichier modifié
- Identifier le contexte (Server Component ? Route Handler ? Helper ?)
- Comprendre l'intention avant de juger

### Étape 3 : Appliquer les checklists
Charger les checklists pertinentes selon le type de code :
- **Tout code** : checklist qualité dans `references/quality-checklist.md`
- **Code touchant aux données ou auth** : checklist sécurité dans `references/security-checklist.md`
- **Pages et composants Next.js** : voir aussi le skill `nextjs-app-router-patterns` s'il est installé
- **Migrations et droits de la base** : skills `supabase-migrations` et `rls-security-checklist` s'ils sont installés

### Étape 4 : Produire le rapport (voir format ci-dessous)

### Étape 5 : Rappeler la commande native
À la fin du rapport, mentionner :
> "Pour un audit de sécurité automatique complémentaire, tu peux lancer `/security-review` directement dans Claude Code."

## Format du rapport

Toujours structurer le rapport avec ces sections, dans cet ordre :

```markdown
# Audit du <fichier/PR>

## Résumé
- Fichiers analysés : N
- 🔴 Bloquants : N
- 🟠 Importants : N
- 🟡 Suggestions : N
- ✅ Points positifs : N

## 🔴 Bloquants (à corriger avant merge)
[Sécurité, bugs critiques, données exposées]

## 🟠 Importants (à corriger rapidement)
[Bugs probables, dette technique significative, perf]

## 🟡 Suggestions (à considérer)
[Améliorations de lisibilité, optimisations mineures]

## ✅ Points positifs
[Bonnes pratiques observées - important pour ne pas démotiver]

## Recommandations
[2-3 actions concrètes ordonnées]
```

## Niveaux de sévérité (à utiliser cohéremment)

### 🔴 BLOQUANT
- Faille de sécurité (XSS, SQLi, secret en dur, RLS désactivée)
- Bug qui casse la feature
- Données utilisateur exposées
- Build cassé
- Régression sur fonctionnalité existante

### 🟠 IMPORTANT
- Bug probable dans un cas limite (null, empty array)
- Performance dégradée mesurable (N+1, requête manquante d'index)
- Validation côté serveur manquante
- Gestion d'erreur absente sur opération critique
- Dette technique qui va s'aggraver

### 🟡 SUGGESTION
- Lisibilité (nommage, structure)
- Duplication mineure
- Optimisation marginale
- Convention non respectée mais sans impact
- Test manquant sur cas non critique

### ✅ POSITIF (oui, c'est important)
- Validation Zod appliquée
- RLS configurée correctement
- Nommage explicite
- Découpage en composants pertinents
- Gestion d'erreur propre

## Format des findings individuels

Chaque finding doit avoir :

```markdown
### 🔴/🟠/🟡 [Catégorie] Titre court
**Fichier** : `path/to/file.ts:42`
**Problème** : Description en 1-2 phrases
**Pourquoi c'est un problème** : Conséquence concrète
**Suggestion** : Comment corriger (sans le faire)
```

Exemple :
```markdown
### 🔴 [Sécurité] Service role key utilisée côté client
**Fichier** : `app/compte/page.tsx:15`
**Problème** : Le client Supabase admin (service_role) est importé dans un Client Component.
**Pourquoi c'est un problème** : La service_role bypass RLS et donne accès admin total. Si elle se retrouve dans le bundle client, tout utilisateur peut lire/modifier toutes les données.
**Suggestion** : Déplacer cette logique dans un Route Handler côté serveur, ou utiliser le client Supabase standard (anon key + RLS).
```

## Garde-fous

### Ne pas
- ❌ Modifier le code (c'est un audit, pas un refactor)
- ❌ Lister 50 issues mineures et noyer les vraies
- ❌ Critiquer le style sans bénéfice (formatage déjà fait par Prettier)
- ❌ Inventer des problèmes pour "remplir" le rapport
- ❌ Être condescendant ou dur (tone collaboratif)
- ❌ Lister un point positif générique vide ("le code compile" n'est pas un compliment)

### Faire
- ✅ Citer le fichier et la ligne exacts
- ✅ Expliquer la conséquence concrète, pas juste "c'est mal"
- ✅ Proposer une direction de fix sans coder
- ✅ Reconnaître les bonnes pratiques (vrais positifs, pas du remplissage)
- ✅ Prioriser par sévérité
- ✅ Limiter le rapport aux problèmes réels (un audit avec 0 finding est valide si le code est bon)

## Pour ce projet

À charger en plus des checklists génériques. Le détail est dans `CLAUDE.md` :
ne pas le recopier ici, y renvoyer.

### Rôles et droits
Cinq rôles : `super-admin`, `admin`, `professional`, `company`, `externe`
(`CLAUDE.md`, « Rôles utilisateurs », « Middleware et protection » et
« Politiques RLS clés »). Pour chaque changement, vérifier ce que chacun voit
et peut faire :
- `externe` : seulement les spectacles qui lui sont assignés
  (`user_show_assignments`), pas d'accès à `/admin/lieux`, `/admin/compagnies`
  ni `/admin/utilisateurs`.
- `company` : seulement ses spectacles, check-in seulement si
  `hosted_by = 'company'`, jamais de lecture ni d'écriture des notes internes.
- `createAdminClient` (clé `service_role`) : côté serveur uniquement.

### Règles métier
`CLAUDE.md`, « Règles métier importantes » : réservations (1 à 10 places,
réservation guest avec `user_id = NULL`), accueil (`hosted_by`), rôle company,
soft delete (`deleted_at`, `disabled_at`). Identifiants Zoho : « Champs IDs
CRM Zoho ».

### Anti-patterns
Les huit de `CLAUDE.md`, « Anti-patterns à éviter ».

### Base de données et migrations
- Les skills `supabase-migrations` et `rls-security-checklist` du kit ne sont
  pas installés : le projet a sa propre numérotation
  (`supabase/migrations/NNN_*.sql`) et un modèle à cinq rôles.
- Claude n'exécute jamais une migration. Steven l'applique à la main, avant le
  merge du code qui en dépend : elle doit donc rester compatible avec le code
  déjà en production.
- Ne pas réécrire une fonction SQL (`CREATE OR REPLACE`) à partir d'une
  ancienne version : repartir de la dernière migration qui la définit. La
  migration 130 a dû réparer une régression de ce type sur
  `create_admin_reservation`.

### Documentation utilisateur
Un changement visible dans l'admin, la PWA d'accueil ou les pages publiques
sans article MDX mis à jour dans le même commit est un bloquant avant merge
sur `main` (`CLAUDE.md`, « Documentation utilisateur »).

### Contrôles
`npm run type-check && npm run lint && npm run build`, lint à zéro
avertissement. Le projet n'a pas de framework de test.

### Textes
Interface en français. Toujours « professionnel », jamais « programmateur ».
