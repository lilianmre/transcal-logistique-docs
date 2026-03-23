# Sécurité — Transcal Logistique

## Résumé

- **JWT HttpOnly Cookie** — token `BEARER`, non accessible par JavaScript
- **CORS** restreint aux domaines approuvés en production
- **HTTPS** obligatoire en production
- **Validation** systématique côté backend (Symfony Constraints + `BusinessRuleViolation`)
- **Headers sécurité** : X-Frame-Options, CSP, X-Content-Type-Options…
- **Verrou pessimiste** : toute mutation de stock passe par `PaletteStockManager` (SELECT FOR UPDATE)

---

## Authentification — JWT HttpOnly Cookie

**Flux** :
1. `POST /api/login` → le backend génère un JWT
2. Le JWT est posé en cookie `BEARER` (HttpOnly, SameSite=Lax)
3. Le cookie est envoyé automatiquement à chaque requête (`credentials: 'include'`)
4. Le backend valide le JWT via `SecurityProvider`

**Avantages** :
- Résistant au XSS (JavaScript ne peut pas lire le cookie)
- Stateless (pas de session serveur)

**Durée de vie** : 1 heure par défaut. Pas de refresh token automatique — l'utilisateur se reconnecte.

---

## Rôles

| Rôle | Périmètre |
|---|---|
| `ROLE_ADMIN` | Accès total |
| `ROLE_MANAGER` | Accès total sauf admin système |
| `ROLE_GESTION_COMMANDES` | Création et gestion des commandes |
| `ROLE_GESTION_QUAI` | Réception et expédition au quai |
| `ROLE_AGENT_QUAI` | Lecture et actions quai (sans gestion avancée) |
| `ROLE_USER` | Accès de base (lecture stock, produits) |

Les tiers (clients/fournisseurs) se connectent via `POST /api/tiers/login` et ont accès à leur périmètre uniquement.

---

## Validation des entrées

### Backend — Symfony Constraints

```php
class Produit {
    #[Assert\NotBlank]
    #[Assert\Length(min: 1, max: 100)]
    private string $reference;
}
```

### Règles métier — `BusinessRuleViolation`

```php
throw BusinessRuleViolation::fromCode('fournisseur_requis');
// → 422 { violations: [{ propertyPath: '', message: '...', code: 'fournisseur_requis' }] }
```

### Contraintes DB (PostgreSQL CHECK)

Les invariants critiques sont également garantis au niveau base de données :
- `quantiteDisponible >= 0`
- `quantite > 0` dans `mouvement_stock`
- EAN ou référence obligatoire sur `Produit`
- Dates cohérentes sur les lots

---

## CORS

```yaml
# config/packages/nelmio_cors.yaml
nelmio_cors:
  defaults:
    allow_credentials: true
    allow_origin: ['%env(CORS_ALLOW_ORIGIN)%']
    allow_methods: ['GET', 'OPTIONS', 'POST', 'PUT', 'PATCH', 'DELETE']
    allow_headers: ['Content-Type', 'Authorization', 'X-Entry-Token', 'X-CSRF-Token']
    expose_headers: ['Link', 'X-Total-Count']
    max_age: 3600
  paths:
    '^/api': null
```

En développement : `CORS_ALLOW_ORIGIN=http://localhost:5173`
En production : restreindre au domaine Transcal uniquement.

---

## Headers de sécurité

Appliqués via `src/Web/SecurityHeadersMiddleware.php` :

| Header | Valeur | Objectif |
|---|---|---|
| `X-Frame-Options` | `DENY` | Anti-clickjacking |
| `X-Content-Type-Options` | `nosniff` | Anti-MIME sniffing |
| `X-XSS-Protection` | `1; mode=block` | XSS legacy |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | Contrôle referrer |
| `Permissions-Policy` | `geolocation=(), microphone=()` | Restriction API navigateur |
| `Content-Security-Policy` | report-only en dev, enforce en prod | Anti-XSS |

---

## Mitigations OWASP

| Vecteur | Mitigation |
|---|---|
| **SQL Injection** | Doctrine ORM (requêtes préparées), pas de requêtes SQL brutes |
| **XSS** | Cookie HttpOnly, CSP, pas de `dangerouslySetInnerHTML` sans sanitization |
| **CSRF** | JWT + SameSite cookie (pas de session traditionnelle) |
| **Auth bypass** | JWT signature vérifiée, expiration courte, rate limiting login |
| **Path traversal** | Routes API explicites, pas de service de fichiers dynamique |
| **Injection de données** | `BusinessRuleViolation` + Constraints Symfony + CHECK DB |

---

## Checklist production

### P0 — Critique
- [ ] HTTPS activé (certificat SSL valide)
- [ ] `JWT_SECRET_KEY` / `JWT_PUBLIC_KEY` générés et sécurisés (jamais en clair dans git)
- [ ] `DATABASE_URL` en env var (jamais hardcodé)
- [ ] `CORS_ALLOW_ORIGIN` restreint au domaine de production
- [ ] CSP en mode `enforce` (pas `report-only`)
- [ ] `APP_ENV=prod`, `APP_DEBUG=0`
- [ ] `php bin/console doctrine:schema:validate` OK

### P1 — Haute priorité
- [ ] Rate limiting sur `POST /api/login` et `POST /api/tiers/login`
- [ ] Backups PostgreSQL automatisés et testés
- [ ] Logs centralisés configurés
- [ ] Monitoring d'uptime actif

### P2 — Implémentation post-stage
- [ ] WAF (Web Application Firewall)
- [ ] Audit OWASP Top 10 complet
- [ ] Tests de pénétration réguliers

---

## Gestion des secrets

```bash
# .env.local (jamais commité)
DATABASE_URL="postgresql://postgres:PASSWORD@127.0.0.1:5432/transcal_logistique"
JWT_SECRET_KEY=%kernel.project_dir%/config/jwt/private.pem
JWT_PUBLIC_KEY=%kernel.project_dir%/config/jwt/public.pem
JWT_PASSPHRASE=<passphrase>
```

Générer les clés JWT :
```bash
php bin/console lexik:jwt:generate-keypair
```

---

## Audit & logging

Chaque action significative est tracée dans les 4 tables de journalisation (`mouvement_stock`, `commande_historique`, `audit_changelog`, `stock_page_log`).

Logs applicatifs Symfony :
```
var/log/prod.log  (rotation quotidienne)
```

---

## Incident response

1. **Détection** : monitoring ou audit log
2. **Confinement** : invalider les JWT (changer `JWT_PASSPHRASE`), bloquer l'IP
3. **Investigation** : `grep "ERROR\|CRITICAL" var/log/prod.log`
4. **Remédiation** : patch, redéploiement
5. **Notification** : informer les utilisateurs concernés

---

Dernière mise à jour : **Mars 2026**
