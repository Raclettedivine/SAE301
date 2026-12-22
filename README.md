# Schéma de la base de données « À table ! »

## 2. MCD

Rectangles bleus : entités (identifiant souligné). 
Ovales jaunes : associations. Cardinalités côté entité.

```mermaid
flowchart TB
  classDef entite fill:#e8f1ff,stroke:#2f5fb3,stroke-width:2px,color:#111
  classDef assoc fill:#fff4d6,stroke:#b8860b,stroke-width:2px,color:#111

  UTILISATEUR["<b>UTILISATEUR</b><br/><u>id_utilisateur</u><br/>pseudo<br/>email<br/>mot_de_passe_hash<br/>role<br/>avatar<br/>token_reinit<br/>expiration_token<br/>est_banni<br/>date_inscription"]:::entite
  RECETTE["<b>RECETTE</b><br/><u>id_recette</u><br/>titre<br/>description<br/>nb_convives<br/>temps_preparation<br/>temps_cuisson<br/>difficulte<br/>image<br/>statut<br/>date_creation"]:::entite
  REGION["<b>REGION</b><br/><u>id_region</u><br/>nom"]:::entite
  ETAPE["<b>ETAPE</b><br/><u>id_etape</u><br/>ordre<br/>instruction<br/>duree_minuteur"]:::entite
  INGREDIENT["<b>INGREDIENT</b><br/><u>id_ingredient</u><br/>nom"]:::entite
  RAYON["<b>RAYON</b><br/><u>id_rayon</u><br/>nom"]:::entite
  AVIS["<b>AVIS</b><br/><u>id_avis</u><br/>note<br/>commentaire<br/>statut<br/>date_avis"]:::entite
  ARTICLE["<b>ARTICLE_COURSES</b><br/><u>id_article</u><br/>libelle_manuel<br/>quantite<br/>unite<br/>coche"]:::entite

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
  A_COR(["<b>CORRESPONDRE</b>"]):::assoc

  UTILISATEUR ---|"0,n"| A_PUB
  A_PUB ---|"0,1"| RECETTE

  REGION ---|"0,n"| A_REG
  A_REG ---|"0,1"| RECETTE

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

  INGREDIENT ---|"0,n"| A_COR
  A_COR ---|"0,1"| ARTICLE
```

Calculés, donc absents du MCD : note moyenne, nombre d'avis, temps total.

## 3. MPD (MySQL / MariaDB)

Trait plein : relation identifiante. 
Trait pointillé : relation non identifiante.

```mermaid
erDiagram
  UTILISATEUR |o..o{ RECETTE : "publie"
  REGION |o..o{ RECETTE : "regroupe"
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
  INGREDIENT |o..o{ ARTICLE_COURSES : "correspond à"

  UTILISATEUR {
    INT id_utilisateur PK "AUTO_INCREMENT"
    VARCHAR(50) pseudo UK
    VARCHAR(255) email UK
    VARCHAR(255) mot_de_passe_hash
    ENUM role "contributeur, administrateur"
    VARCHAR(255) avatar "NULL"
    CHAR(64) token_reinit UK "NULL, hash du jeton"
    DATETIME expiration_token "NULL"
    BOOLEAN est_banni "DEFAULT FALSE"
    DATETIME date_inscription "DEFAULT CURRENT_TIMESTAMP"
  }
  REGION {
    INT id_region PK "AUTO_INCREMENT"
    VARCHAR(100) nom UK
  }
  RECETTE {
    INT id_recette PK "AUTO_INCREMENT"
    VARCHAR(150) titre
    TEXT description "NULL"
    TINYINT nb_convives "UNSIGNED"
    SMALLINT temps_preparation "UNSIGNED, minutes"
    SMALLINT temps_cuisson "UNSIGNED, minutes"
    INT temps_total "colonne calculée"
    ENUM difficulte "facile, moyen, difficile"
    VARCHAR(255) image "NULL"
    ENUM statut "en_attente, valide"
    DATETIME date_creation "DEFAULT CURRENT_TIMESTAMP"
    INT id_region FK "NULL"
    INT id_auteur FK "NULL"
  }
  ETAPE {
    INT id_etape PK "AUTO_INCREMENT"
    INT id_recette FK "UNIQUE avec ordre"
    TINYINT ordre "UNSIGNED"
    TEXT instruction
    SMALLINT duree_minuteur "UNSIGNED, secondes, NULL"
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
    DECIMAL quantite "(8,2), NULL si au goût"
    ENUM unite "DEFAULT aucune"
  }
  AVIS {
    INT id_avis PK "AUTO_INCREMENT"
    INT id_utilisateur FK "UNIQUE avec id_recette"
    INT id_recette FK
    TINYINT note "1 à 5"
    TEXT commentaire "NULL"
    ENUM statut "en_attente, valide"
    DATETIME date_avis "DEFAULT CURRENT_TIMESTAMP"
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
    INT id_utilisateur FK
    INT id_ingredient FK "NULL si article manuel"
    VARCHAR(150) libelle_manuel "NULL si ingrédient"
    DECIMAL quantite "(8,2), NULL"
    ENUM unite "DEFAULT aucune"
    BOOLEAN coche "DEFAULT FALSE"
  }
```