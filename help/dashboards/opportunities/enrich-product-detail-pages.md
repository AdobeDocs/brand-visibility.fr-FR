---
title: Enrichissement de la page des détails du produit
description: Découvrez comment Adobe Brand Visibility identifie les pages de produits où les données de catalogue sont inaccessibles par les agents IA et comment récupérer cette visibilité à l’aide de l’optimisation basée sur le réseau Edge et des informations sur les catalogues de produits optimisées par Adobe Commerce.
feature: Opportunities
autotag-review: '2026-07-15T17:50:18.330Z'
TQID: 'https://experienceleague.adobe.com/UINqU57uqqbNJE3cV6zK56hxCcAmRrMMv-esNEfxqKI'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
subfeature_v2:
  - id: a6256a78-8814-462c-9627-86699b39cee1
    internal-label: Commerce
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 2d7e602237eaca26edfca66190c0afac2302bcbe
workflow-type: tm+mt
source-wordcount: '1234'
ht-degree: 98%
---

# Enrichissement des pages de détails du produit

Les agents IA peuvent uniquement recommander des produits qu’ils peuvent parfaitement comprendre. Sur la plupart des points de vente digitaux commerciaux, les pages de produits sont conçues pour les acheteurs et acheteuses humains. Par conséquent, ces produits reposent sur des onglets rendus par JavaScript, des panneaux pouvant être développés, des assistants d’achat, des modèles interactifs et des liens pour présenter des variantes de produits, des spécifications et des fonctionnalités. Les agents IA n’analysent pas en profondeur la page des détails des produits. De ce fait, ces données riches sur les produits ne sont jamais vues par les robots d’exploration LLM qui alimentent les découvertes pilotées par l’IA, même lorsqu’elles sont pleinement visibles par les visiteurs et visiteuses humains.

L’opportunité Enrichir les pages de détails des produits identifie les pages de produits de votre catalogue Adobe Commerce où cet écart de visibilité existe. Optimisée par le catalogue Adobe Commerce, elle compare ce à quoi les agents IA peuvent accéder sur le point de vente digital par rapport aux données complètes des produits disponibles dans votre catalogue et présente tous les attributs, variantes et profondeurs de vos caractéristiques de produit qui sont absents de la vue de l’agent IA.

Elle présente les mesures clés suivantes en un coup d’œil :

- **Pages de produits** : liste de toutes les pages de détails de produits identifiées avec un écart de visibilité des données de catalogue.
- **Trafic généré par l’IA agentique** : nombre total de visites et d’interactions sur un site qui sont initiées et dirigées par des agents IA autonomes (tels que des assistants ou des robots optimisés par LLM) agissant au nom des utilisateurs et utilisatrices pour découvrir, récupérer ou interagir avec du contenu.

![Tableau de bord Enrichir les pages de détails des produits](/help/dashboards/opportunities/assets/enrich-product-detail-pages-overview.png)

Cette opportunité peut être optimisée à l’aide de l’[optimisation Edge](https://experienceleague.adobe.com/fr/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge). Les optimisations sont transmises exclusivement aux agents IA sans impact sur les visiteurs et visiteuses humains (diffusion aux robots uniquement), appliquées à la couche CDN sans aucune modification du CMS ni du catalogue requise, et peuvent être effectives en quelques minutes sans intervention des équipes de développement, ce qui en fait un moyen de déploiement rapide et à faible risque pour les catalogues de produits volumineux.

## Fonctionnement

L’agent de catalogue Adobe Commerce lit l’ensemble des données de votre catalogue de produits, notamment les variantes, les relations de produits approfondies, les attributs, les facettes, les métadonnées des catégories et toutes les caractéristiques des produits. Il compare ensuite les données à ce qui est réellement accessible aux agents IA sur le PDP de point de vente digital correspondant. Les pages où les données de catalogue sont masquées dans les robots d’exploration d’IA sont présentées dans le tableau **URL avec suggestions**, classées par volume de trafic généré par l’IA agentique.

Pour chaque page produit concernée, Adobe Brand Visibility fournit ce qui suit :

- **Aperçu de l’analyse d’IA** : liste complète des informations de catalogue manquantes dans la vue de l’agent IA et des raisons pour lesquelles elles sont importantes pour la découverte de produits pilotée par LLM, y compris une liste de points de données récupérables tels que les variantes de produits, les options de taille, les spécifications du matériau et les détails de compatibilité, entre autres.

Le correctif est appliqué à l’aide de la fonctionnalité [Optimize at Edge](https://experienceleague.adobe.com/fr/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge) : capacité de déploiement en périphérie d’Adobe qui fournit, au niveau de la couche CDN, un instantané HTML pré-généré et optimisé pour l’IA aux agents utilisateurs et utilisatrices LLM. Cela permet de récupérer toutes les données de catalogue précédemment masquées (y compris les variantes de produits, les spécifications techniques et les détails de fonctionnalités) sans toucher votre catalogue Commerce ou l’interface d’utilisation du point de vente digital visible par les utilisateurs et utilisatrices humains.

![Tableau URL avec suggestions](/help/dashboards/opportunities/assets/enrich-product-detail-pages-suggestions.png)

## URL avec suggestions

Le tableau **URL avec suggestions** répertorie toutes les pages de produits identifiées qui bénéficient d’une optimisation. Pour chaque URL de produit, vous pouvez effectuer les opérations suivantes :

- **Afficher un aperçu** pour afficher l’analyse d’IA, y compris les informations de catalogue manquantes et la raison pour laquelle elles sont importantes pour la découvrabilité pilotée par l’IA.
- **Marquer comme corrigé** une fois que l’optimisation a été déployée et validée.
- **Ignorer** les suggestions qui ne sont pas pertinentes pour votre stratégie de merchandising.

Les suggestions sont organisées en trois vues : **Suggestions actuelles**, **Suggestions fixes** et **Suggestions ignorées**. Une fois qu’une suggestion est déployée, elle passe à la catégorie Suggestions corrigées avec un statut **Optimisé** et une action **Afficher en direct** pour vérifier que l’enrichissement est actif pour le trafic généré par l’IA agentique. Les suggestions corrigées peuvent être restaurées à tout moment.

## Déploiement de l’optimisation

Une fois que vous avez examiné les suggestions et sélectionné les pages de produits à optimiser, cliquez sur **Déployer les optimisations** pour publier l’enrichissement sur le CDN Edge. Une boîte de dialogue de confirmation **Déployer sur Edge** affiche les URL de produits sélectionnées, le type d’optimisation et l’enrichissement appliqué. Après le déploiement, un écran de confirmation affiche les pages de produits qui ont été optimisées.

L’optimisation est transmise exclusivement aux agents utilisateurs et utilisatrices IA via la couche de CDN Edge. Les visiteurs et visiteuses humains continuent à voir votre expérience de point de vente digital existante exactement comme auparavant, sans aucune modification de votre conception de PDP, des performances de la page ou de l’expérience de marque.

>[!NOTE]
>
>Le déploiement des optimisations requiert (1) de connecter Adobe Brand Visibility à Adobe Commerce et (2) de terminer le processus d’intégration à Optimize at Edge.

Si votre instance Commerce n’est pas encore connectée à Adobe Brand Visibility, vous accédez à la configuration de la connexion avant que les enrichissements puissent être appliqués. [En savoir plus](../adobe-commerce-integration.md) sur la connexion d’Adobe Commerce on Cloud ou de Adobe Commerce Optimizer à Adobe Brand Visibility.

Si vous n’avez pas encore effectué l’intégration, cliquer sur **Déployer des optimisations** vous redirigera vers le processus d’intégration. Pour plus d’informations sur le fonctionnement d’Optimize at Edge, les fournisseurs de réseau CDN pris en charge et le processus d’intégration, consultez la page [Optimize at Edge](https://experienceleague.adobe.com/fr/docs/llm-optimizer/using/resources/optimize-at-edge/overview#what-is-optimize-at-edge).

Boîte de dialogue ![Déployer sur Edge](/help/dashboards/opportunities/assets/enrich-product-detail-pages-deploy.png)

## Tester l’opportunité avec la démo

Découvrez l’opportunité Enrichir les pages de détails des produits en action à l’aide de l’environnement de démonstration de Frescopa.

[Afficher Enrichir les pages de détails des produits dans la démonstration de Frescopa](https://play.bv.now/org/demo-org/opportunities/commerce-product-page-enrichment/4e8b0428-0893-4864-a00e-fc1d77fb3372?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3)

## Questions fréquentes

**Pourquoi les données de mon catalogue de produits sont-elles masquées aux agents IA ?**

Les vitrines Commerce sont conçues pour les personnes. Les caractéristiques des produits, leurs variantes, les options de taille, les détails des matériaux et d’autres spécifications techniques sont souvent traités dans le cadre d’interactions pilotées par JavaScript, telles que des onglets, des panneaux réductibles, des modèles de pop-up, des liens et des assistants d’achat. Les agents d’IA n’analysent pas les détails de la page Produit. De ce fait, toutes ces données sont invisibles pour les robots d’exploration LLM, même lorsqu’elles sont entièrement présentes dans votre catalogue de produits. Il en résulte que les agents d’IA formulent des recommandations de produits en fonction d’une fraction des informations réellement disponibles sur les produits.

**Quels types de données de produit cette optimisation récupère-t-elle ?**

L’agent de catalogue récupère toutes les informations sur les produits disponibles dans votre catalogue Adobe Commerce qui ne sont actuellement pas accessibles sur le storefront pour les agents d’IA. Cela inclut les caractères du produit, les relations, les variantes (tailles, couleurs, configurations), les spécifications et attributs techniques, les détails de compatibilité, les métadonnées de catégorie et les valeurs de facette.

**Cette optimisation a-t-elle un impact sur les personnes ou les robots de SEO ?**

Non. Optimize at Edge cible uniquement les agents utilisateurs d’IA. Les personnes et les robots de SEO voient la page d’origine, sans impact sur leur expérience ni leurs performances.

**Dois-je modifier mon CMS ou faire appel à l’équipe de développement ?**

Non. L’optimisation est appliquée à la périphérie du réseau CDN et ne nécessite aucune modification du catalogue Adobe Commerce, aucun déploiement de code ni aucune intervention de l’équipe de développement. Une fois l’intégration à Optimize at Edge effectuée, vous pouvez déployer et restaurer les enrichissements en quelques minutes, directement à partir de l’interface d’Adobe Brand Visibility.

**Que se passe-t-il si les données de mon produit changent après le déploiement ?**

Pour l’opportunité Enrichir les pages de détails du produit, Adobe Brand Visibility définit une courte durée de vie du cache afin que toute mise à jour de produit de votre catalogue Commerce déclenche une actualisation en quelques minutes. Les agents d’IA recevront toujours les données de produit les plus récentes disponibles.
