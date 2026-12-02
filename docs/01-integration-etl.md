# 01 - Développement et évolution du pipeline ETL

## 1. Contexte et objectif

Le système décisionnel reposait sur plusieurs applications métiers et bases de données indépendantes. L'objectif du pipeline ETL était d'extraire les données de ces différentes sources, de les préparer dans une zone intermédiaire (*staging*), puis de les charger dans le Data Warehouse.

À mon arrivée, un pipeline Python existait déjà. Ma mission consistait à en comprendre le fonctionnement, à développer de nouveaux traitements et à adapter l'architecture pour intégrer des sources supplémentaires.

## 2. Architecture du pipeline

Le pipeline était organisé autour de plusieurs composants :

- Un script principal chargé de lancer les traitements planifiés.
- Un module commun regroupant les fonctions d'extraction et de chargement.
- Des modules d'alimentation spécifiques à chaque source.
- Des fichiers de configuration définissant les correspondances entre les sources et les tables de staging.

Cette organisation modulaire permettait de mutualiser les opérations communes tout en isolant les particularités de chaque source.

## 3. Stratégies de chargement

Deux stratégies étaient utilisées selon les caractéristiques des tables.

### Full Load

Le chargement complet consiste à vider la table de staging concernée, puis à la recharger intégralement depuis la source.

Cette méthode est adaptée aux tables de volume limité ou lorsque le rechargement complet est nécessaire.

### Delta Load

Le chargement incrémental consiste à récupérer uniquement les enregistrements créés ou modifiés depuis la dernière alimentation.

La date de dernière alimentation enregistrée dans le Data Warehouse sert de référence pour identifier les données à extraire.

Cette approche permet de réduire les volumes transférés et les temps de traitement en évitant de réimporter systématiquement les données inchangées.

## 4. Intégration d'une nouvelle source via ODBC

Une partie importante de mon travail a porté sur l'intégration d'une source utilisant une connexion ODBC.

Cette source présentait des différences de syntaxe SQL et de possibilités d'extraction par rapport aux bases déjà intégrées.

Les travaux réalisés ont consisté à :

- Développer un module Python d'alimentation dédié.
- Adapter le module central pour prendre en charge cette nouvelle source.
- Exploiter des fichiers de configuration pour définir les tables et les requêtes d'extraction.
- Définir les correspondances entre les colonnes sources et les colonnes de staging.
- Réutiliser autant que possible les fonctions communes du pipeline.

L'objectif était d'intégrer cette source sans créer une architecture parallèle ni remettre en cause les traitements déjà opérationnels.

## 5. Historisation et enrichissement

Les traitements devaient respecter les mécanismes d'historisation existants dans le Data Warehouse.

Des mécanismes automatisés au niveau de la base de données permettaient de conserver les versions successives de certains enregistrements.

Des sources externes ont également été utilisées pour enrichir les informations relatives aux entreprises, notamment les identifiants, les informations administratives et les secteurs d'activité.

## 6. Compétences mobilisées

- Développement Python.
- Extraction de données depuis des bases hétérogènes.
- SQL et connectivité ODBC.
- Conception de traitements ETL.
- Chargements complets et incrémentaux.
- Configuration de flux d'alimentation.
- Modularité et maintenabilité du code.
- Gestion de l'historisation.

## 7. Apports

Cette évolution a permis d'étendre le périmètre du pipeline à une nouvelle source tout en conservant une architecture commune.

Elle a également renforcé la modularité des traitements et facilité l'intégration de nouvelles sources de données.