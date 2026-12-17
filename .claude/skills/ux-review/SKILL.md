---
name: ux-review
description: Revue UX courte d'une page, d'un formulaire ou d'un parcours avant livraison. Verdict, 3 a 5 constats classes, changements concrets, risques d'accessibilite, tri effort / gain calcule sur le code. A lancer sur toute nouvelle page ou liste, tout nouveau formulaire, et sur demande (« revue UX de … », « qu'est-ce qui cloche sur cette page »).
---

# Revue UX

Grille courte, inspiree des heuristiques de Nielsen, de WCAG 2.1 AA et d'une matrice effort / gain,
adaptee au projet. Le but n'est pas d'epuiser les cadres mais de trouver ce qui compte, dire pourquoi,
et proposer le plus petit ensemble de changements. Les audits complets (Nielsen, WCAG, cognitive
walkthrough) sont des skills separees, a utiliser en rotation, par exemple une fois par trimestre.

## Quand

- Avant de livrer une nouvelle page, une nouvelle liste ou un nouveau formulaire.
- Sur demande explicite. Ne pas la declencher sur un correctif d'une ligne.

## Entrees a reunir avant de juger

1. La page rendue en dev local sur un compte de test : desktop, 375 px, et chaque theme du projet.
2. L'arbre d'accessibilite (outil de lecture de page du navigateur) : noms des controles, `aria-sort`, regions live, labels.
3. Le code du composant : etats vides, chargement, erreur ; filtres et leurs valeurs par defaut ;
   colonnes ; libelles dans chaque langue du projet.
4. Ce qu'une revue precedente a deja regle sur cette page, pour ne pas le refaire.

## Grille

Ne citer que ce qui revele un vrai probleme.

- **Etat visible** : l'utilisateur sait-il ou il est, ce qui est filtre, ce qui charge, ce qui a
  reussi ? Un filtre par defaut ne doit pas passer pour un filtre actif. Les compteurs suivent-ils la
  vue courante ?
- **Langage** : mots de l'utilisateur, vocabulaire du client,
  jamais deux mots pour une meme idee (« Tout » / « Tous »).
- **Reconnaissance** : la valeur d'un filtre ferme dit-elle de quel filtre il s'agit ? Rien a retenir
  d'un ecran a l'autre.
- **Controle** : annuler, fermer, revenir, defaire ; dialogue qui reste ouvert pendant l'attente.
- **Prevention et recuperation** : erreurs inline au niveau du champ, confirmation avec compteur pour ce
  qui se perd.
- **Minimalisme** : un seul bandeau a la fois ; pas de colonne vide par defaut ; pas de glyphe sans
  sens a la place d'un vide ; hierarchie qui survit au test du plissement d'yeux.
- **Efficacite** : tri au clavier, filtres conserves (URL ou preferences), raccourcis.
- **Accessibilite** : nom accessible de chaque champ hors placeholder ; `aria-label` sur les boutons
  icone ; contraste 4,5:1 dans chaque theme (mesurer, ne pas estimer) ; cibles 32 px ; focus
  visible ; region live pour les compteurs.
- **Mobile** : 375 px sans debordement horizontal du document, tableau dans un conteneur qui defile.
- **Textes** : toutes les langues du projet dans le meme commit, pluriels geres, aucune phrase qui promet un comportement
  que le code ne fait pas.

## Sortie

```markdown
**Verdict :** solide | a retravailler | risque

**Constats** (3 a 5, du plus grave au plus leger, chacun avec le fichier et la ligne)
1. [Constat] : [pourquoi ca compte pour l'utilisateur]

**Changements proposes** (concrets, avec le fichier)
1. …

**Risques d'accessibilite** (seulement s'il y en a, mesures a l'appui)

**Tri effort / gain** (effort juge sur le code, pas a l'estime)
| Constat | Effort | Gain | Verdict |

**Audit complet a envisager** (seulement si un critere de la section suivante est rempli :
la commande a taper et la raison, en une ligne)
```

Regles : pas de score sur cinq, pas de « a ameliorer » sans dire quoi, pas de constat sans preuve
(capture, mesure ou ligne de code). Dire ce qui est bien fait en une ligne. Ne rien corriger pendant
la revue : le rapport d'abord, la decision ensuite.

## Quand proposer un audit complet

Les trois audits complets ne se lancent qu'a la main, et l'utilisateur ne pense pas a les lancer.
C'est a cette revue de les lui proposer : une ligne, la commande a taper, la raison. Ne jamais les
lancer soi-meme. Ne proposer que ceux qui sont installes dans le projet, et un seul a la fois.

| Critere | Commande a proposer |
|---|---|
| La page appartient a un lot d'ecrans termine, ou la revue trouve des constats dans plus de trois rubriques de la grille | `/nielsen-heuristics-audit` |
| La page ouvre ou termine un parcours cle (inscription, premiere creation, paiement, prise en main) | `/cognitive-walkthrough` |
| La page est publique, ou la revue releve un risque d'accessibilite | `/wcag-accessibility-audit` |

Si aucun critere n'est rempli, ne rien ajouter au rapport.

## Pour ce projet

- **Compte de test** : à compléter plus tard. Aucun compte de test n'est
  documenté dans le dépôt (`supabase/seed/` est vide). Les droits changent
  l'écran : il en faut un par rôle (`admin`, `externe`, `company`,
  `professional`).
- **Écrans et supports** : admin (`/admin`, surtout sur ordinateur), PWA
  d'accueil (`/accueil`, sur téléphone le jour du spectacle : 375 px en
  priorité), catalogue public et réservation, tableau de bord compagnie
  (`/company`).
- **Utilisateurs** : pas techniciens. Aucun terme technique à l'écran.
- **Langue** : français uniquement.
- **Thèmes** : couleurs réglables dans `/admin/preferences`, section
  Apparence (`src/lib/theme/`). Le mode sombre n'est pas proposé aux
  utilisateurs : la revue porte sur le thème clair seulement, malgré les
  variables `.dark` de `globals.css`.
- **Vocabulaire du client** :
  - « professionnel », jamais « programmateur » ;
  - « spectacle », « compagnie », « lieu » (menu « Lieux », table `venues`) ;
  - « représentation » et « créneau » désignent tous deux un `slot` : un même
    écran n'emploie pas les deux ;
  - « accueil » pour le check-in ;
  - menu admin : Tableau de bord, Réservations, Statistiques, Spectacles,
    Lieux, Compagnies, Professionnels, Utilisateurs, Système, Aide.
- **Composants maison** : primitives shadcn/ui dans `src/components/ui/`,
  formulaires React Hook Form + Zod, toasts Sonner. Dans
  `src/components/admin/` : `crm-id-input`, `search-input`, `empty-state`,
  `error-state`, `loading-state`, `delete-confirm-dialog`, `status-badge`.
- **Aide en ligne** : un écran modifié a un article dans
  `src/app/admin/aide/content/`. Vérifier que le texte de l'article décrit
  encore ce que montre l'écran.
