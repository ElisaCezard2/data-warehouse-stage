# 07 - Exemples Python : automatisation d'un pipeline ETL

## Présentation

Lors de mon expérience en Data Analysis, j'ai participé au développement et à l'adaptation de scripts Python permettant d'automatiser l'intégration de données dans un environnement Data Warehouse.

Ce document présente un exemple simplifié et fictif illustrant les principales étapes d'un pipeline ETL (*Extract, Transform, Load*) :

1. Extraction des données depuis une source.
2. Transformation et normalisation des données.
3. Contrôle de la qualité des données.
4. Chargement des données dans une zone de staging.

Les exemples sont indépendants des systèmes et scripts internes de l'entreprise.

**Technologies :** Python, Pandas, SQL et SQLAlchemy.

---

## 1. Extraction des données

### Objectif

La première étape consiste à récupérer des données depuis une source externe.

Dans cet exemple, les données clients sont stockées dans un fichier CSV.

### Exemple Python

```python
import pandas as pd

def extract_data(file_path: str) -> pd.DataFrame:
    """
    Extrait les données clients depuis un fichier CSV.
    """
    try:
        df = pd.read_csv(
            file_path,
            sep=";",
            dtype={"siret": "string"}
        )

        print(f"{len(df)} lignes extraites.")

        return df

    except FileNotFoundError:
        raise FileNotFoundError(
            f"Fichier introuvable : {file_path}"
        )
```

### Explication

- `pd.read_csv()` permet de lire un fichier CSV.
- Le paramètre `sep` définit le séparateur utilisé.
- `dtype` permet de conserver le SIRET sous forme de chaîne de caractères, afin de préserver les éventuels zéros initiaux.
- Une gestion d'erreur permet de signaler l'absence du fichier.

---

## 2. Transformation des données

### Objectif

Les données extraites peuvent contenir des espaces inutiles, des valeurs manquantes ou des doublons.

L'objectif est de normaliser les informations avant leur intégration.

### Exemple Python

```python
def transform_data(df: pd.DataFrame) -> pd.DataFrame:
    """
    Nettoie et transforme les données clients.
    """

    df = df.copy()

    # Normalisation des noms
    df["nom"] = (
        df["nom"]
        .astype("string")
        .str.strip()
        .str.upper()
    )

    # Nettoyage du SIRET
    df["siret"] = (
        df["siret"]
        .astype("string")
        .str.replace(" ", "", regex=False)
    )

    # Suppression des lignes sans SIRET
    df = df.dropna(subset=["siret"])

    # Suppression des doublons
    df = df.drop_duplicates(
        subset=["siret"],
        keep="last"
    )

    return df
```

### Explication

- `str.strip()` supprime les espaces en début et en fin de chaîne.
- `str.upper()` harmonise les noms.
- `str.replace()` retire les espaces présents dans les SIRET.
- `dropna()` supprime les lignes ne possédant pas de SIRET.
- `drop_duplicates()` élimine les doublons selon une clé métier.

Ces transformations facilitent le rapprochement des données provenant de différentes sources.

**Point de vigilance :** dans un environnement réel, la suppression des doublons doit respecter des règles de priorité entre les sources et les dates de mise à jour. La validité du SIRET doit également être contrôlée.

---

## 3. Contrôle de la qualité des données

### Objectif

Avant le chargement, il est important de vérifier que les données respectent certaines règles métier.

Dans cet exemple, le contrôle porte sur le format du SIRET.

### Exemple Python

```python
def check_data_quality(df: pd.DataFrame) -> pd.DataFrame:
    """
    Vérifie la cohérence des SIRET.
    """

    df = df.copy()

    # Vérification du nombre de caractères
    df["siret_valide"] = (
        df["siret"]
        .str.fullmatch(r"\d{14}", na=False)
    )

    # Séparation des données valides et invalides
    valid_data = df[df["siret_valide"]].copy()

    invalid_count = len(df) - len(valid_data)

    print(f"Lignes valides : {len(valid_data)}")
    print(f"Lignes invalides : {invalid_count}")

    return valid_data.drop(columns=["siret_valide"])
```

### Explication

- `str.fullmatch()` vérifie que le SIRET contient exactement 14 chiffres.
- Les lignes non conformes sont exclues du jeu de données chargé dans cet exemple.
- Un compteur permet de suivre le nombre de lignes rejetées.

Ce contrôle vérifie uniquement le format du SIRET, et non sa validité administrative.

---

## 4. Chargement des données dans une base SQL

### Objectif

Une fois les données extraites, transformées et contrôlées, elles peuvent être intégrées dans une base de données.

Dans cet exemple, le chargement est réalisé dans une table de staging fictive.

### Exemple Python

```python
from sqlalchemy import create_engine

def load_data(
    df: pd.DataFrame,
    connection_string: str,
    table_name: str
) -> None:
    """
    Charge les données dans une table SQL.
    """

    engine = create_engine(connection_string)

    try:
        df.to_sql(
            name=table_name,
            con=engine,
            if_exists="append",
            index=False,
            chunksize=1000
        )

        print(
            f"{len(df)} lignes chargées "
            f"dans la table {table_name}."
        )

    finally:
        engine.dispose()
```

### Explication

- SQLAlchemy permet de gérer la connexion à la base de données.
- `to_sql()` insère les données dans la table cible.
- `if_exists="append"` ajoute les lignes sans remplacer la table.
- `chunksize` permet de charger les données par lots.
- La connexion est libérée après le traitement.

La chaîne de connexion doit être stockée dans une variable d'environnement ou un fichier de configuration non publié sur GitHub.

---

## 5. Orchestration du pipeline ETL

### Objectif

La dernière étape consiste à enchaîner les différentes fonctions afin d'automatiser le traitement complet.

### Exemple Python

```python
def run_etl():
    """
    Exécute le pipeline ETL complet.
    """

    print("Début du traitement ETL.")

    # 1. Extraction
    data = extract_data("clients.csv")

    # 2. Transformation
    transformed_data = transform_data(data)

    # 3. Contrôle qualité
    valid_data = check_data_quality(transformed_data)

    # 4. Chargement
    load_data(
        df=valid_data,
        connection_string="mysql+pymysql://...",
        table_name="staging_clients"
    )

    print("Traitement ETL terminé.")


if __name__ == "__main__":
    run_etl()
```

**Remarque :** la chaîne de connexion présentée ici est volontairement fictive. Dans un projet réel, les identifiants doivent être récupérés de manière sécurisée et ne jamais être écrits directement dans le code publié.

---

## 6. Notion de Full Load et Delta Load

Dans un pipeline ETL, deux modes de chargement peuvent être utilisés.

| Mode | Principe | Utilisation |
|---|---|---|
| Full Load | Extraction et chargement de l'ensemble des données | Initialisation ou rechargement complet |
| Delta Load | Extraction des données nouvelles ou modifiées | Actualisation régulière |

Une Delta Load peut s'appuyer sur une date de création ou de modification présente dans la source.

### Exemple de sélection des données modifiées

```python
def extract_delta(
    df: pd.DataFrame,
    last_update: str
) -> pd.DataFrame:
    """
    Sélectionne les lignes modifiées
    après une date de référence.
    """

    df = df.copy()

    df["date_modification"] = pd.to_datetime(
        df["date_modification"],
        errors="coerce"
    )

    reference_date = pd.to_datetime(last_update)

    delta = df[
        df["date_modification"] > reference_date
    ]

    return delta
```

Cette méthode permet de limiter le volume de données traité lors des actualisations.

Pour une utilisation en production, il faut également gérer les suppressions, les retards de synchronisation, les reprises après erreur et la mise à jour fiable de la date de dernier traitement.

---

## Compétences Python illustrées

| Compétence | Utilisation |
|---|---|
| Pandas | Manipulation et transformation des données |
| Lecture CSV | Extraction de données |
| Nettoyage | Normalisation et suppression des doublons |
| Contrôle qualité | Vérification de règles métier |
| SQLAlchemy | Connexion à une base SQL |
| Chargement par lots | Intégration de volumes de données |
| Modularité | Séparation des étapes du pipeline |
| Gestion des erreurs | Fiabilisation des traitements |
| Full Load / Delta Load | Gestion des actualisations |

## Conclusion

Ces exemples illustrent les principales étapes d'un pipeline ETL développé en Python.

La séparation entre extraction, transformation, contrôle et chargement facilite la maintenance, la réutilisation et l'évolution des traitements.

Ces principes contribuent à fiabiliser l'alimentation d'un Data Warehouse et à préparer les données destinées aux analyses et aux outils de Business Intelligence.