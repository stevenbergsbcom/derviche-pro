# Checklist Sécurité

À charger pendant un audit de code touchant à : auth, données utilisateur, API routes, DB, secrets, formulaires.

## Authentification & Autorisation

- [ ] **Auth vérifiée côté serveur** : chaque API route appelle `auth.getUser()` ou équivalent
- [ ] **Pas de confiance aveugle au client** : ne pas se baser uniquement sur un cookie côté client
- [ ] **Routes protégées côté serveur** : les zones privées (ex. `/admin/*`) sont gardées avant le rendu, pas seulement masquées dans l'interface
- [ ] **Session expirée gérée** : redirect propre si la session est terminée
- [ ] **Permissions vérifiées** : un user ne peut pas accéder aux données d'un autre user (vérifier `user_id = auth.uid()`)
- [ ] **Contrôle du rôle** : les routes d'administration vérifient le rôle côté serveur à chaque appel
- [ ] **Pas de token JWT en localStorage** : utiliser des cookies httpOnly
- [ ] **Logout propre** : invalide la session côté serveur ET côté client

## Validation des inputs

- [ ] **Zod sur toutes les API routes** : `parsed.success` vérifié avant traitement
- [ ] **Schémas stricts** : pas de `z.any()` ou `z.unknown()` sauf justification
- [ ] **Limites de taille** : strings ont des `min`/`max`, arrays ont des `.max()`
- [ ] **Validation côté client ET serveur** : client pour UX, serveur pour sécurité
- [ ] **Pas de confiance aux types TypeScript runtime** : TS check à la compilation, pas à l'exécution
- [ ] **Sanitization XSS** : strings affichées via React (échappement auto), pas via `dangerouslySetInnerHTML`
- [ ] **URLs validées** : `z.string().url()` pour les liens, vérifier les protocoles autorisés
- [ ] **Emails validés** : `z.string().email()` minimum, idéalement validation par envoi

## Secrets

- [ ] **Aucune clé API en dur** : tout dans `.env.local` ou variables Vercel
- [ ] **Pas de NEXT_PUBLIC_ pour les secrets** : `SUPABASE_SERVICE_ROLE_KEY` et toute clé d'API côté serveur uniquement
- [ ] **Service role isolé** : `lib/supabase/admin.ts` utilisé uniquement côté serveur, jamais importé dans Client Component
- [ ] **`.env.local` dans `.gitignore`** : vérifier `git check-ignore .env.local`
- [ ] **Pas de logs de secrets** : `console.log(user)` peut leak des tokens, logger des champs explicites
- [ ] **Erreurs ne révèlent pas la stack** : en prod, masquer les stack traces aux utilisateurs

## Base de données (Supabase)

- [ ] **RLS activée** sur toutes les tables (`enable row level security`)
- [ ] **Policies écrites** pour SELECT, INSERT, UPDATE, DELETE (au minimum SELECT)
- [ ] **`with check` sur INSERT/UPDATE** (pas seulement `using`)
- [ ] **Tests RLS** : un user A ne peut pas lire/modifier les données de B
- [ ] **Service role pas exposé** : utilisé uniquement pour opérations admin légitimes
- [ ] **Pas de SQL en concaténation de strings** : utiliser les méthodes du client Supabase
- [ ] **Foreign keys avec cascade explicite** : `on delete cascade|set null|restrict`
- [ ] **Index sur les colonnes utilisées dans les policies** (perf des `using` clauses)

## Injection

### SQL Injection
- [ ] Pas de concaténation de strings pour construire des requêtes
- [ ] Utiliser `.eq()`, `.match()`, `.in()` du client Supabase
- [ ] Si SQL brut nécessaire (rare), utiliser des paramètres `$1`, `$2`

### XSS (Cross-Site Scripting)
- [ ] Pas de `dangerouslySetInnerHTML` sans sanitization (DOMPurify, sanitize-html)
- [ ] Markdown rendu via `react-markdown` avec config sécurisée
- [ ] User content jamais inséré dans `<script>`, `<style>`, ou attributs `on*`
- [ ] URLs d'utilisateurs validées avant `<a href>` (pas de `javascript:`)

### CSRF
- [ ] Routes mutantes (POST/PATCH/DELETE) protégées contre CSRF
- [ ] Same-Site cookie strict ou Lax
- [ ] Vérification de l'origine pour les actions sensibles

### Command Injection
- [ ] Pas d'`exec()`, `eval()` sur des inputs utilisateur
- [ ] Pas de `child_process.exec` avec des params utilisateur

## API rate limiting et abuse

- [ ] **Routes d'écriture protégées** : aucune route qui modifie des données n'est appelable sans session autorisée
- [ ] **Envoi de fichiers borné** : type et taille vérifiés côté serveur
- [ ] **Tâche planifiée protégée** : la route appelée par le cron vérifie son secret
- [ ] **Timeout** : les requêtes longues ont une limite
- [ ] **Retry avec backoff** : pas de retry agressif qui amplifie l'attaque

## CORS et headers

- [ ] **CORS configuré strictement** : pas `*` en production
- [ ] **CSP** dans `next.config.js` : limite ce qui peut être chargé
- [ ] **X-Frame-Options: DENY** ou `frame-ancestors` dans CSP (anti-clickjacking)
- [ ] **Strict-Transport-Security** activé en prod
- [ ] **X-Content-Type-Options: nosniff**

## Données sensibles

- [ ] **Mots de passe hashés** (bcrypt, Argon2) - Supabase le fait par défaut
- [ ] **Pas de logs de mots de passe ou tokens**
- [ ] **Données personnelles protégées** : emails et coordonnées non publiques ne sont pas exposés à des tiers
- [ ] **Suppression conforme RGPD** : les données peuvent être supprimées sur demande
- [ ] **Données chiffrées en transit** : HTTPS partout
- [ ] **Pas d'envoi de données sensibles par email** (mots de passe en clair, tokens)

## Dépendances

- [ ] **`npm audit`** ou équivalent passé récemment
- [ ] **Dépendances à jour** (au moins versions majeures sans vulnérabilités connues)
- [ ] **Pas de packages abandonnés** (dernière release > 2 ans)
- [ ] **Lock file commité** (`package-lock.json` ou `yarn.lock`)

## Spécifique au projet

> À COMPLÉTER : les risques propres à ce projet (qui lit quoi, qui écrit quoi,
> stockage de fichiers, données sensibles, services tiers).

## Quand un point n'est pas applicable

Marquer `N/A` avec une justification courte. Ne pas masquer un risque réel sous prétexte que c'est "complexe à fixer".

## Note importante

Cette checklist n'est pas exhaustive. Pour un audit de sécurité complet, utiliser également la commande native `/security-review` de Claude Code qui ajoute :
- Détection automatique de SQL injection
- XSS avancé
- Vulnérabilités de dépendances (npm audit)
- Auth flaws complexes
