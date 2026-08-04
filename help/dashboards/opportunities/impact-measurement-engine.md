---
title: Moteur De Mesure D'Impact
description: Découvrez comment le moteur de mesure d’impact valide l’impact réel des optimisations déployées via Opportunity Workspace.
source-git-commit: d06acac997675bce05c7e314f9a5a3916343f065
workflow-type: tm+mt
source-wordcount: '769'
ht-degree: 0%

---


# Moteur De Mesure D&#39;Impact

Le moteur de mesure de l’impact vérifie si une optimisation déployée via Opportunity Workspace a réellement amélioré votre visibilité de l’IA, transformant une recommandation déployée en un résultat mesurable et vérifié.

Pour les types d’opportunité pris en charge, tels que **Recover Visibilité du contenu**, le moteur de mesure d’impact mesure automatiquement les performances d’optimisation et affiche les résultats clés dans Opportunity Workspace. Lorsqu’une optimisation éligible est déployée, Adobe Brand Visibility :

1. Capture les performances de base avant de déployer l’optimisation.
1. Déploie l’optimisation sur les URL sélectionnées.
1. Mesure les performances sur une période d’évaluation fixe.
1. Compare les résultats avant et après l’optimisation.
1. Génère une analyse d’impact dans le Workspace d’opportunités.

Ce workflow fournit une expérience d’optimisation de bout en bout, depuis la recommandation jusqu’à l’impact mesurable, avec un effort manuel minimal.

![Carte de stratégie dans Opportunity Workspace présentant les résultats clés et le processus d’optimisation pour une stratégie de Visibilité du contenu de restauration terminée](/help/dashboards/opportunities/assets/impact-measurement-engine-overview.png)

![Résumé des performances présentant les valeurs de référence, de post-optimisation et de modification avec un graphique de tendance du taux de citation](/help/dashboards/opportunities/assets/impact-measurement-engine-performance-summary.png)

![Analyse détaillée présentant les mesures des Visibilités du contenu et la répartition des Performances des invites](/help/dashboards/opportunities/assets/impact-measurement-engine-detailed-analysis.png)

![Tableau des URL les plus performantes et Nouvelle répartition des URL citées par plateforme](/help/dashboards/opportunities/assets/impact-measurement-engine-top-url-performers.png)

## Questions fréquentes

**Combien de temps les mesures d’optimisation prennent-elles ?**

Les expériences de Visibilité du contenu de récupération se terminent généralement en environ deux semaines. Pendant ce temps, le moteur de mesure d’impact évalue en continu l’optimisation déployée avant de générer l’analyse d’impact.

**Comment sélectionner des URL pour l’optimisation ?**

Pour des résultats significatifs, nous vous recommandons d’inclure au moins 20 URL du filtre *URL à fort impact* dans chaque déploiement. Le filtre *URL à fort impact* identifie les pages les plus susceptibles de bénéficier de l’optimisation. Pour la Visibilité du contenu de récupération, il s’agit de pages que les agents d’IA ont du mal à lire et qui ont un trafic d’agent suffisant pour une mesure fiable.

Un échantillon plus grand permet de tenir compte de la variabilité naturelle des réponses de l&#39;IA et de produire des résultats plus fiables. Pour les clients en version d’évaluation, nous vous recommandons de déployer le maximum de 50 URL dans un seul déploiement, lorsque cela est possible.

**Dois-je utiliser le filtre des URL à fort impact pour déployer les optimisations ?**

Non. Vous pouvez optimiser n’importe quelle page. Cependant, les déploiements qui incluent des *URL à fort impact* sont plus susceptibles de remplir les critères de la mesure d’impact et de produire des résultats significatifs.

**Comment le moteur de mesure d’impact mesure-t-il l’impact de l’optimisation ?**

Lorsque vous déployez une opportunité prise en charge telle que la Visibilité du contenu de récupération, le moteur de mesure d’impact génère automatiquement un ensemble dédié d’invites de mesure adaptées aux URL sélectionnées. Ces invites mesurent les performances actuelles des pages avant d&#39;être optimisées, puis sont réexécutées tout au long de la période de post-optimisation afin de quantifier les modifications apportées aux réponses de l&#39;IA.

**Où puis-je consulter les invites de mesure ? Est-ce que ces chiffres sont pris en compte dans mon quota Prompt ?**

Les invites de mesure utilisées pour l’expérience sont disponibles dans la stratégie correspondante dans le Workspace d’opportunités. Ces invites sont créées spécifiquement pour l&#39;expérience et ne restent actives que pendant la période de mesure.

Pour garantir une évaluation objective, ils sont séparés de votre bibliothèque d&#39;invites, ne sont pas comptabilisés dans votre quota d&#39;invites et sont automatiquement retirés lorsque la période de mesure se termine. Cela permet de s’assurer que vos mesures de Présence des marques continues ne sont pas affectées par les expériences.

**Quel type d’informations fournit le moteur de mesure d’impact ?**

Pour les déploiements de Visibilités du contenu de récupération, le moteur de mesure d’impact signale principalement les modifications du taux de citation et de la Visibilité du contenu, ainsi que des informations supplémentaires telles que les URL les plus performantes, les URL nouvellement citées et les invites qui ont affiché des performances améliorées. Ces informations sont disponibles dans la stratégie correspondante créée dans le Workspace d’opportunités.

**L’analyse d’impact fournit-elle des informations sur chaque URL du déploiement ?**

Non. Chaque page sélectionnée est optimisée, mais le moteur de mesure d’impact ne peut mesurer que les pages avec suffisamment de données pour produire des résultats fiables. L’analyse utilise un sous-ensemble représentatif de vos URL déployées pour refléter l’impact d’optimisation global.

**Le caractère saisonnier peut-il affecter les résultats de l’analyse ?**

Non. Impact Measurement Engine évalue un ensemble fixe d’invites de mesure avant et après le déploiement, ce qui permet d’obtenir une comparaison des pommes avec les pommes. Bien que le caractère saisonnier puisse avoir une incidence sur des mesures telles que le trafic sur le site web ou la popularité des pages, il n’affecte pas les améliorations du taux de citation ou des Visibilités du contenu signalées par l’analyse d’impact.

**Pourquoi est-ce que je ne vois pas d’analyse d’impact pour mon déploiement ?**

L’analyse d’impact est générée uniquement pour les déploiements éligibles. Pour être qualifié, un déploiement doit :

* Incluez au moins 20 URL à partir du filtre *URL à fort impact*
* Tenez compte des opportunités prises en charge, telles que la Visibilité du contenu de récupération.

Si ces critères ne sont pas remplis, vos pages sont toujours optimisées, mais une analyse d’impact peut ne pas être générée.

**Puis-je modifier mes pages pendant la période de mesure ?**

Nous vous recommandons d’éviter d’autres modifications de contenu des pages incluses dans le déploiement pendant la période de mesure. Le fait de conserver ces pages inchangées permet de s’assurer que toute amélioration mesurée peut être attribuée en toute confiance à l’optimisation déployée.
