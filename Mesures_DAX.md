# Mesures DAX : Projet AtlasDistrib

Les 16 mesures du modèle, rangées dans la table `Mesures`.

## 1. CA HT

```dax
CA HT =
SUM ( Ventes[Montant net HT ] )
```

* **Description :** Chiffre d’affaires hors taxes, après remise.
* **Utilité métier :** Indicateur principal de l’activité.

## 2. Quantité vendue

```dax
Quantité vendue =
SUM (Ventes[Quantité] )
```

* **Description :** Nombre total d’unités vendues.
* **Utilité métier :** Suivre les ventes en volume.

## 3. Montant brut

```dax
Montant brut =
SUM ( Ventes[Montant brut ] )
```

* **Description :** Total des ventes avant remise.
* **Utilité métier :** Comparer avec le CA HT pour voir le poids des remises.

## 4. Coût des ventes

```dax
Coût des ventes =
SUMX ( 
    Ventes,
    Ventes[Quantité] * RELATED ( Produits[Coût unitaire] )
)
```

* **Description :** Somme, ligne par ligne, de la quantité multipliée par le coût unitaire du produit.
* **Utilité métier :** Base du calcul de la marge.

## 5. Marge brute

```dax
Marge brute =
[CA HT] - [Coût des ventes]
```

* **Description :** CA HT moins le coût des ventes.
* **Utilité métier :** Mesurer le gain dégagé par les ventes.

## 6. Taux de marge

```dax
Taux de marge =
DIVIDE ( [Marge brute], [CA HT] )
```

* **Description :** Marge brute rapportée au CA HT.
* **Utilité métier :** Comparer la rentabilité des produits.

## 7. CA N-1

```dax
CA N-1 =
CALCULATE ( [CA HT], SAMEPERIODLASTYEAR ( Calendrier[Date] ) )
```

* **Description :** CA HT de la même période un an plus tôt.
* **Utilité métier :** Comparer d’une année sur l’autre.

## 8. Évolution CA

```dax
Évolution CA =
[CA HT] - [CA N-1]
```

* **Description :** Écart en dirhams entre le CA HT et le CA N-1.
* **Utilité métier :** Chiffrer la hausse ou la baisse.

## 9. Évolution CA %

```dax
Évolution CA % =
DIVIDE ( [Évolution CA], [CA N-1] )
```

* **Description :** Évolution du CA rapportée au CA N-1.
* **Utilité métier :** Identifier les progressions et les reculs.

## 10. CA cumulé annuel

```dax
CA cumulé annuel =
CALCULATE ( 
    [CA HT],
    DATESYTD ( Calendrier[Date] )
)
```

* **Description :** CA HT cumulé depuis le 1er janvier.
* **Utilité métier :** Suivre la progression dans l’année.

## 11. Écart objectif

```dax
Écart objectif =
[CA HT] - [Objectif CA]
```

* **Description :** CA HT moins l’objectif.
* **Utilité métier :** Chiffrer le manque ou le dépassement.

## 12. Taux d'atteinte

```dax
Taux d'atteinte =
DIVIDE ( [CA HT], [Objectif CA] )
```

* **Description :** CA HT rapporté à l’objectif.
* **Utilité métier :** Évaluer la réalisation des objectifs.

## 13. Rang produit CA

```dax
Rang produit CA =
RANKX ( 
    ALL ( Produits[Désignation] ), 
    [CA HT], 
    , 
    DESC 
)
```

* **Description :** Classement des désignations de produits selon le CA HT.
* **Utilité métier :** Repérer les meilleurs produits.

## 14. Nb commandes

```dax
Nb commandes =
DISTINCTCOUNT ( Ventes[N° Commande] )
```

* **Description :** Nombre de commandes distinctes.
* **Utilité métier :** Suivre le volume d’activité.

## 15. Panier moyen

```dax
Panier moyen =
DIVIDE([CA HT], [Nb commandes], 0)
```

* **Description :** CA HT moyen par commande.
* **Utilité métier :** Analyser la valeur des commandes.

## 16. Objectif CA

```dax
Objectif CA =
SUM ( Objectifs[Objectif] )
```

* **Description :** Somme des objectifs de chiffre d’affaires.
* **Utilité métier :** Référence de performance commerciale.
