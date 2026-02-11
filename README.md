# Analyse des ventes – Tableau de bord Power BI 


## Description du projet

Ce projet consiste à la réalisation d’un **tableau de bord interactif sous Power BI** permettant l’analyse des ventes de l’année 2024.  
Il a été réalisé dans un cadre académique de **data visualisation** et couvre l’ensemble du processus Power BI : préparation des données, modélisation, DAX, visualisation et sécurité.

---

## Objectifs

- Analyser les performances de ventes par **région**, **produit** et **période**
- Construire un **modèle de données en étoile**
- Créer des **indicateurs clés de performance (KPI)** avec DAX
- Concevoir un **rapport interactif et narratif**
- Implémenter une **sécurité au niveau des lignes (RLS)**

---

## Modélisation des données

Le modèle repose sur une **architecture en étoile** :

- **Fact_Sales** : table de faits (Revenue, Profit, Units Sold)
- **Dim_Date** : calendrier (Date, Année, Mois, Numéro du mois)
- **Dim_Product** : produits et catégories
- **Dim_Region** : régions
- **Dim_Salesperson** : vendeurs

Les relations sont de type **un-à-plusieurs (*:1)** avec un filtrage croisé à sens unique.

---

## Mesures DAX principales :

### Mesures simples
- Total Revenue  
- Total Profit  
- Total Units Sold  
- Nombre de transactions  
- Montant moyen par transaction  

### Mesures avancées
- Croissance du chiffre d’affaires **mois sur mois (MoM)**
- Classement des produits par chiffre d’affaires (**RANKX**)
- Mesures temporelles basées sur la table calendrier

---

## Structure du rapport Power BI :

Le rapport Power BI est structuré autour d’une **page principale**, déclinée et dupliquée afin de mettre en évidence différents axes d’analyse.

### Analyse globale et stratégique des ventes
- Indicateurs clés (KPI) :
  - Total Revenue
  - Total Profit
  - Revenue Growth % (MoM)
  - Average Revenue per Transaction
- Évolution mensuelle du chiffre d’affaires
- Répartition du chiffre d’affaires par région
- Segments interactifs (région, mois, catégorie, produit)

### Analyse produits
- Chiffre d’affaires par produit
- Tableau récapitulatif incluant :
  - Chiffre d’affaires
  - Profit
  - Classement des produits (RANKX)
- Part du chiffre d’affaires par catégorie

### Analyse géographique
- Carte interactive représentant la répartition géographique du chiffre d’affaires
- Analyse par région (North, South, East, West)

### Sécurité des données (RLS)
- Mise en place de rôles de sécurité par région
- Test des rôles via la fonctionnalité **“Voir comme”**
- Preuve visuelle du filtrage des données selon l’utilisateur

### Analyse interactive (Q&A)
- Utilisation du visuel **Questions & Réponses (Q&A)**
- Exploration des données via des requêtes en langage naturel

---

## Sécurité des données (RLS)

Un mécanisme de **Row-Level Security (RLS)** a été mis en place afin de restreindre l’accès aux données selon la région de l’utilisateur.

Exemples de rôles :
- `RLS_Region_North`
- `RLS_Region_South`

Les rôles ont été testés à l’aide de la fonctionnalité **“Voir comme”** de Power BI.

---

## Outils utilisés

- **Power BI Desktop**
- **Power Query**
- **DAX**
- **Microsoft Excel**


