# Data Warehouse & Business Intelligence - Projet de stage

## Présentation du projet

Ce dépôt présente les travaux réalisés dans le cadre d'un stage de quatre mois en tant que Data Analyst au sein d'un groupe multi-activités.

La mission portait sur l'évolution d'un système décisionnel visant à centraliser, structurer et valoriser les données issues de plusieurs applications métiers.

Mes travaux ont couvert plusieurs étapes de la chaîne décisionnelle : développement de traitements ETL, intégration de nouvelles sources, création et évolution du Data Warehouse, conception d'un DataMart client, développement de tableaux de bord Power BI et automatisation de processus.

Ce portfolio présente une version anonymisée de cette expérience professionnelle. Les données réelles, les informations internes et le code source propriétaire ne sont pas publiés.

## Architecture décisionnelle

Le système décisionnel repose sur plusieurs couches :

1. **Sources de données :** applications métiers, bases relationnelles et sources externes.
2. **Staging :** préparation et intégration des données.
3. **Data Warehouse :** centralisation, structuration et historisation.
4. **DataMarts :** préparation des données pour les besoins métiers.
5. **Restitution :** tableaux de bord et indicateurs avec Power BI.

### Architecture globale

![Architecture globale](diagrams/architecture-globale.png)

### Pipeline ETL

![Pipeline ETL](diagrams/pipeline-etl.png)

### DataMart Client par SIRET

![DataMart Client par SIRET](diagrams/data-mart-client.png)

## Principales réalisations

### 1. Développement et évolution du pipeline ETL

- Développement et adaptation de scripts Python.
- Intégration de nouvelles sources de données.
- Mise en place de chargements complets (*Full Load*) et incrémentaux (*Delta Load*).
- Utilisation de connexions ODBC.
- Gestion des correspondances entre les sources et les tables de staging.

### 2. Création et évolution du Data Warehouse

- Création de nouvelles tables et évolution de structures existantes.
- Développement et adaptation de traitements SQL.
- Gestion de l'historisation des données.
- Contrôle, normalisation et enrichissement des informations.
- Intégration de données provenant de sources hétérogènes.

### 3. Conception et création d'un DataMart Client par SIRET

- Consolidation des informations d'entreprises provenant de plusieurs sources.
- Rapprochement des données à partir du SIRET.
- Centralisation d'indicateurs commerciaux.
- Construction d'un score de prospection multicritère.
- Préparation des données pour leur exploitation dans Power BI.

### 4. Business Intelligence avec Power BI

Conception et évolution de rapports interactifs pour différents besoins métiers :

- Suivi des dossiers de sinistres.
- Suivi de l'intégration des factures.
- Analyse et priorisation de la prospection commerciale.

### 5. Automatisation avec n8n

- Création et adaptation de workflows automatisés.
- Contrôle et enrichissement de données.
- Rapprochement d'informations issues de plusieurs applications.
- Automatisation de traitements récurrents.

## Documentation technique

Les différentes réalisations sont détaillées dans les documents suivants :

- [Développement et intégration ETL](docs/01-integration-etl.md)
- [Construction et évolution du Data Warehouse](docs/02-data-warehouse.md)
- [Conception du DataMart Client par SIRET](docs/03-data-mart-client.md)
- [Business Intelligence avec Power BI](docs/04-business-intelligence.md)
- [Automatisation avec n8n](docs/05-automatisation-n8n.md)
- [Exemples SQL](docs/06-exemples-sql.md)
- [Exemples Python](docs/07-exemples-python.md)

## Environnement technique

| Domaine | Technologies |
|---|---|
| Programmation | Python |
| Requêtes et manipulation | SQL |
| Bases de données | MariaDB, SQL Server |
| Intégration des données | ETL, ODBC, Staging |
| Business Intelligence | Power BI, DAX |
| Automatisation | n8n |
| Versionnement | GitLab |

## Compétences développées

- Data Engineering et processus ETL.
- Développement Python et SQL.
- Modélisation et exploitation de bases de données.
- Conception de Data Warehouse et DataMarts.
- Consolidation et qualité des données.
- Construction d'indicateurs métier.
- Business Intelligence et visualisation.
- Automatisation de processus.

## Confidentialité

Ce dépôt constitue une présentation anonymisée d'une expérience professionnelle.

Aucune donnée réelle, information commerciale confidentielle, structure interne sensible ou code source propriétaire n'est diffusé.

Les éventuels exemples et schémas présentés dans ce portfolio sont génériques ou fictifs.