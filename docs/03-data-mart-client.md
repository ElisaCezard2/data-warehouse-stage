# 03 - Conception et création d'un DataMart Client par SIRET

## 1. Problématique métier

Les informations relatives à une même entreprise pouvaient être réparties dans plusieurs applications et bases de données.

Une entreprise pouvait ainsi apparaître dans différents systèmes, avec des informations relatives à ses contrats, devis, factures, ouvertures de compte et interactions commerciales.

L'objectif était de construire une vision consolidée de chaque entreprise afin de faciliter l'analyse de l'activité et la prospection commerciale.

## 2. Objectif du DataMart

J'ai conçu et créé un DataMart destiné à centraliser les informations clients et prospects à partir de leur identifiant SIRET.

Le SIRET constitue l'identifiant principal utilisé pour rapprocher les informations provenant des différentes sources.

Le DataMart permet notamment de :

- Consolider les informations relatives à une même entreprise.
- Regrouper les relations commerciales issues de plusieurs systèmes.
- Centraliser les indicateurs liés à l'activité.
- Faciliter la segmentation des entreprises.
- Mettre à disposition des données directement exploitables dans Power BI.

## 3. Construction du DataMart

La construction repose sur l'exploitation des données préalablement intégrées dans le Data Warehouse.

Les principales étapes sont :

1. Identification des entités et informations nécessaires.
2. Sélection des données pertinentes dans le Data Warehouse.
3. Rapprochement des informations à partir du SIRET.
4. Consolidation des données provenant de plusieurs sources.
5. Calcul des indicateurs métier.
6. Mise à disposition des résultats pour les rapports Power BI.

Les transformations et règles de calcul sont centralisées dans le DataMart afin d'éviter de reproduire les mêmes traitements dans plusieurs rapports.

## 4. Indicateurs métier

Plusieurs indicateurs ont été préparés afin de fournir une vision synthétique de l'activité commerciale.

Ils comprennent notamment :

- Chiffre d'affaires cumulé.
- Nombre de contrats.
- Nombre de locations.
- Date de dernière activité.
- Montants facturés.
- Indicateurs relatifs aux interactions commerciales.

Ces informations permettent de passer d'une vision globale à l'analyse détaillée d'une entreprise.

## 5. Développement d'un score de prospection

Un score de prospection a été conçu afin de transformer plusieurs caractéristiques d'une entreprise en un indicateur synthétique de priorisation.

L'objectif n'était pas de prédire automatiquement les futurs clients, mais de fournir aux équipes commerciales un outil d'aide à la décision.

Le score repose sur plusieurs dimensions :

| Dimension | Informations exploitées |
|---|---|
| Chiffre d'affaires | Taille économique de l'entreprise |
| Évolution du CA | Évolution récente de l'activité |
| Solvabilité | Informations relatives à la situation financière |
| Relation commerciale | Ancienneté du dernier contrat |
| Devis | Récence du dernier devis |
| Ouverture de compte | Récence et existence d'une ouverture sans contrat |
| Secteur d'activité | Segmentation à partir du code APE |

Chaque composante possède une pondération définie selon son intérêt pour la stratégie commerciale.

Le score de base est construit sur un maximum de 10 points, auquel peuvent s'ajouter certains bonus.

Les composantes sont calculées lors de l'alimentation du DataMart puis exploitées dans Power BI.

## 6. Exploitation dans Power BI

Le DataMart alimente un rapport de prospection commerciale permettant notamment :

- De classer les entreprises selon leur score.
- D'identifier les entreprises à contacter en priorité.
- De rechercher une entreprise à partir de son identifiant.
- De consulter les informations consolidées.
- De comprendre les composantes du score.

Le rapport permet ainsi de passer d'une vision globale de la prospection à une analyse détaillée d'une entreprise.

## 7. Compétences mobilisées

- Conception de DataMart.
- SQL et agrégations.
- Consolidation de données multi-sources.
- Rapprochement à partir d'identifiants d'entreprise.
- Construction d'indicateurs métier.
- Élaboration d'un score pondéré.
- Préparation de données pour Power BI.
- Traduction d'un besoin métier en modèle décisionnel.

## 8. Apports

Ce DataMart fournit une vision consolidée des entreprises et facilite l'exploitation des informations commerciales.

Le score de prospection transforme plusieurs données hétérogènes en un indicateur synthétique, permettant de faciliter la priorisation des actions commerciales.

Il constitue une réalisation centrale du projet, reliant le travail d'intégration et de modélisation des données aux besoins opérationnels des utilisateurs.