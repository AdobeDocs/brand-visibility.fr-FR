---
title: Gestion des marques
description: Découvrez comment utiliser Gestion des marques pour créer des marques, configurer des marchés, gérer les URL et les connexions et organiser les prompts.
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 100%
---

# Gestion des marques

Gestion des marques vous permet de configurer et de gérer les marques que vous surveillez dans Adobe Brand Visibility. Sur cette page, vous pouvez créer des marques, configurer les marchés sur lesquels vous surveillez votre marque, gérer les sites web et les alias, organiser les prompts et suivre d’autres marques sur votre marché.

Chaque section Présence de la marque, Stratégie de prompts, Bibliothèque de prompts et Opportunité dans Adobe Brand Visibility est associée à une marque.

![Page Gestion des marques répertoriant les marques actives et en attente](/help/dashboards/assets/brands-management-overview.png)

## Créer une marque {#create-a-brand}

Une marque représente l’entreprise, le produit ou l’organisation que vous souhaitez surveiller dans les réponses générées par l’IA.

Dans la version d’essai, vous allez créer une marque dans le cadre de l’intégration. Les éditions améliorées prennent en charge la création et la gestion de plusieurs marques à partir de Gestion des marques.

Pour créer une marque :

1. Accédez à **Configuration** > **Gestion des marques**.
1. Sélectionnez **Créer une marque**.
1. Saisissez le nom de la marque.
1. Vous pouvez également ajouter une description.
1. Sélectionnez le secteur.
1. Associez la marque à un site web.
1. Sélectionnez **Créer**.

Vous pouvez également enregistrer une marque avec le statut **En attente** avant de l’activer si vous avez besoin de faire des vérifications.

![Section Ajouter un assistant de marque présentant l’étape Informations de base avec le nom, la description et le secteur de la marque](/help/dashboards/assets/brands-management-create-brand.png)

## Configuration des marchés {#configure-markets}

Adobe Brand Visibility mesure la présence de votre marque sur les marchés que vous configurez.

Chaque marché comprend les éléments suivants :

* Pays ou région
* Langue
* Site web

Vous pouvez configurer plusieurs marchés pour chaque marque afin de surveiller la visibilité de votre marque dans différentes régions et langues.

Les éditions améliorées vous permettent également d’ajouter, si vous le souhaitez, un jeu initial de prompts optimisés par Semrush lors de la création d’un marché.

![Boîte de dialogue Ajouter un marché avec le pays, la langue, le site du marché et une option pour ajouter des suggestions de prompts optimisés par Semrush](/help/dashboards/assets/brands-management-configure-markets.png)

## Gérer les URL de la marque {#manage-brand-urls}

Utilisez l’onglet **URL** pour gérer les sites web associés à votre marque.

Les URL de la marque déterminent quels sites web Adobe Brand Visibility associe à votre marque lors de la surveillance de la présence de la marque et de la génération d’informations.

Chaque URL possède l’un des états suivants :

| Statut | Description |
|---|---|
| **Intégrée** | Le domaine a été enregistré auprès d’Adobe Brand Visibility. Adobe Brand Visibility peut analyser le contenu du site, générer des opportunités d’optimisation sur le site et connecter les fonctionnalités basées sur le réseau CDN telles que le trafic généré par l’IA agentique et le trafic de recommandation. |
| **Site non enregistré** | L’URL est associée à la marque à des fins de suivi des citations uniquement. Adobe Brand Visibility n’analyse pas le contenu du site et ne génère pas d’opportunités sur le site tant que le domaine n’a pas été intégré. |

### Ajout d’une URL {#add-a-url}

Ajoutez une URL pour associer un site web supplémentaire à votre marque.

L’ajout d’une URL permet à Adobe Brand Visibility de reconnaître les citations et les mentions de ce site web dans le cadre de votre Présence de la marque. Cependant, l’ajout d’une URL ne suffit **pas** pour ajouter le domaine à l’analyse de contenu.

Voici quelques exemples :

* Sites web régionaux
* Sites web de produits
* Microsites
* Profils de réseaux sociaux
* Sources de contenu gagné

### Intégrer un domaine {#onboard-a-domain}

L’intégration d’un domaine l’enregistre auprès d’Adobe Brand Visibility pour l’analyse et l’optimisation du contenu.

Lorsqu’un domaine est intégré, Adobe Brand Visibility peut effectuer les opérations suivantes :

* Explorer le contenu de votre site web et l’analyser.
* Générer des opportunités d’optimisation sur le site.
* Connecter le transfert du journal CDN.
* Identifier le trafic généré par l’IA agentique et le trafic de recommandation.
* Mesurer l’impact des optimisations déployées.

Avec la **version d’essai**, vous intégrez **un domaine** dans le cadre du processus d’activation et d’intégration. Ce domaine devient le principal site web utilisé pour l’analyse de contenu dans la version d’essai.

Dans l’**expérience améliorée**, vous pouvez intégrer des domaines supplémentaires à partir de l’onglet **URL**. Si une URL indique **Site non enregistré**, vous devez intégrer le domaine pour déverrouiller les fonctionnalités d’analyse sur site et d’optimisation.

>[!NOTE]
>
>Une URL peut être associée à une marque sans être intégrée. Dans cet état, Adobe Brand Visibility utilise l’URL pour le suivi des citations, mais l’analyse sur site, les opportunités d’optimisation et les fonctionnalités basées sur le CDN ne sont pas disponibles tant que le domaine n’a pas été intégré.

## Gérer des connexions {#manage-connections}

Une fois qu’un domaine a été intégré, vous pouvez configurer des connexions supplémentaires pour cette URL.

Pour gérer les connexions :

1. Accédez à **Configuration** > **Gestion des marques**.
1. Sélectionnez une marque.
1. Ouvrez l’onglet **URL**.
1. Sélectionnez une URL intégrée.
1. Cliquez sur **Gérer les connexions**.

Les connexions disponibles dépendent de l’URL sélectionnée.

![Ligne URL intégrée avec le bouton Gérer les connexions en surbrillance](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Boîte de dialogue Gérer les connexions avec les onglets Configuration du réseau CDN, Google Search Console et Analyse](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### Configuration du CDN {#cdn-configuration}

Configurez votre CDN pour activer les fonctionnalités d’analyse du site web et de trafic d’IA.

À partir de l’onglet Configuration du réseau CDN, vous pouvez effectuer les opérations suivantes :

* Vérifier qu’Adobe Brand Visibility peut accéder à vos pages publiques.
* Configurer le transfert des journaux CDN pour activer les informations sur le trafic généré par l’IA agentique et le trafic de recommandation.
* Configurer le routage pour prendre en charge les déploiements d’optimisation basée sur le réseau Edge. Pour plus d’informations, consultez la page [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md).

Le statut de la connexion et la progression de la configuration s’affichent pour chaque fonctionnalité. Pour plus d’informations, consultez [Transfert du journal BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).

### Google Search Console {#google-search-console}

Connectez la Google Search Console pour enrichir Adobe Brand Visibility avec les données de performances de recherche.

Une fois votre compte connecté, Adobe Brand Visibility peut utiliser les mesures de la Google Search Console pour fournir un contexte supplémentaire pour les opportunités d’optimisation et les performances de recherche. Pour plus d’informations, consultez la section [Google Search Console](/help/dashboards/customer-configuration.md#google-console).

### Analytics {#analytics}

Connectez votre fournisseur d’analyse pour mesurer l’impact commercial du trafic piloté par l’IA.

Les fournisseurs pris en charge sont les suivants :

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Les intégrations de fournisseurs d’analyse permettent de créer des rapports sur le trafic de recommandation, l’engagement, les conversions et le chiffre d’affaires attribué au trafic généré par l’IA.

## Gestion des alias {#manage-aliases}

Les alias représentent d’autres noms de marque qui peuvent apparaître dans les réponses générées par l’IA.

Par exemple, vous pouvez configurer des abréviations, des noms de produits ou des variations de marque couramment utilisées comme alias. Les mentions de ces alias sont attribuées à la marque parent lors du calcul de la présence de la marque.

![Onglet Alias de marque n’affichant aucun alias configuré](/help/dashboards/assets/brands-management-aliases.png)

## Gérer les catégories {#manage-categories}

Les catégories organisent les prompts d’une marque sur ses marchés. Elles fournissent un moyen cohérent d’organiser, de filtrer et de générer des rapports sur les prompts associés, quel que soit le marché sur lequel ils sont suivis.

Chaque catégorie contient un ensemble de prompts regroupés par un thème commun.

* Dans l’**expérience d’essai**, les prompts sont organisés par **rubriques**.
* Dans l’**expérience améliorée**, les **rubriques** sont renommées en **sous-catégories**, ce qui offre une structure organisationnelle plus flexible tout en conservant la même relation avec les catégories.

Utilisez l’onglet **Catégories** pour ce qui suit :

* créer et gérer des catégories ;
* créer et gérer des rubriques (version d’essai) ou des sous-catégories (version améliorée) ;
* afficher le nombre de prompts affectés à chaque catégorie ;
* afficher les marchés sur lesquels les prompts de la catégorie sont suivis.

### Créer une catégorie {#create-a-category}

Pour créer une catégorie :

1. Accédez à **Configuration** > **Gestion des marques**.
1. Sélectionnez la marque que vous souhaitez gérer.
1. Ouvrez l’onglet **Catégories**.
1. Sélectionnez **Ajouter une catégorie**.
1. Saisissez un nom de catégorie.
1. Enregistrez vos modifications.

>[!NOTE]
>
>Les catégories sont disponibles dans les expériences d’essai et améliorées. Dans l’expérience améliorée, les **rubriques** sont renommées **sous-catégories**. Les rubriques existantes sont conservées et apparaissent sous forme de sous-catégories dans leur catégorie correspondante après la mise à niveau.

![Onglet Gérer vos catégories avec une liste de catégories, des nombres de prompts et des marchés](/help/dashboards/assets/brands-management-categories.png)

## Suivre d’autres marques {#track-other-brands}

Vous pouvez configurer d’autres marques pour fournir un contexte à la présence de votre marque.

Pour chaque marque suivie, spécifiez :

* Nom de la marque
* Site web

Le suivi d’autres marques permet à Présence de la marque de comparer vos performances à celles d’autres marques du même marché.

![Onglet Suivi des autres marques avec des options pour charger un fichier CSV ou ajouter une autre marque](/help/dashboards/assets/brands-management-track-other-brands.png)
