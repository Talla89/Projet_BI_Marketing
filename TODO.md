# TODO List - Projet Analyse Marketing

## Étape 1 : Exploration et Préparation des Données (ETL)

- [ ] Connecter les 3 sources de données (ventes, clients, marketing) dans Power Query (Power BI) ou Tableau Prep.
- [ ] Inspecter chaque table : vérifier les types de données, les valeurs manquantes (nulls), les doublons.
- [ ] Nettoyer les données :
  - [ ] Assurer que les dates sont au bon format.
  - [ ] Gérer les valeurs manquantes (si pertinent).
  - [ ] Créer une colonne "Chiffre d'Affaires" (`Quantite` \* `Prix_Unitaire`) dans la table des ventes.
- [ ] Créer une table de **Date** (Calendrier) pour permettre les analyses temporelles (Time Intelligence).

## Étape 2 : Modélisation des Données

- [ ] Organiser les tables selon un **schéma en étoile** :
  - [ ] Table de faits : `Ventes`.
  - [ ] Dimensions : `Clients`, `Marketing`, `Calendrier`.
- [ ] Créer les relations appropriées entre la table de faits et les dimensions.
- [ ] Masquer les colonnes inutiles dans la vue "Rapport" pour simplifier l'interface.

## Étape 3 : Création des Mesures (Calculs)

- [ ] **Mesures de base :**
  - [ ] `Chiffre d'Affaires Total` = SUM(Ventes[Chiffre d'Affaires])
  - [ ] `Coût Marketing Total` = SUM(Marketing[Cout_Campagne])
  - [ ] `Nombre de Ventes` = COUNT(Ventes[ID_Vente])
  - [ ] `Nombre de Nouveaux Clients` = DISTINCTCOUNT(Clients[ID_Client])
- [ ] **Mesures avancées (KPIs) :**
  - [ ] `Coût d'Acquisition Client (CAC)` = [Coût Marketing Total] / [Nombre de Nouveaux Clients]
  - [ ] `ROI Marketing` = ([Chiffre d'Affaires Total] - [Coût Marketing Total]) / [Coût Marketing Total]
  - [ ] `Panier Moyen` = [Chiffre d'Affaires Total] / [Nombre de Ventes]

## Étape 4 : Construction du Tableau de Bord (Dataviz & UX)

- [ ] Créer une page de synthèse ("Vue d'ensemble") avec les KPIs principaux.
- [ ] Créer une page d'analyse détaillée des canaux marketing.
- [ ] Utiliser des visuels pertinents (courbes, barres, carte, etc.).
- [ ] Ajouter des filtres interactifs (Slicers) : Date, Pays, Canal Marketing.
- [ ] Soigner le design : alignement, titres clairs, couleurs cohérentes.

## Étape 5 : Analyse et Synthèse

- [ ] Explorer le dashboard pour identifier des tendances et des insights.
- [ ] Rédiger la note de synthèse d'une page.
- [ ] Formuler 3 recommandations concrètes.
- [ ] Justifier un choix technique.
