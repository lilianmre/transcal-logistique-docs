# TRANSCAL LOGISTIQUE — Système d'Information Logistique

![PHP](https://img.shields.io/badge/PHP-8.4-blue)
![Symfony](https://img.shields.io/badge/Symfony-6.4-black)
![API Platform](https://img.shields.io/badge/API%20Platform-4.2-success)
![React](https://img.shields.io/badge/React-18.3-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-18.2-336791)

Application WMS (Warehouse Management System) pour TRANSCAL : réception, stock, expédition, commandes, traçabilité.

---

## Documentation

| Document | Public | Contenu |
|---|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Lead dev, architecte | Stack, patterns, entités, services |
| [docs/API.md](docs/API.md) | Frontend, intégrateurs | Tous les endpoints, auth, exemples |
| [docs/SECURITE.md](docs/SECURITE.md) | DevSecOps | JWT, CORS, CSRF, checklist prod |

---

## Authentification

- Login interne (employé) : `POST /api/login` — body `{ matricule, password }`
- Login tiers (client/fournisseur) : `POST /api/tiers/login` — body `{ email, password }`
- Cookie JWT `BEARER` (HttpOnly, SameSite) — envoyé automatiquement
- Token d'entrée pour opérations sensibles : `GET /api/security/entry-token` → header `X-Entry-Token`

---

## Fonctionnalités

| Module | Description |
|---|---|
| Stock | Gestion des palettes, édition inline, synthèse par client |
| Produits / Lots | Référentiel produits et lots, édition inline |
| Réception (Quai) | BDR, ajout palettes, import Excel, rangement en stock |
| Expédition (Quai) | Commandes PRETE_A_EXPEDIER, création BL, historique du jour |
| Commandes | Cycle de vie complet (création → préparation → livraison) |
| Préparation | Interface scan palette, validation commande |
| Régulation stock | Brouillon → ajustement de stock |
| Traçabilité | Journal unifié, historique palette |
| Monitoring | KPIs, journal des actions (ROLE_ADMIN/MANAGER) |
| Tiers | Clients, fournisseurs, règles fournisseur |
| Documents | PDF BL et BDR |

---

Dernière mise à jour : **Mars 2026**
