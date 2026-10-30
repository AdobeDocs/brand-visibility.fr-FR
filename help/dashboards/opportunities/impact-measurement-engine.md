---
title: Moteur de mesure d’impact
description: Découvrez comment le moteur de mesure d’impact valide l’impact réel des optimisations déployées via l’espace de travail des opportunités.
source-git-commit: a3f5600ea4cd3644b6210c9594eb0fa25c512f9e
workflow-type: tm+mt
source-wordcount: '813'
ht-degree: 69%
---

# Moteur de mesure d’impact

Le moteur de mesure d’impact vérifie si une optimisation déployée via l’espace de travail des opportunités a réellement amélioré votre visibilité par l’IA, transformant une recommandation déployée en un résultat mesurable et vérifié.

Pour les types d’opportunité pris en charge, tels que **Récupérer la Visibilité du contenu, Ajouter la table des matières et Ajouter des résumés compatibles avec LLM** le moteur de mesure d’impact mesure automatiquement les performances d’optimisation et affiche les résultats clés dans Opportunity Workspace. Lorsqu’une optimisation éligible est déployée, Adobe Brand Visibility :

1. Capture les performances de base avant de déployer l’optimisation.
1. Déploie l’optimisation sur les URL sélectionnées.
1. Mesure les performances sur une période d’évaluation fixe.
1. Compare les résultats avant et après l’optimisation.
1. Génère une analyse d’impact dans l’espace de travail des opportunités.

Ce workflow fournit une expérience d’optimisation de bout en bout, depuis la recommandation jusqu’à l’impact mesurable, avec un effort manuel minimal. [Voir la présentation de la démonstration](https://experienceleague.adobe.com/en/docs/brand-visibility-learn/tutorials/measurement/how-does-the-impact-measurement-engine-work).

![Carte de stratégie dans l’espace de travail des opportunités présentant les résultats clés et le processus d’optimisation pour une stratégie de récupération de visibilité du contenu terminée](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Résumé des performances présentant les valeurs de référence, de post-optimisation et de modification avec un graphique de tendance du taux de citation](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Analyse détaillée présentant les mesures de visibilité du contenu et la répartition des performances des prompts](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tableau des URL les plus performantes et répartition par plateforme des nouvelles URL citées](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Questions fréquentes

**Quelle est la durée des mesures d’optimisation ?**

Les expériences de récupération de la visibilité du contenu se terminent généralement en environ deux semaines. Pendant ce temps, le moteur de mesure d’impact évalue en continu l’optimisation déployée avant de générer l’analyse d’impact.

**Comment sélectionner des URL pour l’optimisation ?**

Pour des résultats significatifs, nous vous recommandons d’inclure au moins 20 URL du filtre *URL à potentiel élevé* dans chaque déploiement. Le filtre *URL à potentiel élevé* identifie les pages les plus susceptibles de bénéficier de l’optimisation. Pour la récupération de la visibilité du contenu, il s’agit de pages que les agents IA ont du mal à lire et qui présentent un trafic généré par l’IA agentique suffisant pour une mesure fiable.

Un échantillon plus grand permet de tenir compte de la variabilité naturelle des réponses de l’IA et de produire des résultats plus fiables. Pour les clients en version d’évaluation, nous vous recommandons de déployer le maximum de 50 URL dans un seul déploiement, lorsque cela est possible.

**Dois-je utiliser le filtre URL à impact élevé pour déployer les optimisations ?**

Non. Vous pouvez optimiser n’importe quelle page. Cependant, les déploiements qui incluent des *URL à fort potentiel* sont plus susceptibles de permettre la mesure de l’impact et de produire des résultats significatifs.

**Comment le moteur de mesure d’impact mesure-t-il l’impact de l’optimisation ?**

Lorsque vous déployez une opportunité prise en charge telle que la récupération de la visibilité du contenu, le moteur de mesure d’impact génère automatiquement un ensemble dédié de prompts de mesure adaptés aux URL sélectionnées. Ces invites mesurent les performances actuelles des pages avant d&#39;être optimisées, puis sont réexécutées tout au long de la période de post-optimisation afin de quantifier les modifications apportées aux réponses de l&#39;IA.

**Où puis-je consulter les prompts de mesure ? Est-ce que ces chiffres sont pris en compte dans mon quota de prompts ?**

Les prompts de mesure utilisés pour l’expérience sont disponibles dans la stratégie correspondante de l’espace de travail des opportunités. Ces prompts sont créés spécifiquement pour l&#39;expérience et ne restent actifs que pendant la période de mesure.

Pour garantir une évaluation objective, ils sont séparés de votre bibliothèque d&#39;invites, ne sont pas comptabilisés dans votre quota d&#39;invites et sont automatiquement retirés lorsque la période de mesure se termine. Cela permet de s’assurer que vos mesures de présence de la marque en cours ne sont pas affectées par les expériences.

**Quel type d’informations fournit le moteur de mesure d’impact ?**

Pour les opportunités prises en charge, le moteur de mesure d’impact signale principalement les modifications du taux de citation, ainsi que des informations supplémentaires telles que les URL les plus performantes, les URL nouvellement citées et les invites qui ont affiché des performances améliorées. Ces informations sont disponibles dans la stratégie correspondante créée dans l’espace de travail des opportunités.

**L’analyse d’impact fournit-elle des informations sur chaque URL du déploiement ?**

Non. Chaque page sélectionnée est optimisée, mais le moteur de mesure d’impact ne peut mesurer que les pages avec suffisamment de données pour produire des résultats fiables. L’analyse utilise un sous-ensemble représentatif de vos URL déployées pour refléter l’impact d’optimisation global.

**Le caractère saisonnier peut-il affecter les résultats de l’analyse ?**

Non. Le moteur de mesure d’impact évalue un ensemble fixe de prompts de mesure avant et après le déploiement, ce qui permet d’obtenir une comparaison des mêmes éléments étudiés. Bien que le caractère saisonnier puisse avoir une incidence sur des mesures telles que le trafic sur le site web ou la popularité des pages, il n’affecte pas les améliorations du taux de citation ou de la visibilités du contenu signalées par l’analyse d’impact.

**Pourquoi est-ce que je ne vois pas d’analyse d’impact pour mon déploiement ?**

L’analyse d’impact est générée uniquement pour les déploiements éligibles. Pour être qualifié, un déploiement doit :

* Incluez au moins 20 URL à partir du filtre *URL à potentiel élevé* dans un seul déploiement.
* Tenez compte des opportunités prises en charge, telles que la Visibilité du contenu de récupération, l’ajout d’une table des matières et l’ajout de résumés compatibles avec LLM.

Si ces critères ne sont pas remplis, vos pages seront toujours optimisées, mais la stratégie correspondante avec analyse d’impact peut ne pas être générée dans le Workspace d’opportunités.

**Puis-je modifier mes pages pendant la période de mesure ?**

Nous vous recommandons d’éviter d’autres modifications de contenu des pages incluses dans le déploiement pendant la période de mesure. Le fait de conserver ces pages inchangées permet de s’assurer que toute amélioration mesurée peut être attribuée en toute confiance à l’optimisation déployée.
