---
title: Gestion des marques
description: Découvrez comment utiliser la gestion des marques pour créer des marques, configurer des marchés, gérer les URL et les connexions et organiser les invites.
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 3%

---


# Gestion des marques

La gestion des marques est l’endroit central pour configurer et gérer les marques que vous surveillez dans Adobe Brand Visibility. À partir de là, vous pouvez créer des marques, configurer les marchés sur lesquels votre marque est surveillée, gérer les sites web et les alias, organiser les invites et suivre d&#39;autres marques sur votre marché.

Chaque Présence des marques, invite de stratégie, invite de bibliothèque et opportunité de Adobe Brand Visibility est associée à une marque.

![Page de gestion des marques répertoriant les marques actives et en attente](/help/dashboards/assets/brands-management-overview.png)

## Créer une marque {#create-a-brand}

Une marque représente l’entreprise, le produit ou l’organisation que vous souhaitez surveiller dans les réponses générées par l’IA.

Au cours de l’expérience d’essai, vous allez créer une marque unique dans le cadre de l’intégration. Les éditions améliorées prennent en charge la création et la gestion de plusieurs marques à partir de Brand Management.

Pour créer une marque :

1. Accédez à **Configuration** > **Gestion des marques**.
1. Sélectionnez **Créer une marque**.
1. Saisissez le nom de la marque.
1. Fournissez éventuellement une description.
1. Sélectionnez le secteur.
1. Associez la marque à un site web.
1. Sélectionnez **Créer**.

Vous pouvez également enregistrer une marque en tant que **En attente** avant de l’activer si elle nécessite une révision supplémentaire.

![Ajout d’un assistant de marque présentant l’étape Principes de base avec le nom, la description et le secteur de la marque](/help/dashboards/assets/brands-management-create-brand.png)

## Configuration des marchés {#configure-markets}

Les marchés définissent l’endroit où Adobe Brand Visibility mesure votre Présence des marques.

Chaque marché comprend :

* Pays ou région
* Langue
* Site web

Vous pouvez configurer plusieurs marchés pour chaque marque afin de surveiller la manière dont votre marque apparaît dans différentes régions et langues.

Les éditions améliorées vous permettent également d’ajouter, en option, un ensemble de démarrage d’invites optimisées par Semrush, lors de la création d’un marché.

![Ajout d’une boîte de dialogue marketing avec le pays, la langue, le site marketing et une option pour ajouter des invites suggérées optimisées par Semrush](/help/dashboards/assets/brands-management-configure-markets.png)

## Gestion des URL de marque {#manage-brand-urls}

Utilisez l’onglet **URL** pour gérer les sites web associés à votre marque.

Les URL de marque déterminent quels sites web Adobe Brand Visibility associe à votre marque lors de la surveillance des Présences des marques et de la génération d’informations.

Chaque URL possède l’un des états suivants :

| Statut | Description |
|---|---|
| **Intégré** | Le domaine a été enregistré auprès de Adobe Brand Visibility. Adobe Brand Visibility peut analyser le contenu du site, générer des opportunités d’optimisation sur site et connecter les fonctionnalités basées sur le réseau CDN telles que le trafic et le Trafic de recommandation agences. |
| **Site non enregistré** | L’URL est associée à la marque à des fins de suivi des citations uniquement. Adobe Brand Visibility n’analyse pas le contenu du site et ne génère pas d’opportunités sur site tant que le domaine n’a pas été intégré. |

### Ajouter une URL {#add-a-url}

Ajoutez une URL pour associer un site web supplémentaire à votre marque.

L’ajout d’une URL permet à Adobe Brand Visibility de reconnaître les citations et les mentions de ce site web dans le cadre de votre Présence des marques. Cependant, l’ajout d’une URL seule n’intègre **pas** le domaine pour l’analyse de contenu.

Voici quelques exemples :

* Sites web régionaux
* Sites web de produits
* Microsites
* Profils de réseaux sociaux
* Sources de contenu gagnées

### Intégration d’un domaine {#onboard-a-domain}

L’intégration d’un domaine l’enregistre auprès de Adobe Brand Visibility pour l’analyse et l’optimisation du contenu.

Lorsqu’un domaine est intégré, Adobe Brand Visibility peut :

* Explorez au contenu de votre site web et analysez-le.
* Générez des opportunités d’optimisation sur site.
* Connectez le transfert du journal CDN.
* Informations sur le trafic et le Trafic de recommandation des agents de surface.
* Mesurez l’impact des optimisations déployées.

Au cours de la **version d’évaluation**, vous intégrez **un domaine** dans le cadre du processus d’activation et d’intégration de la version d’évaluation. Ce domaine devient le principal site web utilisé pour l’analyse de contenu tout au long de l’essai.

Dans l’**expérience améliorée**, vous pouvez intégrer des domaines supplémentaires à partir de l’onglet **URL**. Si une URL indique **Site non enregistré**, vous devez intégrer le domaine pour déverrouiller les fonctionnalités d’analyse et d’optimisation sur site.

>[!NOTE]
>
>Une URL peut être associée à une marque sans être intégrée. Dans cet état, Adobe Brand Visibility utilise l’URL pour le suivi des citations, mais l’analyse sur site, les opportunités d’optimisation et les fonctionnalités basées sur le réseau CDN ne sont pas disponibles tant que le domaine n’a pas été intégré.

## Gérer des connexions {#manage-connections}

Une fois qu’un domaine a été intégré, vous pouvez configurer des connexions supplémentaires pour cette URL.

Pour gérer les connexions :

1. Accédez à **Configuration** > **Gestion des marques**.
1. Sélectionnez une marque.
1. Ouvrez l’onglet **URL**.
1. Sélectionnez une URL intégrée.
1. Cliquez sur **Gérer les connexions**.

Les connexions disponibles dépendent de l’URL sélectionnée.

![Ligne d’URL intégrée avec le bouton Gérer les connexions en surbrillance](/help/dashboards/assets/brands-management-manage-connections-button.png)

![Boîte de dialogue Gérer les connexions avec les onglets Configuration du réseau CDN, Console de recherche Google et Analytics](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### Configuration du CDN {#cdn-configuration}

Configurez votre réseau CDN pour activer les fonctionnalités d’analyse de site web et de trafic d’IA.

À partir de l’onglet Configuration du réseau de diffusion de contenu , vous pouvez :

* Vérifiez que Adobe Brand Visibility peut accéder à vos pages publiques.
* Configurez le transfert du journal CDN pour activer les informations sur le trafic et le Trafic de recommandation Agentic.
* Configurez le routage pour prendre en charge les déploiements d’optimisation basés sur le Edge. Voir [&#x200B; Optimisation sur Edge](/help/dashboards/optimize-at-edge/overview.md) pour plus d’informations.

Le statut de la connexion et la progression de la configuration sont affichés pour chaque fonctionnalité. Pour plus d’informations, voir [Transfert du journal BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).

### Google Search Console {#google-search-console}

Connectez la console de recherche Google pour enrichir Adobe Brand Visibility avec les données de performances de recherche.

Une fois votre compte connecté, Adobe Brand Visibility peut utiliser les mesures de la console de recherche Google pour fournir un contexte supplémentaire pour les opportunités d’optimisation et les performances de recherche. Pour plus d’informations, consultez la section [Console de recherche &#x200B;](/help/dashboards/customer-configuration.md#google-console).

### Analytics {#analytics}

Connectez votre fournisseur d’analyse pour mesurer l’impact commercial du trafic piloté par l’IA.

Les fournisseurs pris en charge sont les suivants :

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Les intégrations Analytics permettent de créer des rapports sur le trafic de recommandation, l’engagement, les conversions et le chiffre d’affaires attribué au trafic généré par l’IA.

## Gestion des alias {#manage-aliases}

Les alias représentent d’autres noms de marque qui peuvent apparaître dans les réponses générées par l’IA.

Par exemple, vous pouvez configurer des abréviations, des noms de produits ou des variations de marque couramment utilisées comme alias. Les mentions de ces alias sont attribuées à la marque parent lors du calcul de la Présence des marques.

![Onglet Alias de marque n’affichant aucun alias configuré](/help/dashboards/assets/brands-management-aliases.png)

## Gérer les catégories {#manage-categories}

Les catégories organisent les invites d&#39;une marque sur ses marchés. Ils fournissent un moyen cohérent d’organiser, de filtrer et de générer des rapports sur les invites associées, quel que soit le marché sur lequel ils sont suivis.

Chaque catégorie contient un ensemble d’invites regroupées par un thème commun.

* Dans l’**expérience d’essai**, les invites sont organisées dans **Rubriques**.
* Dans l’**expérience améliorée**, les **rubriques** sont renommées en **sous-catégories**, ce qui offre une structure organisationnelle plus flexible tout en conservant la même relation avec les catégories.

Utilisez l’onglet **Catégories** pour :

* Créer et gérer des catégories.
* Créez et gérez des rubriques (version d’essai) ou des sous-catégories (version améliorée).
* Affichez le nombre d’invites affectées à chaque catégorie.
* Affichez les marchés sur lesquels les invites de la catégorie sont suivies.

### Créer une catégorie {#create-a-category}

Pour créer une catégorie :

1. Accédez à **Configuration** > **Gestion des marques**.
1. Sélectionnez la marque que vous souhaitez gérer.
1. Ouvrez l’onglet **Catégories**.
1. Sélectionnez **Ajouter une catégorie**.
1. Saisissez un nom de catégorie.
1. Enregistrez vos modifications.

>[!NOTE]
>
>Les catégories sont disponibles dans les expériences d’évaluation et améliorées. Dans l’expérience améliorée, les **rubriques** sont renommées **sous-catégories**. Les rubriques existantes sont conservées et apparaissent sous forme de sous-catégories dans leur catégorie correspondante après la mise à niveau.

![Gérer votre onglet Catégories avec une liste de catégories, de nombres d’invites et de marchés](/help/dashboards/assets/brands-management-categories.png)

## Suivre d’autres marques {#track-other-brands}

Vous pouvez configurer d’autres marques pour fournir un contexte à votre Présence des marques.

Pour chaque marque suivie, spécifiez :

* Nom de la marque
* Site web

Le suivi d’autres marques permet à Présence des marques de comparer vos performances à celles d’autres marques du même marché.

![Onglet Suivi des autres marques avec des options pour charger un fichier CSV ou ajouter une autre marque](/help/dashboards/assets/brands-management-track-other-brands.png)
