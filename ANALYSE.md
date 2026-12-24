# En 2026, les modèles de fondation ont-ils déjà détrôné les approches connues ?

Pour : Karim — Rédigé par : Hamza — Date : 22 décembre 2026

## En une phrase

Sur les mesures disponibles, les modèles connus et les références adaptées à la saisonnalité restent compétitifs : Prophet améliore nettement les deux références naïves en validation, mais le calendrier apporte surtout un gain modéré pour `centre` et presque aucun gain moyen pour `ocean`. Le modèle de fondation et l'évaluation finale sur l'année 2025-2026 restent à ajouter avant de conclure définitivement.

## Ce que montrent nos mesures

### Synthèse des performances temporaires

Toutes les erreurs ci-dessous sont calculées sur 26 horizons de 14 jours, du 1er juillet 2024 au 16 juin 2025. Les modèles sont entraînés uniquement avec les observations antérieures au point de départ.

| Modèle | MAE Centre | RMSE Centre | sMAPE Centre | MAE Océan | RMSE Océan | sMAPE Océan |
|---|---:|---:|---:|---:|---:|---:|
| Naïve à 1 jour | 29,486 | 35,264 | 41,451 % | 20,387 | 23,984 | 52,561 % |
| Naïve saisonnière à 7 jours | 29,750 | 36,536 | 40,742 % | 18,755 | 23,420 | 42,546 % |
| Prophet sans calendrier | 22,893 | 28,589 | 31,570 % | 13,113 | 16,661 | 31,253 % |
| Prophet avec calendrier | 21,988 | 27,338 | 30,391 % | 13,163 | 16,401 | 31,791 % |

### Lecture des résultats

- Les références naïves restent des lignes de base utiles. À `centre`, la naïve à 1 jour obtient une MAE de 29,486 contre 29,750 pour la naïve à 7 jours. À `ocean`, la référence à 7 jours est plus pertinente avec une MAE de 18,755 contre 20,387 pour la naïve à 1 jour : les rythmes hebdomadaires comptent davantage pour ce site.
- Prophet sans calendrier bat clairement les références. La MAE passe de 29,486 à 22,893 à `centre` et de 18,755 à 13,113 à `ocean` lorsqu'on compare à la meilleure référence disponible pour chaque hôtel. Les gains sont donc respectivement d'environ 22 % et 30 %.
- Le calendrier améliore principalement `centre`. Avec les régresseurs, la MAE baisse de 22,893 à 21,988 à `centre`, soit environ 0,905 client par jour en moyenne. À `ocean`, elle passe de 13,113 à 13,163 : l'apport moyen est négligeable, voire légèrement défavorable sur cet échantillon.
- Les erreurs relatives restent plus élevées à `ocean` sur le sMAPE. Cela ne signifie pas que les prévisions y sont forcément moins bonnes en valeur absolue : le volume moyen d'arrivées y est inférieur à celui de `centre`, ce qui amplifie les écarts relatifs.
- Les ruptures et les saisonnalités rendent une référence locale insuffisante. Prophet modélise les tendances, les saisons annuelle et hebdomadaire, tandis que le calendrier apporte une information supplémentaire pour les fêtes, vacances et événements professionnels.

### Protocole retenu

La validation utilise 26 points de départ tous les 14 jours. Pour chaque bloc, seul l'historique strictement antérieur est accessible. Le réglage est limité aux données jusqu'au 30 juin 2025 ; la période juillet 2025-juillet 2026 ne doit être utilisée qu'une seule fois, après figement des deux versions Prophet.

Les métriques principales sont la MAE, le RMSE et le sMAPE. La MAE mesure l'écart moyen en nombre de clients et sert de critère principal de comparaison. Le RMSE permet de détecter les fortes erreurs sur les pics. Le sMAPE compare les performances relatives lorsque les niveaux moyens des deux hôtels diffèrent.

### Modèle de fondation

La comparaison avec un modèle de fondation reste à réaliser dans le notebook 02. Le modèle Chronos reste le candidat identifié dans la veille, mais aucune mesure finale ne peut être attribuée à une fondation avant son téléchargement, son exécution avec le même horizon et son évaluation sur 2025-2026. Il ne faut pas déduire sa supériorité uniquement de sa taille ou de son pré-entraînement.

## Variabilité et limites

- Les points de départ couvrent plusieurs saisons, mais les horizons se chevauchent par l'historique utilisé. Les écarts doivent donc être interprétés comme une mesure temporelle robuste, pas comme un intervalle statistique définitif.
- Les données sont quotidiennes, fictives et limitées à deux hôtels. Elles ne représentent pas tous les hôtels, toutes les régions ni toutes les catégories de voyageurs.
- La validation couvre une partie de la période étudiée, mais le test final d'une année entière n'a pas encore été réalisé. Les résultats peuvent changer sur les vacances, fêtes et événements rares.
- Certaines variables du calendrier sont peu fréquentes : elles peuvent avoir peu d'exemples pour les salons, congrès ou dates exceptionnelles. Leur effet doit être confirmé sur plusieurs occurrences.
- Prophet peut être sensible aux changements ponctuels de niveau et à la spécification de la tendance. Le réglage réalisé sur quatre points de départ et la variabilité sur plusieurs graines doivent être rapportés avec prudence.
- Le modèle de fondation n'a pas été testé sur les données finales, donc l'affirmation « détrôné » n'est pas encore démontrée.

## Réponse à la question

**À ce stade, les approches classiques ne sont pas détrônées.** Une référence saisonnière reste nécessaire pour mesurer le gain réel, et Prophet apporte une amélioration substantielle sans pré-entraînement, en particulier sur `ocean`. L'apport du calendrier est réel mais localisé : visible à `centre`, faible à `ocean`.

Le verdict final dépendra de trois éléments :

1. le score du modèle de fondation sur l'année 2025-2026 ;
2. sa performance après comparaison directe aux deux versions Prophet et aux références naïves ;
3. sa stabilité sur les saisons, les jours d'événement, les différents horizons et les pics d'arrivées.

## Conséquences pour le client

- **Précision :** Prophet offre une amélioration utile par rapport aux références et peut réduire l'écart moyen d'environ 6 à 7 arrivées par jour à `centre` et de 5 à 6 arrivées à `ocean`, selon la référence comparée.
- **Coût :** un entraînement Prophet peut être raisonnable sur CPU, mais l'évaluation complète entraîne 52 modèles — deux hôtels sur 26 horizons. Le réglage multiple augmente encore le temps de calcul.
- **Maintenance :** Prophet reste explicable et les régresseurs calendaires peuvent être vérifiés, supprimés ou ajustés. La mise à jour régulière des données et du modèle est nécessaire pour suivre les ruptures.
- **Risques :** le modèle peut sous-estimer ou surestimer les événements rares. Les variables du calendrier doivent donc être utilisées avec validation temporelle et surveillance des erreurs, pas comme une garantie automatique.
- **Décision recommandée à court terme :** conserver Prophet comme référence classique forte, garder une ligne de base saisonnière à 7 jours, puis lancer l'évaluation finale du modèle de fondation dans un environnement séparé. Déployer uniquement le modèle qui conserve son gain sur l'année finale, les jours d'événement et les horizons courts.
