# Architecture Transcal Logistique

## Stack technique

| Couche | Technologie |
|---|---|
| Backend | PHP 8.4, Symfony 6.4, Doctrine ORM 3.6, API Platform 4.2 |
| Frontend | React 18.3, TypeScript 5.8, TanStack React Query 5.66, AG Grid 35.1, Vite 5.4, React Router 6 |
| Base de données | PostgreSQL 18.2 |
| PDF | dompdf 3.1 |
| Excel | phpoffice/phpspreadsheet 5.5 |
| Auth | lexik/jwt-authentication-bundle 2.18 |
| CORS | nelmio/cors-bundle 2.6 |

---

## Architecture backend

### Couches

```
Requête HTTP
    ↓
Controller (Symfony) / ApiResource (API Platform)
    ↓
Service applicatif (Application/Service/)
    ↓
PaletteStockManager (point d'entrée unique pour les mutations stock)
    ↓
Repository (requêtes Doctrine spécialisées)
    ↓
Entité (modèle de domaine)
    ↓
PostgreSQL
```

### Structure des dossiers

```
src/
├── ApiResource/        # Déclarations API Platform (@ApiResource)
├── ApiState/           # Providers API Platform (filtres, pagination)
├── Application/
│   ├── DTO/            # Data Transfer Objects (inputs)
│   └── Service/        # Services métier
├── Controller/         # Controllers Symfony REST
│   ├── Commande/       # Workflow commandes
│   ├── Monitoring/     # KPIs et journal
│   ├── Preparation/    # Interface préparation
│   ├── Quai/           # Réception et expédition
│   ├── Regulation/     # Régulation stock
│   ├── Security/       # Logout
│   ├── Stock/          # Stock et produits
│   ├── Tiers/          # Clients et fournisseurs
│   └── Tracabilite/    # Journal et historique palette
├── DataFixtures/       # Données de test
├── Entity/             # Entités Doctrine
├── EventSubscriber/    # ApiExceptionSubscriber
├── Exception/          # BusinessRuleViolation
├── Repository/         # Requêtes spécialisées
├── Security/           # JWT, providers
└── Web/                # Middleware (headers sécurité)
```

### Entités principales

| Entité | Rôle |
|---|---|
| `Produit` | Référentiel produits (référence, EAN, libellé) |
| `Lot` | Lot de fabrication lié à un Produit |
| `Palette` | Unité de stock physique — statuts : `QUAI`, `EN_STOCK`, `PREPAREE`, `EXPEDIEE`, `ANNULEE` |
| `Emplacement` | Adresse de stockage physique |
| `BonDeReception` | Groupement de palettes reçues d'un fournisseur |
| `BonDeLivraison` | Document d'expédition |
| `Commande` | Commande client — statuts : `OUVERTE`, `EN_PREPARATION`, `PRETE_A_EXPEDIER`, `EXPEDIEE`, `ANNULEE` |
| `LigneCommande` | Ligne d'une commande (produit × quantité palettes) |
| `Tiers` | Client ou fournisseur |
| `FournisseurRegle` | Règles de validation reception par fournisseur |
| `Employe` | Utilisateur interne |
| `MouvementStock` | Ledger immuable des variations de stock |
| `CommandeHistorique` | Historique des transitions d'état de commande |
| `AuditChangelog` | Audit générique des modifications d'entités |
| `StockPageLog` | Trace des actions utilisateur sur les pages Quai et Stock |
| `RegulationStock` | Brouillon ou application d'une régulation de stock |

### Services applicatifs clés

| Service | Responsabilité |
|---|---|
| `PaletteStockManager` | **Point d'entrée unique** pour toute mutation de `quantiteDisponible` (verrou pessimiste SELECT FOR UPDATE) |
| `ReceptionWorkflowService` | Cycle BDR : création, ajout palette (QUAI), rangement (EN_STOCK), retrait |
| `CommandeWorkflowService` | Cycle commande : création, préparation, scan palette, livraison, annulation |
| `RegulationStockService` | Régulation : brouillon, application, annulation commande avec restock |
| `ProduitFifoSelectionService` | Sélection FIFO des palettes pour une commande |
| `ExcelReceptionParser` | Parse les fichiers `.xlsx` de réception (colonnes A–G) |
| `StockService` | Vues stock/produit/lot pour l'API |
| `MonitoringService` | KPIs, agrégats pour le tableau de bord |
| `TraceabilityService` | Journal unifié, historique palette |
| `StockSyntheseService` | Synthèse stock par client |
| `PdfRenderer` | Génération PDF (BL, BDR via dompdf) |
| `FournisseurRegleValidator` | Validation des règles fournisseur lors de la réception |

---

## Architecture frontend

### Structure des dossiers

```
frontend/src/
├── api/
│   ├── endpoints/       # Fonctions d'appel API par domaine
│   └── http/            # client.ts, errors.ts
│
├── shared/
│   ├── components/      # DataGridTable (AG Grid wrapper)
│   ├── hooks/           # useGridInlineEdit
│   └── utils/           # gridEdit.ts, gridColumnVisibility.ts, dateFormat.ts
│
├── features/
│   ├── auth/            # LoginPage
│   ├── home/            # HomePage
│   ├── stock/           # StockPage, SynthesePage, useStockList
│   ├── produits/        # ProduitsPage, useProduitsList
│   ├── lots/            # LotsPage, useLotsList
│   ├── commandes/       # CommandesPage, useCommandes, useCommandesMutations
│   ├── preparation/     # PreparationPage, PreparationCommandePage
│   ├── quai/            # QuaiPage, ReceptionPanel, AddPaletteForm,
│   │                    # BdrHeaderForm, BdrPaletteList, QuaiPaletteRanging,
│   │                    # ExcelImportPanel, useReception, useQuaiCommandes
│   ├── tiers/           # TiersPage, TiersReglePage, useTiersList
│   ├── documents/       # BonLivraisonPage, BonDeReceptionPage
│   ├── monitoring/      # MonitoringPage
│   └── tracabilite/     # TracabiliteActionsPage, TracabilitePalettePage
│
└── App.tsx
```

### Flux de requête

```
Composant React
    ↓
useQuery / useMutation (React Query — cache + invalidation)
    ↓
Fonction API (api/endpoints/*.ts)
    ↓
fetch() avec credentials: 'include' (cookie JWT)
    ↓
Backend Symfony
```

### Patterns frontend

#### Édition inline AG Grid — `useGridInlineEdit<T>`
Orchestre validation → appel API → mise à jour silencieuse → rollback sur erreur.

```typescript
const onCellValueChanged = useGridInlineEdit<Row>({
  onValidateAndComputePayload: (field, oldVal, newVal) => ({ isInvalid, payload }),
  onUpdateRow: async (rowId, payload) => updateField(rowId, payload),
  isInternalRowUpdateRef,
  onError: setEditError,
});
```

Utilisé sur : ProduitsPage, LotsPage.

#### Strategy Map (StockPage)
Pour les pages avec validation complexe multi-colonnes :

```typescript
const STOCK_EDIT_COMPUTERS: Record<string, EditComputer> = {
  [COLUMN_IDS.numeroPalette]: ({ newNumeric }) => ({
    isInvalid: Number.isNaN(newNumeric),
    payload: { numeroPalette: newNumeric },
  }),
  // ...
};
```

#### Requêtes bulk (pas de N+1)

```php
// Un seul appel pour N produits
$stocks = $repo->getStockTotalsByProduitIds($ids); // 1 requête
foreach ($produits as $p) {
    $stock = $stocks[$p->getId()] ?? 0;
}
```

---

## Gestion des erreurs

`ApiExceptionSubscriber` mappe les exceptions en réponses JSON :

| Exception | Code HTTP |
|---|---|
| `BusinessRuleViolation` | 422 (avec `code` métier) |
| `InvalidArgumentException` | 422 |
| `NotFoundHttpException` | 404 |
| `AccessDeniedException` | 403 |

Format 422 :

```json
{
  "violations": [
    { "propertyPath": "champ", "message": "Message d'erreur.", "code": "code_metier" }
  ],
  "status": 422
}
```

---

## Journalisation métier

4 tables complémentaires.

| Table | Rôle |
|---|---|
| `mouvement_stock` | Ledger immuable de toutes les variations de stock |
| `commande_historique` | Historique des transitions d'état des commandes |
| `audit_changelog` | Audit générique des créations/modifications/suppressions |
| `stock_page_log` | Trace légère des actions utilisateur (quai, stock) |

---

## Règles métier importantes

- **FIFO obligatoire** : toutes les commandes sélectionnent les palettes par ordre FIFO via `ProduitFifoSelectionService`.
- **Pas de picking** : seul `TYPE_PALETTE_ENTIERE` est supporté sur les lignes de commande.
- **Mutations stock via `PaletteStockManager` uniquement** : ne jamais appeler `$palette->setQuantiteDisponible()` directement.
- **Tiers toujours requis** : toute commande a un `commandePar` (Tiers ou Employé) et un destinataire.

---

Dernière mise à jour : **Mars 2026**
