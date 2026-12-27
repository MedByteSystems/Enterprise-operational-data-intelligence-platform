# EODIP · Pilotage des ventes, des achats et des livraisons

[English](README.en.md) · [Installation](#installation) · [Pipeline Python](run_pipeline.py) · [Contrôles qualité](src/validation/validate_pipeline.py)

## Pourquoi les totaux du mois ne concordent-ils pas ?

En réunion de suivi, la direction commerciale souhaite comparer les ventes aux achats. Le responsable logistique veut savoir quels fournisseurs livrent en retard et quels produits sont concernés. Les réponses sont réparties entre six fichiers qui décrivent les clients, les fournisseurs, les produits, les entrepôts, les ventes et les achats.

Une même référence produit apparaît dans plusieurs ventes et plusieurs achats. Un simple rapprochement peut alors compter une opération plusieurs fois. Une référence inconnue peut aussi faire disparaître une vente lors du calcul par catégorie. **Comment obtenir des indicateurs que les équipes puissent expliquer et vérifier jusqu’à la transaction d’origine ?**

## Un exemple de double comptage

Prenons un exemple simplifié pour le même produit, le même jour et dans le même entrepôt. Deux ventes valent 100 et 150 MAD. Trois achats valent 40, 60 et 80 MAD.

| Méthode | Total des ventes | Total des achats |
| --- | ---: | ---: |
| Relier directement chaque vente à chaque achat | 750 MAD | 360 MAD |
| Additionner chaque famille d’opérations avant le rapprochement | **250 MAD** | **180 MAD** |

Une jointure directe crée six combinaisons. Chaque vente apparaît trois fois et chaque achat deux fois. La [vue SQL de suivi logistique](sql/bi/vw_supply_chain_performance.sql) évite ce biais en calculant séparément les deux totaux par date, produit et entrepôt, puis en les réunissant.

## Les décisions que le tableau de bord permet de préparer

EODIP (*Enterprise Operational Data Intelligence Platform*) automatise le passage des fichiers CSV à un entrepôt de données PostgreSQL, puis à un rapport Power BI.

- **Direction commerciale.** Comparer les montants et les quantités vendues sur une période, puis identifier les catégories et produits qui contribuent à la variation.
- **Achats.** Examiner les montants engagés par fournisseur et les volumes commandés. La [vue des achats](sql/bi/vw_purchase_performance.sql) conserve les dates de commande, de livraison attendue et de réception.
- **Logistique.** Examiner la fréquence des retards et leur durée. Une réception prévue le 10 et effectuée le 13 produit un écart de trois jours. Un retard ponctuel important et des retards fréquents appellent des analyses différentes.

## Résultats sur données synthétiques

Après nettoyage, le jeu de démonstration contient **98 315 ventes et 19 646 achats**. Le rapport suit sept indicateurs, dont le taux de livraisons en retard et le retard moyen. Ces chiffres proviennent de données fictives.

![Tableau de bord Power BI présentant les ventes, les achats, le classement des produits et les retards par fournisseur](docs/images/EODIP_Sales_SupplyChain_Dashboard.png.png)

## Pourquoi séparer les ventes et les achats ?

Une ligne de vente concerne un client, tandis qu’une ligne d’achat concerne un fournisseur. L’entrepôt conserve donc deux tables de transactions, appelées tables de faits. Elles partagent trois axes d’analyse, la date, le produit et l’entrepôt. Les clients et les fournisseurs complètent les cinq dimensions du [schéma en étoile](docs/images/star-schema.svg).

## Du fichier CSV au tableau de bord

| Étape | Traitement | Code |
| --- | --- | --- |
| Ingestion | Charger dans PostgreSQL les fournisseurs, les produits, les clients, les entrepôts, les achats et les ventes. | [Import CSV](src/ingestion/load_raw.py) |
| Préparation | Uniformiser les valeurs, supprimer les doublons et vérifier les références. | [Transformation](src/transformation/build_staging.py) |
| Modélisation | Construire deux tables de faits et cinq dimensions pour les dates, les produits, les entrepôts, les clients et les fournisseurs. | [Entrepôt de données](src/warehouse/build_dwh.py) |
| Restitution | Créer les vues utilisées par Power BI pour les ventes, les achats et la logistique. | [Vues SQL](src/bi/build_bi.py) |
| Validation | Détecter les tables ou vues vides, les valeurs critiques manquantes et les relations incohérentes. | [Contrôles](src/validation/validate_pipeline.py) |

[Architecture du projet](docs/images/architecture.svg) · [Schéma de l’entrepôt](docs/images/star-schema.svg)

## Comment contrôler la fiabilité des chiffres ?

Le [traitement de préparation](src/transformation/build_staging.py) élimine les doublons complets, vérifie les quantités et les références et écarte les réceptions antérieures à la commande. Les [tests SQL](src/validation/validate_pipeline.py) vérifient ensuite que les tables contiennent des lignes, que chaque opération retrouve ses dimensions et que les vues destinées à Power BI sont alimentées.

Pour vérifier un chiffre, choisir une période, un produit et un entrepôt dans le rapport. Refaire le calcul sur la [vue des ventes](sql/bi/vw_sales_performance.sql) ou des achats avec les mêmes filtres. En cas d’écart, vérifier les références et le nombre de lignes avant et après chaque transformation.

**Point de vigilance sur les délais.** Le calcul actuel attribue le statut `LATE` aux écarts strictement positifs. Si une date manque, l’écart peut être indéterminé et la ligne classée `ON_TIME`. Cela peut sous-estimer les retards. Avant un usage opérationnel, il faudrait distinguer les dossiers en attente ou incomplets et préciser quelles livraisons entrent dans le calcul du taux.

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