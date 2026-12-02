# 06 - Exemples SQL : consolidation et analyse de données

## Présentation

Ce document présente trois exemples de traitements SQL inspirés de problématiques rencontrées lors de mon expérience en Data Analysis et Data Engineering.

Les exemples sont entièrement fictifs et utilisent un modèle de données simplifié. Ils illustrent différentes compétences : rapprochement de données, agrégation d'indicateurs et analyse de l'activité commerciale.

**Technologie :** SQL - syntaxe compatible avec MariaDB (exemples illustratifs).

---

## 1. Consolidation des clients par SIRET

### Problématique

Une même entreprise peut être présente dans plusieurs sources de données. L'objectif est de regrouper les informations afin d'obtenir une vision consolidée à partir du SIRET.

### Modèle de données fictif

- `clients_source_a` : informations clients issues d'une première source.
- `clients_source_b` : informations clients issues d'une seconde source.

Les deux tables possèdent notamment les colonnes `siret`, `nom` et `ville`.

### Exemple SQL

```sql
WITH clients_union AS (

    SELECT
        siret,
        nom,
        ville,
        'SOURCE_A' AS source
    FROM clients_source_a

    UNION ALL

    SELECT
        siret,
        nom,
        ville,
        'SOURCE_B' AS source
    FROM clients_source_b
),

clients_consolides AS (

    SELECT
        siret,
        MAX(nom) AS nom_entreprise,
        MAX(ville) AS ville,
        COUNT(DISTINCT source) AS nb_sources

    FROM clients_union

    WHERE siret IS NOT NULL

    GROUP BY siret
)

SELECT *
FROM clients_consolides
ORDER BY nom_entreprise;
```

### Explication

1. Une première étape rassemble les informations provenant des deux sources.
2. `UNION ALL` conserve les enregistrements issus de chaque source.
3. Le regroupement par SIRET permet d'identifier les entreprises présentes dans plusieurs systèmes.
4. `COUNT(DISTINCT source)` indique le nombre de sources dans lesquelles une entreprise apparaît.

**Point de vigilance :** cet exemple illustre le principe de rapprochement. En production, il faut également prévoir la normalisation et la validation des SIRET, ainsi que des règles de gestion des doublons et des conflits entre informations.

---

## 2. Calcul d'indicateurs commerciaux

### Problématique

Les équipes commerciales ont besoin d'indicateurs synthétiques pour suivre l'activité des entreprises : chiffre d'affaires, nombre de contrats et nombre de devis.

L'objectif est de construire une synthèse par entreprise.

### Modèle de données fictif

- `clients` : référentiel des entreprises.
- `contrats` : contrats associés aux entreprises.
- `devis` : devis commerciaux.

### Exemple SQL

```sql
SELECT
    c.siret,
    c.nom,

    COUNT(DISTINCT ct.id_contrat)
        AS nombre_contrats,

    COUNT(DISTINCT d.id_devis)
        AS nombre_devis,

    COALESCE(SUM(ct.montant_ht), 0)
        AS chiffre_affaires_ht

FROM clients c

LEFT JOIN contrats ct
    ON c.id_client = ct.id_client

LEFT JOIN devis d
    ON c.id_client = d.id_client

GROUP BY
    c.siret,
    c.nom

ORDER BY chiffre_affaires_ht DESC;
```

### Explication

- Les jointures permettent de relier les informations commerciales au référentiel client.
- `LEFT JOIN` conserve les entreprises même lorsqu'elles ne possèdent aucun contrat ou devis.
- `COUNT(DISTINCT ...)` permet de compter les contrats et devis distincts.
- `COALESCE` remplace les valeurs nulles par zéro.
- Le classement permet d'identifier les entreprises générant les chiffres d'affaires les plus importants.

**Point de vigilance :** lorsque plusieurs tables de faits sont jointes simultanément, les lignes peuvent se multiplier et fausser les agrégations. Pour un traitement fiable, il est préférable d'agréger chaque table séparément avant de joindre les résultats.

---

## 3. Analyse de l'activité commerciale

### Problématique

L'objectif est d'identifier la dernière activité commerciale réalisée pour chaque entreprise et de mesurer le délai écoulé depuis cette activité.

Cette information peut contribuer au suivi de la relation client et à la priorisation des actions commerciales.

### Modèle de données fictif

- `clients` : référentiel des entreprises.
- `actions_commerciales` : historique des interactions commerciales.

La table des actions contient notamment un identifiant client, un type d'action et une date.

### Exemple SQL

```sql
WITH derniere_activite AS (

    SELECT
        id_client,
        MAX(date_action) AS date_derniere_action,
        COUNT(*) AS nombre_actions

    FROM actions_commerciales

    GROUP BY id_client
)

SELECT
    c.siret,
    c.nom,

    da.nombre_actions,
    da.date_derniere_action,

    DATEDIFF(
        CURDATE(),
        da.date_derniere_action
    ) AS jours_depuis_derniere_action

FROM clients c

LEFT JOIN derniere_activite da
    ON c.id_client = da.id_client

ORDER BY
    da.date_derniere_action ASC;
```

### Explication

1. Une CTE (`WITH`) calcule la date de dernière activité pour chaque entreprise.
2. `MAX(date_action)` identifie la date la plus récente.
3. `COUNT(*)` calcule le nombre total d'actions enregistrées.
4. `DATEDIFF` mesure le nombre de jours écoulés depuis la dernière activité.
5. La jointure permet de conserver les entreprises sans interaction commerciale enregistrée.

Ces indicateurs peuvent être utilisés pour identifier les entreprises nécessitant une nouvelle prise de contact.

---

## Compétences SQL illustrées

| Compétence | Utilisation |
|---|---|
| CTE (`WITH`) | Structuration des requêtes complexes |
| `UNION ALL` | Regroupement de plusieurs sources |
| `JOIN` et `LEFT JOIN` | Rapprochement de tables |
| `GROUP BY` | Agrégation des données |
| `COUNT(DISTINCT)` | Comptage d'entités distinctes |
| `MAX`, `SUM` | Calcul d'indicateurs |
| `COALESCE` | Gestion des valeurs nulles |
| `DATEDIFF` | Calcul de délais |

## Conclusion

Ces exemples illustrent l'utilisation de SQL pour consolider des données issues de plusieurs sources, construire des indicateurs métier et analyser l'activité commerciale.

Ils mettent en évidence le rôle de SQL dans la préparation des données destinées aux DataMarts et aux outils de Business Intelligence.