---
title: Intégration d’Adobe Commerce
description: Découvrez comment connecter Adobe Commerce Cloud ou sur site, [!DNL Adobe Commerce as a Cloud Service], Adobe Commerce Optimizer ou un catalogue tiers à [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
source-git-commit: d30d8e3a0003dfea811590b3e56868a2b3f1a6cb
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---

# Connecter votre catalogue de commerce à [!DNL Adobe Brand Visibility]

Connectez un catalogue de commerce à [!DNL Adobe Brand Visibility] afin de pouvoir consulter les opportunités de catalogue et gérer les optimisations approuvées. Les étapes de connexion dépendent de l’emplacement de gestion de votre catalogue.

## Choisir un chemin de connexion

Utilisez la tâche correspondant à la source de votre catalogue :

[!DNL Adobe Commerce] sur l’infrastructure cloud ou le catalogue local, un catalogue [!DNL Adobe Commerce Optimizer] ou un catalogue tiers ingéré dans [!DNL Adobe Commerce Optimizer]

- [[!DNL Adobe Commerce Cloud] ou un déploiement sur site ou  [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [Plateforme commerciale tierce](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## Conditions préalables courantes

Avant de connecter un catalogue, vérifiez les points suivants :

- Votre organisation est configurée pour [!DNL Adobe Brand Visibility].
- Vous savez quelle vue de marque et de magasin se connecter, y compris l’URL du storefront.
- Les données de catalogue et de storefront sont accessibles via l’architecture de commerce sélectionnée.
- Vous savez si vous configurez un sandbox ou un environnement de production, et le catalogue et [!DNL Adobe Brand Visibility] utilisent l’environnement prévu.
- Un administrateur Commerce peut fournir des informations d’accès spécifiques à une architecture. Pour [!DNL Adobe Commerce Optimizer], contactez votre gestionnaire de compte technique pour établir la connexion du client.

## Connecter votre catalogue Adobe Commerce Cloud, local ou [!DNL Adobe Commerce as a Cloud Service] {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

Configurez une connexion d&#39;affichage de magasin pour que [!DNL Adobe Brand Visibility] puisse accéder à votre catalogue [!DNL Adobe Commerce]. Préparez l’URL d’affichage du magasin, l’ID d’environnement, le code du site web, le code du magasin et le code d’affichage du magasin.

1. Dans [!DNL Adobe Brand Visibility], sur le rail de gauche, accédez à **[!UICONTROL Configuration]** > **[!UICONTROL Gestion des marques]**.
1. Recherchez la marque que vous souhaitez configurer, puis cliquez sur son icône en forme de crayon.

   ![Carte de marque dans la gestion des marques avec l’icône de modification en forme de crayon mise en surbrillance](assets/brand-management-edit-icon.png)

1. Cliquez sur **[!UICONTROL Gérer les connexions]**.
1. Select l&#39;onglet **[!UICONTROL Commerce]**, puis cliquez sur **[!UICONTROL Ajouter une vue de boutique]**.

   ![Formulaire de configuration Commerce avec les champs obligatoires URL d’affichage de la boutique, ID d’environnement, Code de site web, Code de boutique et Code d’affichage de la boutique](assets/abv-commerce-paas-config.png)

1. Saisissez l’URL requise **[!UICONTROL Affichage de la boutique]**.

   Utilisez l’URL pour la vue de magasin. Incluez un paramètre régional ou un préfixe de chemin d’accès, tel que `https://brand.example.com/fr/`.

1. Saisissez l’**[!UICONTROL ID d’environnement]** obligatoire, qui identifie l’environnement [!DNL Adobe Commerce] auquel [!DNL Adobe Brand Visibility] se connecte.

1. Saisissez le **[!UICONTROL code du site web]**, le **[!UICONTROL code du magasin]** et le **[!UICONTROL code d’affichage du magasin]** requis.

   Utilisez les codes pour la vue de site web, de magasin et de magasin à laquelle vous souhaitez vous connecter.

1. Si nécessaire, saisissez le **[!UICONTROL nom d’hôte]** pour votre instance [!DNL Adobe Commerce].

1. Si nécessaire, saisissez le **[!UICONTROL point d’entrée Adobe Commerce]**, qui est l’URL de votre instance [!DNL Adobe Commerce].

1. Saisissez la **[!UICONTROL clé API]** utilisée pour authentifier les requêtes auprès des API [!DNL Adobe Commerce].

   Pour copier la clé, cliquez sur **[!UICONTROL Copier]**.

1. Cliquez sur **[!UICONTROL Enregistrer]**.

### Descriptions des champs {#commerce-connection-fields}

| Champ | Description |
| --- | --- |
| [!UICONTROL URL de vue de magasin] | Obligatoire. URL correspondant à la vue du magasin, y compris tout paramètre régional ou préfixe de chemin d’accès. |
| [!UICONTROL Identifiant d’environnement] | Obligatoire. Identifiant unique de l&#39;environnement [!DNL Adobe Commerce] auquel la connexion accède. |
| [!UICONTROL Code Du Site Web] | Obligatoire. Code du site web [!DNL Adobe Commerce]. |
| [!UICONTROL Code de magasin] | Obligatoire. Code du magasin [!DNL Adobe Commerce]. |
| [!UICONTROL Code d’affichage du magasin] | Obligatoire. Code de la vue de magasin [!DNL Adobe Commerce]. |
| [!UICONTROL Nom D’Hôte] | Nom d’hôte de votre instance [!DNL Adobe Commerce]. |
| [!UICONTROL Point D’Entrée Adobe Commerce] | URL de votre instance [!DNL Adobe Commerce]. |
| [!UICONTROL Clé API] | Clé d&#39;authentification utilisée pour accéder aux API [!DNL Adobe Commerce]. |

Pour supprimer une configuration de vue de magasin, ouvrez son entrée et cliquez sur **[!UICONTROL Supprimer]**.

### Confirmation de la préparation du client et de l’environnement

- Vérifiez que les projets **sandbox** connectés ne sont pas mélangés avec les données **Commerce** de production, sauf si cela est intentionnel.
- Alignez **les rôles utilisateur** dans Experience Cloud et Commerce afin que les personnes qui approuvent les actions de déploiement disposent des autorisations appropriées des deux côtés.

Les enrichissements de catalogue approuvés sont appliqués directement à votre catalogue [!DNL Adobe Commerce]. Optimiser chez Edge fournit des optimisations de PDP aux agents d’IA au niveau du storefront.

## Connecter votre catalogue Adobe Commerce Optimizer ou de commerce tiers

Ouvrez d’abord la configuration Commerce et ajoutez une vue de magasin. Suivez ensuite l’onglet correspondant à la source de votre catalogue. Pour le commerce tiers, la plateforme tierce reste la source de vérité et [!DNL Adobe Commerce Optimizer] fournit le catalogue intermédiaire utilisé par [!DNL Adobe Brand Visibility].

## Ouverture de la configuration Commerce {#open-commerce-configuration}

Procédez comme suit pour [!DNL Adobe Commerce Optimizer].

1. Dans [!DNL Adobe Brand Visibility], sur le rail de gauche, accédez à **[!UICONTROL Configuration]** > **[!UICONTROL Gestion des marques]**.
1. Recherchez la marque que vous souhaitez configurer, puis cliquez sur son icône en forme de crayon.

   ![Carte de marque dans la gestion des marques avec l’icône de modification en forme de crayon mise en surbrillance](assets/brand-management-edit-icon.png)

1. Cliquez sur **[!UICONTROL Gérer les connexions]**.
1. Select l&#39;onglet **[!UICONTROL Commerce]**, puis cliquez sur **[!UICONTROL Ajouter une vue de boutique]**.

   ![Configuration Commerce](assets/abv-commerce-config.png)

1. Saisissez l&#39;URL **[!UICONTROL Affichage de la boutique]** (obligatoire).

   Utilisez l’URL du storefront pour cette vue de magasin, y compris tout paramètre régional ou préfixe de chemin (par exemple, `https://brand.example.com/` ou `https://brand.example.com/fr/`).

1. Saisissez l’**[!UICONTROL ID d’environnement]** (obligatoire), qui identifie l’environnement [!DNL Adobe Commerce Optimizer] auquel [!DNL Adobe Brand Visibility] doit se connecter.
1. Facultatif : définissez un nombre maximal de caractères pour les noms ou descriptions de produits en sélectionnant l&#39;une des options suivantes ou les deux : **[!UICONTROL Limiter le nombre maximal de caractères pour le nom de produit]** et **[!UICONTROL Limiter le nombre maximal de caractères pour la description de produit]**, puis saisissez les limites.

1. Cliquez sur **[!UICONTROL Enregistrer]** pour enregistrer la configuration.

Après l’enregistrement, attendez qu’une **tâche de synchronisation initiale** ou de validation se termine avant de vous fier aux résultats du catalogue ou de l’audit pour cette vue de magasin.

Pour supprimer une configuration de vue de magasin, ouvrez cette entrée et cliquez sur **[!UICONTROL Supprimer]**.

### Descriptions des champs

| Champ | Description |
| --- | --- |
| [!UICONTROL URL de vue de magasin] | L&#39;URL publique de la vue de magasin [!DNL Adobe Brand Visibility] doit traiter comme dans la portée pour les workflows de catalogue et d&#39;audit. |
| [!UICONTROL Identifiant d’environnement] | Identifiant unique de l&#39;environnement [!DNL Adobe Commerce] auquel la connexion accède. |
| Limite de caractères du nom du produit | Nombre maximal de caractères facultatif pour les suggestions de noms de produits générées. |
| Limite de caractères de description du produit | Nombre maximal de caractères facultatif pour les suggestions de description de produit générées. |

### Confirmation de la préparation du client et de l’environnement

- Vérifiez que les projets **sandbox** connectés ne sont pas mélangés avec les données **Commerce** de production, sauf si cela est intentionnel.
- Alignez **les rôles utilisateur** dans Experience Cloud et Commerce afin que les personnes qui approuvent les actions de déploiement disposent des autorisations appropriées des deux côtés.

1. Vérifiez que le catalogue est disponible et synchronisé dans [!DNL Adobe Commerce Optimizer].
1. Saisissez l’**[!UICONTROL URL d’affichage du magasin]** pour le storefront et cliquez sur **[!UICONTROL Enregistrer]**.
1. Contactez votre gestionnaire de compte technique pour connecter le catalogue [!DNL Adobe Commerce Optimizer] à votre client [!DNL Adobe Brand Visibility], puis vérifiez que le catalogue et les données storefront sont disponibles.

Les enrichissements de catalogue approuvés sont stockés dans [!DNL Adobe Commerce Optimizer] en tant que couche. Optimiser chez Edge fournit des optimisations de PDP aux agents d’IA au niveau du storefront.

## Étapes suivantes

Après avoir connecté votre [!DNL Adobe Commerce] sur le cloud ou sur site, [!DNL Adobe Commerce as a Cloud Service], [!DNL Adobe Commerce Optimizer] ou un catalogue tiers à [!DNL Adobe Brand Visibility], vous pouvez déverrouiller le catalogue et les opportunités de liste de pages de produits.

- [Opportunité d’enrichissement du catalogue](./opportunities/enrich-product-catalog.md)
- [Opportunité de page des détails du produit](./opportunities/enrich-product-detail-pages.md)
