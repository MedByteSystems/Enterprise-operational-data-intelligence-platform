# EODIP · Pilotage des ventes, des achats et des livraisons

[English](README.en.md) · [Installation](#installation) · [Pipeline Python](run_pipeline.py) · [Contrôles qualité](src/validation/validate_pipeline.py) · [Schéma en étoile](docs/images/star-schema.svg)

EODIP (*Enterprise Operational Data Intelligence Platform*) regroupe six fichiers CSV dans un entrepôt PostgreSQL. Le tableau de bord Power BI permet de comparer les ventes et les achats dans le temps et d’identifier les fournisseurs qui cumulent les retards de livraison les plus longs.

## Résultats sur données synthétiques

Après nettoyage, le jeu de démonstration contient **98 315 ventes et 19 646 achats**. Le rapport suit sept indicateurs, dont le taux de livraisons en retard et le retard moyen. Ces chiffres proviennent de données fictives.

![Tableau de bord Power BI présentant les ventes, les achats, le classement des produits et les retards par fournisseur](docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png)

## Du fichier CSV au tableau de bord

| Étape | Traitement | Code |
| --- | --- | --- |
| Ingestion | Charger dans PostgreSQL les fournisseurs, les produits, les clients, les entrepôts, les achats et les ventes. | [Import CSV](src/ingestion/load_raw.py) |
| Préparation | Uniformiser les valeurs, supprimer les doublons et vérifier les références. | [Transformation](src/transformation/build_staging.py) |
| Modélisation | Construire deux tables de faits et cinq dimensions pour les dates, les produits, les entrepôts, les clients et les fournisseurs. | [Entrepôt de données](src/warehouse/build_dwh.py) |
| Restitution | Créer les vues utilisées par Power BI pour les ventes, les achats et la logistique. | [Vues SQL](src/bi/build_bi.py) |
| Validation | Détecter les tables ou vues vides, les valeurs critiques manquantes et les relations incohérentes. | [Contrôles](src/validation/validate_pipeline.py) |

[Architecture du projet](docs/images/architecture.svg) · [Schéma de l’entrepôt](docs/images/star-schema.svg)

## Installation

Installer Git, Python et Docker avec Compose. Power BI Desktop sert à explorer le rapport de façon interactive.

**Utiliser une base de développement isolée.** Le pipeline remplace les tables du projet et reconstruit les vues. Le générateur écrit six fichiers CSV dans `data/raw/`. Conserver les données à préserver hors du dossier de démonstration.

### 1. Préparer le projet

```bash
git clone https://github.com/MedByteSystems/Enterprise-operational-data-intelligence-platform.git
cd Enterprise-operational-data-intelligence-platform
python -m venv .venv
```

Activer l’environnement avec `.\.venv\Scripts\Activate.ps1` dans PowerShell ou `source .venv/bin/activate` sous Linux ou macOS.

```bash
python -m pip install -r requirements.txt
```

Copier `.env.example` dans un fichier `.env` à la racine du projet. Vérifier que les paramètres PostgreSQL correspondent à la [configuration Docker Compose](docker-compose.yml). Les scripts Python utilisent le port local **5433**. Garder les identifiants hors de Git.

### 2. Démarrer PostgreSQL et préparer les données

```bash
docker compose up -d
docker compose exec postgres pg_isready -U postgres
```

Attendre que PostgreSQL accepte les connexions. Si les six fichiers d’entrée manquent, exécuter le [générateur de données synthétiques](src/data_generation/generate_data.py) avant le lancement du pipeline.

```bash
python src/data_generation/generate_data.py
```

### 3. Exécuter le pipeline et vérifier les résultats

```bash
python run_pipeline.py
```

Le message `EODIP PIPELINE COMPLETED SUCCESSFULLY` confirme la fin du traitement. Pour relancer uniquement les contrôles, exécuter `python src/validation/validate_pipeline.py`.

Retirer les filtres dans Power BI et comparer les totaux du rapport aux résultats de la requête suivante. Les volumes dépendent du jeu de données utilisé.

```sql
SELECT
  (SELECT COUNT(*) FROM dwh.fact_sales) AS sales,
  (SELECT COUNT(*) FROM dwh.fact_purchases) AS purchases;
```

Power BI consulte les vues `bi.vw_sales_performance`, `bi.vw_purchase_performance` et `bi.vw_supply_chain_performance`. Arrêter la base locale avec `docker compose down` après utilisation.

## Périmètre

Le pipeline traite les données par lots. Les fichiers contiennent les achats et les ventes. En l’absence de mouvements de stock et de relevés d’inventaire, le tableau de bord ne calcule pas les quantités disponibles en entrepôt.
