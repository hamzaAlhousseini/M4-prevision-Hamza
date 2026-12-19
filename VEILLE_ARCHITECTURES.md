# Veille : architectures de prévision de séries temporelles

Binôme : Hamza — Date de la veille : 19 décembre 2026

## Nos séries en quelques lignes

Nous disposons de **1 461 observations quotidiennes**, du 1er juillet 2021 au 30 juin 2025, pour les hôtels **centre** et **ocean**. Les deux séries sont continues, sans valeur manquante. Les arrivées moyennes sont respectivement d'environ **66** et **39** clients par jour, avec une dispersion plus forte à Lisbonne (écart-type : 35 contre 20 pour l'océan).

Les deux profils présentent un **cycle annuel**, une **saisonnalité hebdomadaire** et un **bruit irrégulier**. À centre, avril est le mois moyen le plus élevé (85,9) et vendredi est le jour le plus élevé (76,0) ; le bruit résiduel vaut environ 30,9. À ocean, avril est également très chargé (59,5), samedi est le jour moyen le plus élevé (45,0) et le bruit résiduel vaut 17,8. Des changements ponctuels de niveau, détectés comme ruptures apparentes, sont visibles sur la période, notamment au printemps.

Le calendrier fournit des **variables externes connues à l'avance** : jours fériés et veille de jours fériés, fêtes de fin d'année, vacances britanniques, espagnoles et françaises, salons et congrès professionnels. Elles sont utiles pour modéliser les pics ou creux liés à l'activité touristique et aux événements à Lisbonne. Pour prévoir à **14 jours**, une architecture simple et interprétable ou un modèle neural rapide peut les utiliser ; un modèle doit aussi apprendre les rythmes hebdomadaire et annuel avec 1 461 points par série.

## Architectures recensées

| Architecture | Famille | Source (lien, date) | Principe | Données nécessaires | Variables externes ? | Coût d'entraînement sur processeur | Bibliothèque |
|---|---|---|---|---|---|---|---|
| SNaive / saisonnière naïve | Statistique de référence | [statsmodels — Time Series analysis](https://www.statsmodels.org/stable/tsa.html), consulté le 19/12/2026 | Répète la valeur observée il y a une saison ; ici, une semaine peut constituer la saison naturelle. | Historique quotidien propre ; période saisonnière. | Non directement ; il faut ajouter les effets extérieurs séparément. | Très faible, quasi instantané. | statsmodels |
| SARIMA | Statistique | [statsmodels — SARIMAX](https://www.statsmodels.org/stable/examples/notebooks/generated/statespace_sarimax_stata.html), consulté le 19/12/2026 | Modèle autorégressif avec moyennes mobiles, différenciation et saisonnalité. | Série régulière et suffisamment longue ; recherche d'ordres en validation temporelle. | Oui, via les variables exogènes de SARIMAX. | Faible à moyen selon les ordres et le nombre de régressions. | statsmodels |
| Prophet | Modèle additif | [Prophet — Documentation](https://facebook.github.io/prophet/docs/quick_start.html), consultée le 19/12/2026 | Décompose tendance, saisonnalités annuelle et hebdomadaire, jours fériés et régresseurs. | Série avec date et valeur ; données de calendrier optionnelles. | Oui, via les fêtes et les régressions. | Faible à moyen sur CPU sur cette taille de données. | prophet |
| N-BEATS | Réseau neural | [NeuralForecast — N-BEATS](https://nixtlaverse.nixtla.io/neuralforecast/models.nbeats.html), consulté le 19/12/2026 | Empile des blocs fully connected pour apprendre les motifs locaux et la tendance. | Fenêtres historiques régulières ; généralement beaucoup d'exemples. | Selon l'implémentation, via des covariables historiques ou futures. | Moyen ; plusieurs époques et réglages peuvent prendre du temps sur CPU. | neuralforecast |
| PatchTST | Transformer fondé sur des fenêtres | [Hugging Face — PatchTST](https://huggingface.co/docs/transformers/model_doc/patchtst), consulté le 19/12/2026 | Découpe la série en patches puis apprend les dépendances temporelles avec un Transformer. | Longue série quotidienne, fenêtres d'entrée et horizon fixé. | Possibilité d'incorporer des covariables selon la variante. | Moyen à élevé sur CPU ; moins adapté si le modèle est surdimensionné. | transformers |
| Chronos | Modèle de fondation pré-entraîné | [Amazon Chronos — Documentation](https://aws.amazon.com/blogs/machine-learning/introducing-chronos-a-foundation-model-for-zero-shot-time-series-forecasting/), consulté le 19/12/2026 | Utilise un modèle pré-entraîné pour produire des prévisions probabilistes sans réentraînement sur chaque série. | Séries historiques régulières ; contexte suffisant pour le modèle. | Non nativement dans la version simple ; les fêtes peuvent être ajoutées à l'analyse ou par post-traitement. | Inférence CPU généralement faible à moyenne ; chargement du modèle téléchargé requis. | chronos / transformers |

## Architectures retenues

| Membre du binôme | Architecture | Pourquoi, au regard de nos séries et de nos contraintes |
|---|---|---|
| Hamza | Prophet | Adapté aux saisonnalités annuelle et hebdomadaire visibles, simple à intégrer au calendrier, rapide sur CPU et fourni avec des intervalles de prévision. |
| Hamza | N-BEATS ou PatchTST | À comparer comme alternative non linéaire ; elle peut apprendre des interactions complexes, mais demande davantage de réglages, de données et de temps CPU. |


