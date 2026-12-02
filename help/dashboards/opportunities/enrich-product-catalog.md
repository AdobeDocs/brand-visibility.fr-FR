---
title: Enrichissement du catalogue de produits
description: Découvrez comment Adobe Brand Visibility identifie les produits dotés de descriptions génériques ou techniquement denses et comment les améliorer à l’aide d’enrichissements narratifs générés par l’IA optimisés par Adobe Commerce.
feature: Opportunities
autotag-review: '2026-07-15T17:49:49.047Z'
TQID: 'https://experienceleague.adobe.com/icskl9CwYYRbnFNXWLflduAD9Eba1y4xtXTKaebh-hs'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
subfeature_v2:
  - id: a6256a78-8814-462c-9627-86699b39cee1
    internal-label: Commerce
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 4919b6b556b3357a054ae01a3f7c15cfa6821afc
workflow-type: tm+mt
source-wordcount: '1288'
ht-degree: 96%
---

# Enrichissement du catalogue de produits

Les LLM tentent de connecter les attributs de produit à la valeur réelle, aux cas d’utilisation et à l’intention d’achat. Lorsque les noms et descriptions de produits ne communiquent pas clairement cette valeur, vos produits sont moins susceptibles d’être cités ou recommandés, ou encore de faire l’objet d’une découverte pilotée par l’IA. En effet, les agents IA raisonnent par le biais de relations, et non de champs de données brutes. Une fiche produit avec un nom du type « Coffee Grinder X200 » et une description énumérant les caractéristiques techniques (puissance du moteur, réglages de mouture, etc.) ne donne à un LLM que très peu d’éléments à exploiter lorsqu’une personne recherche « le meilleur moulin à espresso pour amateur ».

L’opportunité d’enrichissement du catalogue de produits identifie les produits de votre catalogue Commerce dont les noms et descriptions sont trop génériques, trop denses sur le plan technique ou trop ambigus pour être interprétés avec précision par les ILM. Optimisée par Adobe Commerce, elle génère des enrichissements narratifs et riches en intentions pour les noms et descriptions de vos produits et les applique directement à votre catalogue Commerce en un seul clic.

Elle met en évidence deux mesures clés en un coup d’œil :

- **URL** — Liste des pages Détails du produit (produits de votre catalogue) dont la qualité d’enrichissement a été évaluée.
- **Trafic généré par l’IA agentique** — Nombre total de visites et d’interactions sur un site qui sont initiées et dirigées par des agents d’IA autonomes (tels que des assistants ou des robots optimisés par LLM) agissant au nom des personnes pour découvrir et récupérer du contenu, ou bien interagir avec ce dernier.

![Tableau de bord d’enrichissement du catalogue de produits](/help/dashboards/opportunities/assets/enrich-product-catalog-overview.png)

## Fonctionnement

L’agent de catalogue Adobe Commerce lit les données de votre catalogue de produits et analyse chaque SKU de produit, y compris tous ses attributs techniques, le contexte de la catégorie, les variantes, le nom et la description existants. Il identifie les produits pour lesquels le nom ou la description actuels ne communiquent pas de valeur pertinente pour l’acheteur et génère une alternative enrichie qui traduit les détails techniques dans un langage clair et aligné sur l’intention.

Par exemple, un produit appelé *« Coffee Grinder X200 »* avec une description énumérant « 18 réglages de mouture, moteur de 450 W » peut être enrichi pour expliquer que « Le X200 offre une régularité espresso digne d’un bistrot, car son système de mouture à 18 niveaux s’associe à un moteur à couple élevé pour des résultats reproductibles à la maison ». Les attributs tels que le prix et l’inventaire sont délibérément exclus de l’enrichissement. L’agent de catalogue se concentre sur les attributs générateurs de valeur qui expliquent ce qu’est le produit, comment il est utilisé et pourquoi il a de la valeur pour celui ou celle qui l’achète.

Les produits contenant des suggestions d’enrichissement sont affichés dans le tableau **URL avec des suggestions** hiérarchisé par impact d’enrichissement. Pour chaque produit identifié, Adobe Brand Visibility fournit les éléments suivants :

- **Nom actuel** — Nom du produit tel qu’il apparaît dans votre catalogue Adobe Commerce.
- **Nom mis à jour** — Nom de produit généré par l’IA et axé sur la valeur, qui communique aux LLM le contexte et l’intention pertinents pour les personnes qui achètent.
- **Description actuelle** — Description du produit tel qu’il apparaît dans votre catalogue Adobe Commerce.
- **Description suggérée** — Description générée par l’IA qui traduit les attributs techniques de votre produit en un récit qui aide les LLM à comprendre ce qu’est le produit, la valeur narrative et pourquoi il a de la valeur pour celui ou celle qui l’achète.

![Tableau des produits avec suggestions](/help/dashboards/opportunities/assets/enrich-product-catalog-suggestions.png)

## Produits avec suggestions

Le tableau **URL avec suggestions** répertorie tous les produits présentant des opportunités d’enrichissement. Pour chaque URL, vous pouvez effectuer les opérations suivantes :

- **Développez la ligne** pour afficher l’analyse IA et l’enrichissement proposé.
- **Modifiez** le nom ou la description du produit proposé avant la demande, afin de vous conformer aux directives de votre marque en matière de voix et de merchandising.
- **Déployez l’optimisation** pour les produits que vous souhaitez enrichir et publiez-la directement dans votre catalogue Adobe Commerce.
- **Marquez comme résolu** une fois l’enrichissement vérifié et appliqué.
- **Ignorez** les suggestions qui ne sont pas pertinentes pour votre stratégie de catalogue.

Les suggestions sont organisées en trois vues : **Suggestions actuelles**, **Suggestions fixes** et **Suggestions ignorées**. Une fois qu’un enrichissement est appliqué, il passe aux suggestions résolues avec le statut **Appliqué** et affiche une action **Afficher dans le catalogue** pour vérifier la mise à jour dans Adobe Commerce. Les enrichissements appliqués peuvent être restaurés à tout moment, en restaurant le nom et la description d’origine du produit.

<!--[Fixed suggestions with Applied status](/help/dashboards/opportunities/assets/enrich-product-catalog-fixed.png)-->

## Déploiement de l’optimisation

Une fois que vous avez révisé et éventuellement modifié les suggestions de vos produits sélectionnés, cliquez sur **Déployer les optimisations** pour publier le nom et la description du produit mis à jour dans votre catalogue Adobe Commerce. Une boîte de dialogue de confirmation affiche les produits sélectionnés et les modifications appliquées. Après confirmation, un écran de résultats confirme quels produits ont été correctement mis à jour.

Les enrichissements étant directement appliqués au catalogue Adobe Commerce, les noms et descriptions de produits mis à jour sont immédiatement disponibles sur tous les canaux qui utilisent votre catalogue, y compris vos storefronts, vos flux de publicités et toutes les intégrations directes de produits LLM. Cela garantit que chaque surface sur laquelle apparaît votre produit communique des informations cohérentes et de haute qualité. Consultez la [documentation Adobe Commerce](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/enrich-products/enrich-product-catalog) pour en savoir plus sur l’enrichissement du catalogue dans l’administration Commerce.

>[!NOTE]
>
>L’enrichissement du catalogue nécessite la connexion d’Adobe Brand Visibility à Adobe Commerce. Si votre instance Commerce n’est pas encore connectée à Adobe Brand Visibility, vous accédez à la configuration de la connexion avant que les enrichissements puissent être appliqués. [En savoir plus](../adobe-commerce-integration.md) sur la connexion d’Adobe Commerce on Cloud ou de Adobe Commerce Optimizer à Adobe Brand Visibility.

![Boîte de dialogue Appliquer les enrichissements](/help/dashboards/opportunities/assets/enrich-product-catalog-deploy.png)

## Tester l’opportunité avec la démo

Découvrez l’opportunité Enrichir le catalogue de produits en action dans l’environnement de démonstration Frescopa.

[Afficher le catalogue de produits enrichi dans la démonstration de Frescopa](https://play.bv.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)

## Questions fréquentes

**Pourquoi les noms et descriptions de produits génériques nuisent-ils à la découvrabilité par l’IA ?**

Les LLM ne font pas correspondre les produits aux requêtes des personnes qui achètent en recherchant une simple correspondance de mots-clés. Ils réfléchissent aux relations, en établissant un lien entre ce qu’une personne qui achète a l’intention de trouver et ce que fait réellement un produit, à qui il est destiné et comment il se compare aux autres produits. Un nom ou une description de produit qui répertorie les spécifications techniques sans communiquer de valeur réelle donne très peu de contexte à un LLM. Votre produit est moins susceptible d’être cité lorsqu’une personne qui achète pose une question pertinente, même si votre produit correspond est celui qui correspond le mieux à ses besoins.

**Quels attributs de produit l’agent de catalogue utilise-t-il pour générer des enrichissements ?**

L’agent de catalogue utilise des attributs orientés valeur dans votre catalogue Commerce, qui aident les gestionnaires de sites à comprendre ce qu’est un produit, comment il est utilisé et pourquoi il a de la valeur au yeux de la personne qui achète. Attributs qui génèrent de la valeur, tels que les fonctionnalités du produit, les cas d’utilisation, les propriétés de matériau, le contexte de catégorie et les détails de compatibilité. Les attributs tels que le prix et les niveaux de stock sont délibérément exclus, car ils ne contribuent pas à la compréhension sémantique du produit et peuvent rendre les descriptions moins durables à mesure que les conditions changent.

**Puis-je modifier l’enrichissement généré par l’IA avant de l’appliquer ?**

Oui. Chaque suggestion comprend un aperçu modifiable du nom et de la description du produit proposé. Vous pouvez modifier l’enrichissement pour qu’il corresponde à la voix de votre marque, corriger les inexactitudes ou incorporer du contexte supplémentaire avant de l’appliquer à votre catalogue.

**L’enrichissement va-t-il changer ce que les personnes voient sur ma vitrine ?**

Oui, les personnes verront le nom et la description du produit mis à jour sur le storefront, ainsi que tous les autres canaux provenant de votre catalogue Commerce. C’est intentionnel : l’objectif est d’améliorer la façon dont votre produit est compris partout, et pas seulement par les agents, et aussi d’éviter les risques d’occultation.

**Que se passe-t-il dans mes autres canaux de vente lorsque j’applique un enrichissement ?**

Comme l’enrichissement est écrit directement dans votre catalogue Adobe Commerce, il se propage automatiquement à tous les canaux qui utilisent votre catalogue de commerce comme source de vérité, y compris plusieurs storefronts, pipelines de publicité et tous flux directs de produits LLM. Cela permet d’assurer la cohérence de la marque et des informations cohérentes sur les produits pour les LLM explorant à Internet pour vos produits.

**Puis-je annuler un enrichissement si le résultat ne me satisfait pas ?**

Oui. Les enrichissements appliqués peuvent être restaurés à tout moment à partir de la vue Suggestions résolues, en restaurant le nom et la description d’origine du produit dans votre catalogue Adobe Commerce.
