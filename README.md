# Schéma de la base de données — « À table ! »

Ce document décrit la base de données du projet : le **MCD** (conceptuel, indépendant de toute technologie) puis le **MPD** (physique, MySQL/MariaDB), suivis des règles que les schémas ne peuvent pas représenter.

---

## 1. Modèle conceptuel de données (MCD)

Rectangles bleus : entités (identifiant souligné). Ovales jaunes : associations, avec leurs éventuels attributs. Les cardinalités se lisent « côté entité ».

```mermaid
flowchart TB
  classDef entite fill:#e8f1ff,stroke:#2f5fb3,stroke-width:2px,color:#111
  classDef assoc fill:#fff4d6,stroke:#b8860b,stroke-width:2px,color:#111

  ROLE["<b>ROLE</b><br/><u>id_role</u><br/>libelle"]:::entite
  UTILISATEUR["<b>UTILISATEUR</b><br/><u>id_utilisateur</u><br/>pseudo<br/>email<br/>mot_de_passe_hash<br/>avatar<br/>token_reinit<br/>expiration_token<br/>est_banni<br/>date_inscription"]:::entite
  RECETTE["<b>RECETTE</b><br/><u>id_recette</u><br/>titre<br/>description<br/>nb_convives<br/>temps_preparation<br/>temps_cuisson<br/>kcal_par_part<br/>difficulte<br/>image<br/>statut<br/>date_creation"]:::entite
  REGION["<b>REGION</b><br/><u>id_region</u><br/>nom"]:::entite
  ETAPE["<b>ETAPE</b><br/><u>id_etape</u><br/>ordre<br/>instruction<br/>image<br/>duree_minuteur"]:::entite
  INGREDIENT["<b>INGREDIENT</b><br/><u>id_ingredient</u><br/>nom"]:::entite
  RAYON["<b>RAYON</b><br/><u>id_rayon</u><br/>nom"]:::entite
  AVIS["<b>AVIS</b><br/><u>id_avis</u><br/>note<br/>commentaire<br/>statut<br/>date_avis"]:::entite
  ARTICLE["<b>ARTICLE_COURSES</b><br/><u>id_article</u><br/>libelle<br/>quantite<br/>unite<br/>coche"]:::entite

  A_ROLE(["<b>AVOIR_ROLE</b>"]):::assoc
  A_PUB(["<b>PUBLIER</b>"]):::assoc
  A_REG(["<b>REGROUPER</b>"]):::assoc
  A_COMP(["<b>COMPOSER</b>"]):::assoc
  A_CONT(["<b>CONTENIR</b><br/>quantite<br/>unite"]):::assoc
  A_RANG(["<b>RANGER</b>"]):::assoc
  A_ECR(["<b>ECRIRE</b>"]):::assoc
  A_REC(["<b>RECEVOIR</b>"]):::assoc
  A_FAV(["<b>ENREGISTRER</b><br/>date_ajout"]):::assoc
  A_AIM(["<b>AIMER</b>"]):::assoc
  A_POS(["<b>POSSEDER</b>"]):::assoc
  A_CLA(["<b>CLASSER</b>"]):::assoc
  A_ISS(["<b>ISSU_DE</b>"]):::assoc
  A_COR(["<b>CORRESPONDRE</b>"]):::assoc

  ROLE ---|"0,n"| A_ROLE
  A_ROLE ---|"1,1"| UTILISATEUR

  UTILISATEUR ---|"0,n"| A_PUB
  A_PUB ---|"0,1"| RECETTE

  REGION ---|"0,n"| A_REG
  A_REG ---|"1,1"| RECETTE

  RECETTE ---|"1,n"| A_COMP
  A_COMP ---|"1,1"| ETAPE

  RECETTE ---|"1,n"| A_CONT
  A_CONT ---|"0,n"| INGREDIENT

  RAYON ---|"0,n"| A_RANG
  A_RANG ---|"1,1"| INGREDIENT

  UTILISATEUR ---|"0,n"| A_ECR
  A_ECR ---|"1,1"| AVIS

  RECETTE ---|"0,n"| A_REC
  A_REC ---|"1,1"| AVIS

  UTILISATEUR ---|"0,n"| A_FAV
  A_FAV ---|"0,n"| RECETTE

  UTILISATEUR ---|"0,n"| A_AIM
  A_AIM ---|"0,n"| AVIS

  UTILISATEUR ---|"0,n"| A_POS
  A_POS ---|"1,1"| ARTICLE

  RAYON ---|"0,n"| A_CLA
  A_CLA ---|"1,1"| ARTICLE

  RECETTE ---|"0,n"| A_ISS
  A_ISS ---|"0,1"| ARTICLE

  INGREDIENT ---|"0,n"| A_COR
  A_COR ---|"0,1"| ARTICLE
```

**Données calculées, donc absentes du MCD** : la note moyenne d'une recette et son nombre d'avis (calculés sur les avis validés), ainsi que le temps total (préparation + cuisson).

---

## 2. Modèle physique de données (MPD)

Trait plein : relation identifiante (la clé étrangère fait partie de la clé primaire). Trait pointillé : relation non identifiante.

```mermaid
erDiagram
  ROLE ||..o{ UTILISATEUR : "a pour rôle"
  UTILISATEUR |o..o{ RECETTE : "publie"
  REGION ||..o{ RECETTE : "regroupe"
  RECETTE ||..|{ ETAPE : "se compose de"
  RECETTE ||--|{ RECETTE_INGREDIENT : "contient"
  INGREDIENT ||--o{ RECETTE_INGREDIENT : "est utilisé dans"
  RAYON ||..o{ INGREDIENT : "range"
  UTILISATEUR ||..o{ AVIS : "écrit"
  RECETTE ||..o{ AVIS : "reçoit"
  UTILISATEUR ||--o{ FAVORI : "enregistre"
  RECETTE ||--o{ FAVORI : "est favorite"
  UTILISATEUR ||--o{ AVIS_LIKE : "aime"
  AVIS ||--o{ AVIS_LIKE : "est aimé"
  UTILISATEUR ||..o{ ARTICLE_COURSES : "possède"
  RAYON ||..o{ ARTICLE_COURSES : "classe"
  RECETTE |o..o{ ARTICLE_COURSES : "est la source de"
  INGREDIENT |o..o{ ARTICLE_COURSES : "correspond à"

  ROLE {
    INT id_role PK "AUTO_INCREMENT"
    VARCHAR(30) libelle UK "contributeur, administrateur"
  }
  UTILISATEUR {
    INT id_utilisateur PK "AUTO_INCREMENT"
    VARCHAR(50) pseudo UK
    VARCHAR(255) email UK
    VARCHAR(255) mot_de_passe_hash
    VARCHAR(255) avatar "NULL"
    VARCHAR(255) token_reinit "NULL, hash du jeton"
    DATETIME expiration_token "NULL"
    BOOLEAN est_banni "DEFAULT FALSE"
    DATETIME date_inscription "DEFAULT CURRENT_TIMESTAMP"
    INT id_role FK
  }
  REGION {
    INT id_region PK "AUTO_INCREMENT"
    VARCHAR(100) nom UK
  }
  RECETTE {
    INT id_recette PK "AUTO_INCREMENT"
    VARCHAR(150) titre "INDEX FULLTEXT"
    TEXT description "NULL"
    INT nb_convives "CHECK supérieur à 0"
    INT temps_preparation "minutes"
    INT temps_cuisson "minutes"
    INT temps_total "colonne calculée, préparation plus cuisson"
    INT kcal_par_part "NULL"
    ENUM difficulte "facile, moyen, difficile"
    VARCHAR(255) image "NULL"
    ENUM statut "en_attente, valide, DEFAULT en_attente"
    DATETIME date_creation "DEFAULT CURRENT_TIMESTAMP"
    INT id_region FK
    INT id_auteur FK "NULL"
  }
  ETAPE {
    INT id_etape PK "AUTO_INCREMENT"
    INT ordre "UNIQUE avec id_recette"
    TEXT instruction
    VARCHAR(255) image "NULL"
    INT duree_minuteur "secondes, NULL"
    INT id_recette FK
  }
  RAYON {
    INT id_rayon PK "AUTO_INCREMENT"
    VARCHAR(100) nom UK
  }
  INGREDIENT {
    INT id_ingredient PK "AUTO_INCREMENT"
    VARCHAR(100) nom UK
    INT id_rayon FK
  }
  RECETTE_INGREDIENT {
    INT id_recette PK, FK
    INT id_ingredient PK, FK
    DECIMAL(8,2) quantite "NULL, au goût"
    ENUM unite "NULL, voir règles"
  }
  AVIS {
    INT id_avis PK "AUTO_INCREMENT"
    TINYINT note "CHECK entre 1 et 5"
    TEXT commentaire "NULL"
    ENUM statut "en_attente, valide, DEFAULT en_attente"
    DATETIME date_avis "DEFAULT CURRENT_TIMESTAMP"
    INT id_utilisateur FK "UNIQUE avec id_recette"
    INT id_recette FK
  }
  AVIS_LIKE {
    INT id_utilisateur PK, FK
    INT id_avis PK, FK
  }
  FAVORI {
    INT id_utilisateur PK, FK
    INT id_recette PK, FK
    DATETIME date_ajout "DEFAULT CURRENT_TIMESTAMP"
  }
  ARTICLE_COURSES {
    INT id_article PK "AUTO_INCREMENT"
    VARCHAR(150) libelle
    DECIMAL(8,2) quantite "NULL"
    ENUM unite "NULL, voir règles"
    BOOLEAN coche "DEFAULT FALSE"
    INT id_utilisateur FK
    INT id_rayon FK
    INT id_recette FK "NULL, recette source"
    INT id_ingredient FK "NULL, NULL si article manuel"
  }
```

---

## 3. Passage du MCD au MPD

| Association (MCD) | Cardinalités | Résultat dans le MPD |
|---|---|---|
| AVOIR_ROLE | ROLE 0,n — UTILISATEUR 1,1 | `UTILISATEUR.id_role` (obligatoire) |
| PUBLIER | UTILISATEUR 0,n — RECETTE 0,1 | `RECETTE.id_auteur` (NULL possible) |
| REGROUPER | REGION 0,n — RECETTE 1,1 | `RECETTE.id_region` (obligatoire) |
| COMPOSER | RECETTE 1,n — ETAPE 1,1 | `ETAPE.id_recette` |
| CONTENIR | RECETTE 1,n — INGREDIENT 0,n | table `RECETTE_INGREDIENT` (+ quantite, unite) |
| RANGER | RAYON 0,n — INGREDIENT 1,1 | `INGREDIENT.id_rayon` |
| ECRIRE | UTILISATEUR 0,n — AVIS 1,1 | `AVIS.id_utilisateur` |
| RECEVOIR | RECETTE 0,n — AVIS 1,1 | `AVIS.id_recette` |
| ENREGISTRER | UTILISATEUR 0,n — RECETTE 0,n | table `FAVORI` (+ date_ajout) |
| AIMER | UTILISATEUR 0,n — AVIS 0,n | table `AVIS_LIKE` |
| POSSEDER | UTILISATEUR 0,n — ARTICLE 1,1 | `ARTICLE_COURSES.id_utilisateur` |
| CLASSER | RAYON 0,n — ARTICLE 1,1 | `ARTICLE_COURSES.id_rayon` |
| ISSU_DE | RECETTE 0,n — ARTICLE 0,1 | `ARTICLE_COURSES.id_recette` (NULL possible) |
| CORRESPONDRE | INGREDIENT 0,n — ARTICLE 0,1 | `ARTICLE_COURSES.id_ingredient` (NULL possible) |

---

## 4. Règles et contraintes complémentaires

### Valeurs de l'ENUM `unite`
`g`, `kg`, `ml`, `cl`, `l`, `cuillère à café`, `cuillère à soupe`, `pincée`, `pièce`.
`quantite` et `unite` à `NULL` signifient « au goût » (ex. sel, poivre).

### Contraintes d'unicité composées
- `ETAPE` : `UNIQUE (id_recette, ordre)`
- `AVIS` : `UNIQUE (id_utilisateur, id_recette)` (un seul avis par utilisateur et par recette)
- `ARTICLE_COURSES` : `UNIQUE (id_utilisateur, id_recette, id_ingredient)` (ajouter deux fois la même recette met à jour les quantités)

### Contrôles (`CHECK`)
`nb_convives > 0`, `temps_preparation >= 0`, `temps_cuisson >= 0`, `AVIS.note BETWEEN 1 AND 5`, `quantite > 0` (quand elle n'est pas NULL).

### Colonne calculée
```sql
temps_total INT GENERATED ALWAYS AS (temps_preparation + temps_cuisson) STORED
```

### Index
- `FULLTEXT (titre)` sur `RECETTE` : barre de recherche par nom.
- `INDEX (statut, id_region, difficulte, temps_total)` sur `RECETTE` : filtres du tunnel de recherche.

### Suppressions (`ON DELETE`)
| Clé étrangère | Comportement |
|---|---|
| `RECETTE.id_auteur` | `SET NULL` (la recette reste) |
| `ARTICLE_COURSES.id_ingredient` | `SET NULL` |
| `UTILISATEUR` vers `AVIS`, `FAVORI`, `AVIS_LIKE`, `ARTICLE_COURSES` | `CASCADE` |
| `RECETTE` vers `ETAPE`, `RECETTE_INGREDIENT`, `AVIS`, `FAVORI`, `ARTICLE_COURSES.id_recette` | `CASCADE` |
| `AVIS` vers `AVIS_LIKE` | `CASCADE` |
| `ROLE`, `REGION`, `RAYON`, `INGREDIENT` (vers `RECETTE_INGREDIENT`) | `RESTRICT` |

### Données initiales
- `ROLE` : `contributeur` (rôle attribué à l'inscription), `administrateur`.
- `RAYON` : prévoir un rayon « Divers » pour les articles ajoutés à la main.

### Règles de gestion
- Un visiteur n'a pas de compte : il n'apparaît pas dans la base.
- Seuls les avis et recettes au statut `valide` sont affichés publiquement ; l'administrateur valide ou supprime.
- Un utilisateur avec `est_banni = TRUE` ne peut plus se connecter.
- Liste de courses : un article issu d'une recette porte `id_recette` et `id_ingredient` ; un article manuel les a à `NULL`. Retirer une recette de la liste revient à supprimer ses articles ; l'affichage regroupe par `id_ingredient` et `unite`.
- Le jeton de réinitialisation du mot de passe est stocké haché, avec sa date d'expiration.