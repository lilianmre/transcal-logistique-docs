# API Transcal Logistique

## Base URL

- Développement : `http://localhost:8000/api`
- Documentation interactive : `GET /api/docs` (Swagger UI)

---

## Authentification

### Connexion employé interne

```http
POST /api/login
Content-Type: application/json

{ "matricule": "EMP001", "password": "secret" }
```

### Connexion tiers (client/fournisseur)

```http
POST /api/tiers/login
Content-Type: application/json

{ "email": "client@example.com", "password": "secret" }
```

Le backend pose un cookie `BEARER` (JWT, HttpOnly, SameSite). Toutes les requêtes suivantes doivent inclure `credentials: 'include'` (fetch) ou `withCredentials: true` (axios).

### Déconnexion

```http
POST /api/logout
```

### Token d'entrée (opérations sensibles)

```http
GET /api/security/entry-token
→ Header à ajouter : X-Entry-Token: <token>
```

---

## Codes HTTP

| Code | Signification |
|---|---|
| `200` | Succès |
| `201` | Création réussie |
| `204` | Succès sans contenu |
| `400` | Requête invalide |
| `401` | Non authentifié |
| `403` | Accès refusé |
| `404` | Ressource introuvable |
| `409` | Conflit (ex: BDR non vide) |
| `422` | Violation règle métier ou validation |
| `500` | Erreur serveur |

Format erreur 422 :

```json
{
  "violations": [
    { "propertyPath": "champ", "message": "Description.", "code": "code_metier" }
  ],
  "status": 422
}
```

---

## Stock & Palettes

### Lister les palettes (API Platform)

```http
GET /api/stock/palettes
GET /api/stock/palettes?produitId=1
GET /api/stock/palettes?lotId=5
```

Réponse `hydra:member[]` — champs : `id`, `numeroPalette`, `ean`, `reference`, `libelleProduit`, `lot`, `quantiteInitiale`, `quantiteDisponible`, `statut`, `emplacement`.

### Modifier une palette

```http
PATCH /api/stock/palettes/{id}
Content-Type: application/merge-patch+json

{ "quantiteDisponible": 90, "statut": "EN_STOCK" }
```

### Synthèse stock par client

```http
GET /api/stock/synthese
GET /api/stock/synthese?clientId=12
```

---

## Produits

```http
GET    /api/produits
GET    /api/produits?produitId=1
GET    /api/produits/{id}
POST   /api/produits
PATCH  /api/produits/{id}
DELETE /api/produits/{id}
```

Body POST :
```json
{
  "libelle": "Produit A",
  "ean": "1234567890123",
  "reference": "PROD-001",
  "description": "...",
  "quantiteParPaletteNormale": 80,
  "fournisseurId": 12
}
```

Champs PATCH acceptés : `ean`, `reference`, `libelle`, `description`, `actif`, `quantiteParPaletteNormale`, `fournisseurId`, `codeChangementPrevu`, `typeRef`, `stockMini`, `stockMaxi`, `uniteMesure`.

---

## Lots

```http
GET    /api/lots
GET    /api/lots?produitId=1
GET    /api/lots/{id}
POST   /api/lots
PATCH  /api/lots/{id}
DELETE /api/lots/{id}
```

Body POST :
```json
{
  "produitId": 1,
  "codeLot": "LOT-2026-001",
  "dateFabrication": "2026-03-01",
  "dateExpiration": "2026-12-31",
  "actif": true
}
```

---

## Réception (Quai) — `/api/reception`

Rôles requis : `ROLE_GESTION_QUAI`, `ROLE_AGENT_QUAI`, `ROLE_ADMIN` ou `ROLE_MANAGER`.

### Créer un Bon de Réception

```http
POST /api/reception/bdr
{ "fournisseurId": 5, "dateReception": "2026-03-20T08:00:00+01:00", "numeroDocument": "BL-EXT-001", "quai": "Q1", "camion": "AA-123-BB" }
→ 201 : { id, fournisseurId, fournisseurNom, dateReception, numeroDocument, palettesCount, quantiteTotal, quai, camion }
```

### Récupérer un BDR avec ses palettes

```http
GET /api/reception/bdr/{id}
→ { ...bdr, receptionnePar, palettes: [...] }
```

### Ajouter une palette à un BDR

```http
POST /api/reception/bdr/{id}/palettes
{ "produitId": 3, "codeLot": "LOT-2026-001", "quantite": 80, "numeroPalette": 42, "dateFabrication": "2026-01-01", "dateExpiration": "2026-12-31" }
→ 201 : { ...palette, warnings: [] }
```

Palette créée en statut `QUAI`.

### Import batch (depuis Excel parsé)

```http
POST /api/reception/bdr/{id}/palettes/batch
{ "palettes": [{ "codeIdentifiant": "PROD-001", "codeLot": "LOT-001", "quantite": 80 }, ...] }
→ 201 : { created: [...], errors: [...] }
```

`codeIdentifiant` peut être EAN ou référence produit.

### Annuler un BDR vide

```http
DELETE /api/reception/bdr/{id}
→ 204 si vide, 422 code bdr_non_vide si des palettes existent
```

### Retirer une palette d'un BDR

```http
DELETE /api/reception/bdr/{bdrId}/palettes/{paletteId}
→ 204
```

### Lister les palettes en attente de rangement (statut QUAI)

```http
GET /api/reception/quai-palettes
→ [{ id, numeroPalette, statut, quantite, produitLibelle, codeLot, emplacementCode, bdrId, ... }]
```

### Lister les emplacements disponibles

```http
GET /api/reception/emplacements-libres
→ [{ code, zone }]
```

### Ranger une palette (QUAI → EN_STOCK)

```http
POST /api/reception/palettes/{id}/ranger
{ "emplacementCode": "A-01-01" }
→ palette mise à jour (statut EN_STOCK)
```

Si `emplacementCode` est omis, le premier emplacement libre est attribué automatiquement.

### Import Excel — prévisualisation

```http
POST /api/reception/import-excel
Content-Type: multipart/form-data
Champs: file (.xlsx/.xls), fournisseurId (optionnel)
→ { rows: [...], hasErrors: bool }
```

### Télécharger le template Excel

```http
GET /api/reception/template-excel?fournisseurId=5
→ .xlsx (colonnes adaptées aux règles du fournisseur)
```

### Liste tous les BDR (page Documents)

```http
GET /api/reception/bons-reception
→ [{ ...bdr }] (BDR ayant au moins 1 palette, tri desc)
```

### Historique réception du jour

```http
GET /api/reception/historique
→ [{ ...bdr, receptionnePar }]
```

---

## Quai — Expédition — `/api/quai`

Rôles requis : `ROLE_GESTION_QUAI`, `ROLE_AGENT_QUAI`, `ROLE_ADMIN` ou `ROLE_MANAGER`.

### Commandes prêtes à expédier

```http
GET /api/quai/commandes
→ [{ id, dateCommande, statut, commandeParNom, destinataireNom, totalPalettes, totalColis }]
```

### Expédier une commande entière

```http
POST /api/quai/commandes/{id}/expedier
{ "quaiDepart": "Q2", "numCamion": "BB-456-CC" }
→ 201 : { id, statut, quaiDepart, numCamion, bonLivraisonId, numeroDocument }
```

### Lister les palettes d'une commande

```http
GET /api/quai/commandes/{id}/palettes
→ [{ id, numeroPalette, statut, produitLibelle, codeLot, quantite, emplacementCode }]
```

### Expédier une palette individuelle

```http
POST /api/quai/palettes/{paletteId}/expedier
{ "commandeId": 7, "quaiDepart": "Q2", "numCamion": "BB-456-CC" }
→ { paletteId, statut, commandeTerminee, bonLivraison: { bonLivraisonId, numeroDocument } | null }
```

Si toutes les palettes de la commande sont expédiées, le BL est créé automatiquement.

### Historique expéditions du jour

```http
GET /api/quai/historique
→ [{ bonLivraisonId, numeroDocument, dateLivraison, clientNom, commandeId, quaiDepart, numCamion, nbPalettes, quantiteTotal, expedePar }]
```

---

## Commandes — `/api/commandes`

Rôles requis : `ROLE_GESTION_COMMANDES`, `ROLE_ADMIN` ou `ROLE_MANAGER` (employés internes uniquement).

### Créer une commande

```http
POST /api/commandes/create
{ "commandeParId": 1, "destinataireId": 12, "commentaire": "Urgent", "lignes": [{ "produitId": 3, "nbPalettes": 2 }] }
→ 201 : { id }
```

### Mettre à jour l'en-tête

```http
POST /api/commandes/{id}/update-header
{ "commandeParId": 1, "destinataireId": 15, "commentaire": "Modifié" }
```

### Ajouter une ligne

```http
POST /api/commandes/{id}/lines/add
{ "produitId": 3, "nbPalettes": 2, "commentaire": "..." }
→ { success, lineId }
```

### Scanner une palette (préparation)

```http
POST /api/commandes/{id}/scan-palette
{ "paletteId": 42 }
→ { success, paletteId, numeroPalette, statut }
```

### Livrer (créer le BL)

```http
POST /api/commandes/{id}/livrer
→ 201 : { success, bonLivraisonId, numeroDocument, dateLivraison }
```

### Annuler une commande

```http
POST /api/commandes/{id}/cancel
{ "commentaire": "Raison annulation" }
→ { success, commandeCancelled, cancelledLineIds, blockedPreparedLineIds, preparedPaletteCount }
```

### Remettre des palettes préparées en stock (commande)

```http
POST /api/commandes/{id}/restock-prepared
{ "emplacementCode": "A-01-01" }
→ { success, commandeId, restockedPaletteIds, remainingPreparedPaletteCount }
```

### Actions sur une ligne de commande

```http
# Annuler une ligne
POST /api/commande-lignes/{lineId}/cancel
{ "reason": "...", "forceOnFifoViolation": false }

# Remettre les palettes préparées en stock (ligne)
POST /api/commande-lignes/{lineId}/restock-prepared
{ "emplacementCode": "A-01-01", "emplacementsParPalette": { "42": "B-02-01" } }

# Libérer les palettes réservées (ligne)
POST /api/commande-lignes/{lineId}/delete-reserved

# Prévisualiser les destinations de restock
GET /api/commande-lignes/{lineId}/restock-destination-check

# Modifier la quantité palettes d'une ligne
POST /api/commande-lignes/{lineId}/update-quantity
{ "nbPalettes": 3 }
```

---

## Régulation stock — `/api/regulation`

```http
# Lister les régulations
GET /api/regulation

# Créer un brouillon
POST /api/regulation/create
{ "paletteId": 42, "typeAjustement": "AJUSTEMENT", "quantite": 10, "raison": "Correction inventaire" }

# Appliquer un brouillon
POST /api/regulation/{id}/apply

# Annuler un brouillon
POST /api/regulation/{id}/cancel
```

---

## Préparation — `/api/preparation`

```http
# Commandes EN_PREPARATION pour la préparation
GET /api/preparation/commandes

# Détail d'une commande en préparation
GET /api/preparation/commandes/{id}
```

---

## Traçabilité — `/api/tracabilite`

```http
# Journal unifié (4 sources)
GET /api/tracabilite/journal?limit=500

# Historique d'une palette (par ID ou numéro)
GET /api/tracabilite/palette/{id}
```

---

## Monitoring — `/api/monitoring`

Rôles requis : `ROLE_ADMIN` ou `ROLE_MANAGER`.

```http
# KPIs et statistiques
GET /api/monitoring

# Journal des actions
GET /api/monitoring/actions
```

---

## Tiers — `/api/tiers`

```http
# Liste des tiers (clients + fournisseurs)
GET /api/tiers
GET /api/tiers/{id}

# Règles fournisseur
GET /api/tiers/{id}/regle
POST /api/tiers/{id}/regle
PATCH /api/tiers/{id}/regle
```

---

## Identité utilisateur connecté

```http
GET /api/me
→ { id, nom, prenom, matricule, roles }
```

---

## Documents PDF

```http
# PDF d'un Bon de Livraison
GET /api/bons-livraison/{id}/pdf

# PDF d'un Bon de Réception
GET /api/bons-reception/{id}/pdf
```

---

## FIFO — sélection des palettes pour une commande

```http
# Prévisualiser les palettes FIFO pour une ligne
GET /api/commandes/fifo-preview?produitId=3&nbPalettes=2
```

---

## Exemples cURL

### Connexion

```bash
curl -c cookies.txt -X POST http://localhost:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{"matricule":"EMP001","password":"secret"}'
```

### Lister les produits

```bash
curl -b cookies.txt http://localhost:8000/api/produits
```

### Créer un BDR

```bash
curl -b cookies.txt -X POST http://localhost:8000/api/reception/bdr \
  -H "Content-Type: application/json" \
  -d '{"fournisseurId":5,"dateReception":"2026-03-20T08:00:00+01:00","quai":"Q1"}'
```

### Ranger une palette

```bash
curl -b cookies.txt -X POST http://localhost:8000/api/reception/palettes/42/ranger \
  -H "Content-Type: application/json" \
  -d '{"emplacementCode":"A-01-01"}'
```

---

Dernière mise à jour : **Mars 2026**
