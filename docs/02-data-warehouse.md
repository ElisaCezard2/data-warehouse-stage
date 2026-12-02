# 02 - Construction et fiabilisation du Data Warehouse

## 1. Contexte

Le Data Warehouse constitue la couche centrale du système décisionnel. Il permet de regrouper les informations provenant de plusieurs applications métiers dans un modèle commun, structuré et historisé.

Les bases opérationnelles étant organisées indépendamment, l'enjeu était de disposer d'une représentation cohérente des principales entités métier.

## 2. Organisation des données

Le modèle décisionnel s'articulait autour de plusieurs entités, notamment :

- Clients et contacts.
- Contrats et devis.
- Factures.
- Agences et sociétés.
- Ouvertures de compte.
- Interactions commerciales.

Les relations entre ces entités reposaient sur des clés permettant de croiser les informations provenant des différentes sources.

## 3. Création et évolution des tables

Mon travail a porté sur la création de nouvelles tables et l'enrichissement de structures existantes.

Les principales opérations comprenaient :

- La définition des colonnes et des types de données.
- La création des relations entre les entités.
- L'adaptation des règles d'alimentation.
- L'intégration des données issues de nouvelles sources.
- L'évolution des structures pour répondre aux besoins des DataMarts.

Chaque modification devait rester compatible avec les traitements existants et les dépendances du modèle décisionnel.

## 4. Historisation des données

Le Data Warehouse devait conserver les évolutions de certaines informations dans le temps.

Des mécanismes de base de données, notamment des triggers, permettaient d'enregistrer les versions successives des enregistrements lors des opérations de modification.

Lors de mes développements, j'ai veillé à préserver ces mécanismes afin de maintenir la cohérence historique des données.

## 5. Qualité et fiabilisation

Les différentes sources pouvaient présenter des formats hétérogènes, des valeurs manquantes ou des doublons.

Plusieurs contrôles et traitements ont donc été nécessaires :

- Normalisation de certaines informations.
- Vérification des identifiants d'entreprise.
- Détection des incohérences et des doublons.
- Enrichissement à partir de sources externes.
- Vérification de la cohérence des données chargées.

## 6. Validation des traitements

Après chaque évolution significative, une phase de validation était réalisée.

Elle reposait notamment sur :

- La comparaison des données sources et des données intégrées.
- La vérification des volumes importés.
- Le contrôle de la cohérence des informations.
- La vérification des données utilisées dans les analyses.

Cette étape permettait de détecter les anomalies avant leur exploitation dans les DataMarts et les tableaux de bord.

## 7. Compétences mobilisées

- SQL et MariaDB.
- Modélisation relationnelle.
- Création et évolution de tables.
- Gestion des clés et des relations.
- Historisation des données.
- Qualité et contrôle des données.
- Validation des traitements ETL.

## 8. Apports

Les évolutions apportées ont contribué à enrichir le modèle décisionnel, à intégrer de nouvelles informations et à améliorer la fiabilité des données mises à disposition des analyses.