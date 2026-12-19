# Protocole d'évaluation

Binôme : Hamza — Fixé le : 19 décembre 2026

## Découpage dans le temps

- Entraînement initial : 1er juillet 2021.
- Réglage : validation progressive sur les données du 1er juillet 2024 au 30 juin 2025.
- Validation croisée dans le temps : 26 points de départ du 1er juillet 2024 au 16 juin 2025, espacés de 14 jours. Pour chaque point de départ, l'entraînement utilise uniquement les observations strictement antérieures. La même fenêtre progressive est utilisée pour tous les modèles.
- Évaluation finale : du 1er juillet 2025 au 30 juin 2026, utilisée une seule fois après sélection définitive des architectures et de leurs hyperparamètres.

## Prévision demandée

- Horizon : 14 jours.
- Points de départ des prévisions : 26 dates du 1er juillet 2024 au 16 juin 2025, une tous les 14 jours, puis chaque bloc de prévision couvre exactement 14 jours consécutifs.
- Informations disponibles à chaque point de départ : toutes les arrivées antérieures au point de départ et les variables du calendrier jusqu'à la fin de l'horizon. Les arrivées du bloc à prévoir ne sont jamais accessibles au modèle.
- Blocage des fuites : aucune observation postérieure au point de départ, aucun réglage dépendant de l'année 2025-2026 et aucune standardisation ajustée avec les données futures.
- Reproductibilité : les graines aléatoires sont fixées à chaque entraînement et tous les modèles utilisent le même découpage et la même fonction d'évaluation.

## Références naïves

| Référence | Définition | MAE Centre | MAE Océan |
|---|---|---|---|
| Naïve à 1 jour | Chaque jour de l'horizon reprend la dernière arrivée connue. | 29,486 | 20,387 |
| Naïve saisonnière à 7 jours | Les 14 jours reprennent le motif des 7 derniers jours disponibles. | 29,750 | 18,755 |

## Métriques

| Métrique | Définition | Pourquoi |
|---|---|---|
| MAE | Moyenne des écarts absolus entre les arrivées réelles et prévues : `mean(|y - y_pred|)`. | Mesure l'erreur moyenne en nombre de clients et reste facile à interpréter pour l'hôtel. |
| RMSE | Racine de la moyenne des écarts au carré : `sqrt(mean((y - y_pred)^2))`. | Pénalise davantage les erreurs importantes, notamment les pics d'arrivées. |
| sMAPE | `mean(200 * |y - y_pred| / (|y| + |y_pred|))`, exprimé en pourcentage. | Permet de comparer les erreurs relatives entre les hôtels malgré leurs niveaux moyens différents. |


