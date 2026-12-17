# Checklist Qualité

À charger pendant un audit pour évaluer la qualité du code (lisibilité, maintenabilité, performance, conventions).

## Lisibilité

- [ ] **Nommage explicite** : variables et fonctions disent ce qu'elles font
  - ❌ `data`, `temp`, `result`, `process()`
  - ✅ `currentUser`, `validatedInput`, `sortedItems`
- [ ] **Pas d'acronymes obscurs** : sauf ceux du domaine (URL, API, DB)
- [ ] **Pas de commentaires qui répètent le code**
  - ❌ `// increment i` au-dessus de `i++`
  - ✅ `// fix: race condition when n > 1000`
- [ ] **Commentaires pour le "pourquoi", pas le "quoi"**
- [ ] **Fonctions courtes** : > 30 lignes = signal d'alerte
- [ ] **Fichiers raisonnables** : > 300 lignes = signal d'alerte
- [ ] **Niveaux d'indentation** : > 3 niveaux = refactor probable (guard clauses)
- [ ] **Pas de magic numbers** : constantes nommées pour tout chiffre métier

## Architecture et structure

- [ ] **Single Responsibility** : chaque fonction/classe fait UNE chose
- [ ] **Séparation Server/Client (Next.js)** : Server Components par défaut, `'use client'` justifié
- [ ] **Pas de fetch dans `useEffect`** quand un Server Component peut faire le job
- [ ] **API routes minces** : la logique métier est dans `lib/`, pas dans le handler
- [ ] **Types partagés** : pas de duplication entre client et serveur (`types/index.ts`)
- [ ] **Imports organisés** : externes, puis internes (alias `@/`), puis relatifs
- [ ] **Composants découpés** : un composant > 200 lignes = à découper
- [ ] **Pas de logique dans le JSX** : extraire dans des helpers ou hooks

## TypeScript

- [ ] **Pas de `any`** sauf justification explicite (commentaire)
- [ ] **`unknown` + type guards** plutôt que `any` quand le type est inconnu
- [ ] **Types des modèles DB** importés depuis `types/database.ts` (généré)
- [ ] **Types stricts sur les params** : pas de `function foo(x)` sans type
- [ ] **Pas de cast `as`** sauf pour cas légitimes (narrowing après vérif)
- [ ] **Discriminated unions** pour les states multiples (`{ status: 'loading' } | { status: 'success', data } | { status: 'error', error }`)
- [ ] **Returns explicites** sur les fonctions publiques

## Gestion d'erreur

- [ ] **Try/catch sur opérations qui peuvent échouer** : DB, API, parsing
- [ ] **Erreurs typées** : pas juste `Error`, créer des classes ou unions
- [ ] **Messages d'erreur utiles** : pas "Error" mais "Failed to save user: <reason>"
- [ ] **Pas de silent failure** : `catch (e) {}` sans rien faire = bug caché
- [ ] **User feedback** : erreur DB → toast/message côté UI, pas un crash
- [ ] **Logs serveur des erreurs** : `console.error` minimum (Vercel logs)

## React et hooks

- [ ] **Pas de mutation de state** : `state.push(x)` est un bug
- [ ] **Dependencies des hooks correctes** : `useEffect`, `useMemo`, `useCallback`
- [ ] **Pas de `useEffect` pour dériver du state** : utiliser `useMemo` ou calcul direct
- [ ] **Cleanup dans `useEffect`** quand nécessaire (subscriptions, timers)
- [ ] **Keys uniques et stables** sur les listes (pas l'index sauf si liste statique)
- [ ] **Pas de logique dans le render** qui devrait être dans un handler
- [ ] **Pas de `useState` pour data fetched** : utiliser Server Components ou React Query

## Performance

- [ ] **Pas de N+1 queries** : `loop { fetch(item.id) }` est un anti-pattern
- [ ] **Indexes sur les FK et colonnes filtrées** (DB)
- [ ] **Pas de re-renders inutiles** : `React.memo`, `useMemo`, `useCallback` quand mesurable
- [ ] **Pas d'imports inutiles** : tree-shaking respecté
- [ ] **Bundle size raisonnable** : éviter les libs lourdes pour des cas simples
- [ ] **Images optimisées** : `next/image` pas `<img>`
- [ ] **Lazy loading** des composants lourds non visibles initialement

## Tests

- [ ] **Tests sur la logique métier** : helpers, calculs, validations
- [ ] **Pas de tests sur l'implémentation** : tester le comportement, pas comment c'est fait
- [ ] **Tests des cas limites** : null, empty, max, edge dates
- [ ] **Pas de tests qui dépendent d'autres tests** : chacun isolé
- [ ] **Mocks justifiés** : pas mocker tout par défaut

(Si le projet n'a pas encore de tests automatisés, cette section s'applique dès qu'il en a.)

## Convention de nommage

- [ ] **Composants React** : `PascalCase.tsx` (`ProjectCard.tsx`)
- [ ] **Hooks** : `useCamelCase.ts` (`useActiveFilter.ts`)
- [ ] **Helpers** : `camelCase.ts` (`formatDuration.ts`)
- [ ] **Routes API** : `kebab-case` dans le path
- [ ] **Variables et fonctions** : `camelCase`
- [ ] **Constantes** : `UPPER_SNAKE_CASE`
- [ ] **Tables et colonnes DB** : `snake_case`
- [ ] **Types** : `PascalCase`

## Commits et PRs

- [ ] **Format commit** : `<type>: <description impératif présent>`
- [ ] **Pas de tiret cadratin (U+2014) ni demi-cadratin (U+2013)** : le tiret simple (-)
- [ ] **Granularité commit** : 1 commit = 1 unité logique (pas 50 changements)
- [ ] **Pas de `wip`, `fix typo`, `update`** non descriptifs en commits finaux
- [ ] **PR titre = dernier commit ou résumé de la feature**

## Documentation

- [ ] **README à jour** si scripts/setup ont changé
- [ ] **Doc des fonctions complexes** (JSDoc/TSDoc) avec params et examples
- [ ] **Spec dans `docs/`** mise à jour si l'implémentation a divergé
- [ ] **`docs/STATUT.md` à jour** : tâches cochées, décisions notées
- [ ] **Variables d'env documentées** dans `.env.example`

## Accessibilité (a11y)

- [ ] **Boutons interactifs** ont des labels (`aria-label` ou texte)
- [ ] **Images** ont des `alt` (vide pour décoratives, descriptif sinon)
- [ ] **Inputs** ont des `<label>` associés
- [ ] **Contraste** suffisant (vérifier si possible)
- [ ] **Navigation clavier** fonctionnelle (focus visible, tab order)
- [ ] **Pas d'éléments interactifs purement visuels** (`<div onClick>` sans rôle)

## Conventions spécifiques au projet

- [ ] **Aucun tiret cadratin ou demi-cadratin** dans le code ou la doc
- [ ] **`docs/STATUT.md` à jour** après chaque session significative
- [ ] **Skills appliqués** : si la tâche correspond à un skill, il a été lu
- [ ] **Workflow Git respecté** : aucun merge sur `main` sans accord explicite

> À COMPLÉTER : les conventions propres à ce projet (langues, vocabulaire, règles métier).

## Quand un point n'est pas applicable

Marquer `N/A` avec une justification courte. Ne pas masquer un point en disant "pas pertinent" sans expliquer pourquoi.

## Priorisation

Les points de cette checklist ne sont pas tous égaux :
- **Lisibilité, gestion d'erreur, TypeScript** : impactent la maintenance long terme
- **Architecture, perf** : impactent la scalabilité
- **Conventions, doc** : impactent l'onboarding d'autres devs

Pour un audit, prioriser dans cet ordre. Une faute de convention sans impact peut être 🟡, un `any` non justifié sur du code critique peut être 🟠.
