# Note de Synthèse & Recommandations Stratégiques

**À :** Direction Marketing
**De :** Consultant BI
**Objet :** Analyse de la performance marketing et recommandations pour le T4 2024

## 1. Analyse des Performances (T1-T3 2024)

L'analyse des données de ventes et de marketing a permis de dégager les tendances suivantes :

- **Chiffre d'Affaires Total :** 14 550 €
- **Coût Marketing Total :** 15 250 €
- **ROI Global :** -4.6%
- **Coût d'Acquisition Client (CAC) :** 1 271 €

Le ROI global est actuellement négatif, indiquant que les dépenses marketing sont supérieures au chiffre d'affaires directement généré. Cependant, les performances varient considérablement d'un canal à l'autre.

- **Google Ads** est le canal le plus rentable, générant un CA significatif par rapport à son coût.
- **Facebook Ads** a un coût élevé pour un retour sur investissement plus faible.
- Le segment client le plus rentable est celui des **30-40 ans en France et en Allemagne**.

## 2. Recommandations Stratégiques

1.  **Réallouer le budget vers Google Ads :** Je recommande de transférer 20% du budget de Facebook Ads vers Google Ads. Google Ads montre un ROI nettement supérieur et un CAC plus faible. Cette action vise à maximiser le retour sur les dépenses publicitaires les plus efficaces.

2.  **Lancer une campagne ciblée sur le segment "30-40 ans - Allemagne" :** Ce segment présente le panier moyen le plus élevé mais un faible nombre de clients. Une campagne ciblée (via Emailing ou Google Ads) pourrait augmenter significativement le CA avec un investissement maîtrisé.

3.  **Optimiser les campagnes Facebook Ads autour de la conversion "En Ligne" :** Les campagnes Facebook génèrent du trafic mais peu de ventes à haute valeur. Il faut revoir le ciblage et les messages pour se concentrer sur les produits qui se vendent bien en ligne (ex: Produit 101) afin d'améliorer le ROI de ce canal.

## 3. Justifications Techniques

- **Modélisation en étoile :** Un schéma en étoile a été utilisé avec `Ventes` comme table de faits et `Clients`, `Marketing`, `Calendrier` comme dimensions. Ce modèle est standard en BI car il simplifie les requêtes et optimise drastiquement les performances des calculs DAX, assurant un tableau de bord fluide et réactif.
- **Mesure DAX pour le ROI :** Le ROI a été calculé avec la mesure `DIVIDE( ([CA Total] - [Coût Marketing]), [Coût Marketing] )`. L'utilisation de `DIVIDE` est une bonne pratique car elle gère automatiquement les divisions par zéro, évitant ainsi les erreurs dans les visuels si un canal n'a aucun coût associé.
