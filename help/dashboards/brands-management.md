---
title: Gestion des marques
description: Découvrez comment utiliser Gestion des marques pour créer des marques, configurer des marchés, gérer les URL et les connexions et organiser les prompts.
source-git-commit: ec33d042e340f9fceaaf10721fce2681b4fe09a5
workflow-type: tm+mt
source-wordcount: '2907'
ht-degree: 39%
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

## Gestion des balises personnalisées {#manage-custom-tags}

>[!IMPORTANT]
>
>Les balises personnalisées ne sont disponibles que pour les clients Adobe Brand Visibility payants.

Les balises personnalisées vous permettent d&#39;étiqueter les invites de votre bibliothèque d&#39;invites avec vos propres termes. Vous pouvez ensuite rechercher, filtrer et gérer des groupes d’invites qui sont importants pour votre équipe, au-delà de la catégorie et de la sous-catégorie que chaque invite possède déjà.

Vous pouvez créer et gérer des balises pour chaque marque dans **Brands Management**. Vous pouvez les affecter à des invites dans la **bibliothèque d&#39;invites** ou lors du suivi des nouvelles invites à partir des **Aperçu de la visibilité**, **Recherche d&#39;invites** et **Comparaison de marché**.

### Que sont les balises personnalisées ? {#what-are-custom-tags}

Une balise personnalisée est un libellé que vous définissez et joignez aux invites. Chaque invite peut comporter plusieurs balises et la même balise peut être utilisée sur plusieurs invites.

Les balises peuvent avoir deux niveaux :

* **Balise** : libellé de niveau supérieur, par exemple Ligne de produit.
* **Sous-balise** : libellé imbriqué sous une balise ; par exemple, ligne de produits › Espresso et ligne de produits › Cold brew.

Les balises appartiennent à une marque. Lorsque vous créez une balise, vous choisissez les marchés de la marque (pays et langue) où elle est disponible.

#### Balises personnalisées par rapport aux catégories {#custom-tags-compared-with-categories}

Vous trouverez ci-dessous une brève comparaison entre les catégories et les balises personnalisées :

|  | Catégorie et sous-catégorie | Balises personnalisées |
|---|---|---|
| **Objectif** | Regroupez les invites selon une zone d&#39;intérêt commune. | Libellés proposés par toute dimension dont votre équipe a besoin. |
| **Requis** | Chaque invite comporte une catégorie. La sous-catégorie est facultative. | Facultatif. |
| **Combien par invite** | Une catégorie et au plus une sous-catégorie. | Plusieurs balises par invite. |
| **Où les gérer** | Onglet **Catégories** dans Brands Management. | Onglet **Balises** dans Brands Management. |

Utilisez des balises personnalisées pour :

* Les invites de groupe s&#39;affichent de la manière qui convient à votre équipe (indépendamment de leur catégorie).
* Filtrez la bibliothèque d&#39;invites sur les invites appartenant à un groupe spécifique.
* Appliquer ou supprimer un libellé à plusieurs invites à la fois.
* Conservez les termes de votre organisation lorsque vous importez ou exportez des invites au format CSV.
* Étiquetez les nouvelles invites pendant que vous les suivez, afin qu&#39;elles soient organisées dès le début.

### Fonctionnement des balises personnalisées {#how-custom-tags-work}

* Un administrateur crée les balises et les sous-balises d’une marque dans **Brands Management**.
* Les utilisateurs attribuent des balises aux invites dans la **bibliothèque d’invites** : une invite à la fois, en bloc ou par le biais d’un import CSV.
* Lorsque vous suivez de nouvelles invites à partir de **Aperçu de la visibilité**, **Invite de recherche** ou **Comparaison de marché**, vous pouvez ajouter des balises dans la même boîte de dialogue.
* Dans la bibliothèque d’invites, la colonne **Balises** affiche les balises de chaque invite et le filtre **Balises** réduit la liste aux invites possédant les balises de votre choix.

Gardez à l’esprit les points suivants lorsque vous utilisez des balises personnalisées :

* Pour créer, modifier ou supprimer des balises, accédez à **Configuration** > **Gestion des marques**, ouvrez une marque et sélectionnez l’onglet **Balises**.
* Pour affecter des balises aux invites et filtrer par balise, accédez à **Gestion des invites** > **Bibliothèque d&#39;invites**.

Vous avez besoin d’une autorisation pour modifier la configuration de la marque afin de gérer les balises ou de modifier les balises sur les invites. Les utilisateurs non autorisés peuvent voir les balises, mais ne peuvent pas les modifier.

### Gestion des balises dans Brands Management {#manage-tags-in-brands-management}

L’onglet **Balises** répertorie toutes les balises de la marque. Pour chaque balise, le tableau présente les éléments suivants :

* **Name** : nom de la balise. Développez une balise pour afficher ses sous-balises.
* **Invites** : nombre d’invites qui utilisent la balise . Dans le cas d’une balise avec des sous-balises, les invites balisées avec leurs sous-balises sont incluses.
* **Marchés** : marchés sur lesquels la balise est disponible.
* **Actions** : modifiez ou supprimez la balise.

Utilisez le champ de recherche situé au-dessus du tableau pour rechercher une balise par nom.

![Onglet Balises de Brands Management répertoriant les balises et les sous-balises avec des invitations, des marchés, ainsi que des actions de modification et de suppression](/help/dashboards/assets/brands-management-tags-tab.png)

#### Créer une balise {#create-a-tag}

Pour créer une balise :

1. Accédez à **Configuration** > **Gestion des marques**.
1. Sélectionnez l’icône de modification sur la marque.
1. Sélectionnez l’onglet **Balises**.
1. Sélectionnez **Ajouter une balise**.
1. Dans **Nom**, saisissez le nom de la balise.
1. Dans **Marchés**, sélectionnez les marchés sur lesquels la balise doit être disponible. **Tous les marchés** est sélectionné par défaut.
1. Laissez **Balise parente** défini sur **Aucune (balise de niveau supérieur)**.
1. Sélectionnez **Enregistrer**.

![Boîte de dialogue Ajouter une balise avec le nom Ligne de produits, tous les marchés sélectionnés et aucune balise parent](/help/dashboards/assets/brands-management-tags-add-tag.png)

#### Créer une sous-balise {#create-a-sub-tag}

Suivez les étapes pour créer une balise, puis, dans **Balise parent** sélectionnez la balise à laquelle appartient la nouvelle sous-balise.

![Boîte de dialogue Ajouter une balise avec le nom Expresso et Ligne de produit sélectionnés comme balise parente](/help/dashboards/assets/brands-management-tags-add-sub-tag.png)

#### Règles de nom des balises {#tag-name-rules}

Lors de l’ajout d’un nom de balise, tenez compte des règles suivantes :

* Un nom peut comporter jusqu’à 100 caractères.
* Les noms peuvent contenir des lettres, des chiffres, des espaces et les caractères suivants : `. & - $ + ' # , ?`
* Tout autre caractère est remplacé par un espace. Si le nom est modifié, la boîte de dialogue indique comment elle sera enregistrée, par exemple `Will be saved as "Espresso Ristretto"`.
* Certains noms sont réservés aux libellés d’invite intégrés et ne peuvent pas être utilisés : catégorie, balise, intention, origine, type et source.

#### Modifier une balise {#edit-a-tag}

Pour modifier une balise :

1. Sur l’onglet **Balises**, sélectionnez l’icône Modifier à côté de la balise.
1. Modifiez la **Nom**, la **Marchés** ou la **Balise parente**.
1. Sélectionnez **Enregistrer**.

Vous pouvez déplacer une sous-balise vers une autre balise parent ou en faire une balise de niveau supérieur en sélectionnant **Aucune (balise de niveau supérieur)**. Une balise qui comporte des balises secondaires ne peut pas être déplacée sous une autre balise.

Lorsque vous renommez une balise, les invites qui l’utilisent conservent la balise et affichent le nouveau nom.

>[!IMPORTANT]
>
>Si vous effacez un marché dans **Marchés**, la balise et ses sous-balises sont définitivement supprimées dans ce marché. Les invites dans ce marché perdent la balise. Adobe Brand Visibility vous demandera de confirmer avant de supprimer le marché.

![La boîte de dialogue Modifier la balise affiche un nom qui sera enregistré avec une barre oblique remplacée par un espace](/help/dashboards/assets/brands-management-tags-edit-tag.png)

#### Supprimer une balise {#delete-a-tag}

Pour supprimer une balise :

1. Sur l’onglet **Balises**, sélectionnez l’icône de suppression en regard de la balise.
1. Vérifiez le message de confirmation. Il répertorie les marchés desquels la balise est supprimée, les sous-balises qui sont supprimées avec celle-ci et le nombre d’invites qui l’utilisent.
1. Sélectionnez **Supprimer**.

La suppression d’une balise la supprime de toutes les invites qui l’utilisent. Les invites elles-mêmes ne sont pas supprimées et conservent leurs autres balises. La suppression d’une balise supprime également toutes ses sous-balises.

![Boîte de dialogue de confirmation de suppression de balise répertoriant le marché et le nombre d’invites qui utilisent la balise](/help/dashboards/assets/brands-management-tags-delete-tag.png)

### Attribuer des balises dans la bibliothèque d’invites {#assign-tags-in-the-prompt-library}

Pour attribuer des balises dans la bibliothèque d’invites, accédez à **Gestion des invites** > **Bibliothèque d’invites** et sélectionnez la marque et le marché. La colonne **Balises** affiche les balises sur chaque invite. Lorsqu’une invite contient plus de balises que nécessaire dans la colonne, sélectionnez **+ plus** pour toutes les afficher.

![Bibliothèque d’invites avec une colonne Balises, un filtre Balises, et les boutons Attribuer des balises et Supprimer des balises](/help/dashboards/assets/brands-management-tags-prompt-library.png)

#### Ajout de balises à une invite {#add-tags-to-one-prompt}

Pour ajouter des balises à une invite spécifique :

1. Dans la ligne de l’invite, sélectionnez **Modifier**.
1. Dans **Balises**, recherchez une balise et sélectionnez-la. Répétez l’opération pour ajouter d’autres balises.
1. Pour supprimer une balise, sélectionnez la **x** sur son libellé.
1. Sélectionnez **Enregistrer**.

Vous pouvez également ajouter des balises lorsque vous créez une invite avec l’option **Ajouter une invite**.

![Boîte de dialogue Modifier l’invite avec le champ Balises et deux balises sélectionnées](/help/dashboards/assets/brands-management-tags-edit-prompt.png)

#### Création d’une balise lors de la modification d’une invite {#create-a-tag-while-you-edit-a-prompt}

Si la balise dont vous avez besoin n’existe pas encore, vous pouvez la créer sans quitter la boîte de dialogue :

1. Sous **Balises**, sélectionnez **Créer une balise**.
1. Dans le panneau **Nouvelle balise**, saisissez un **Nom** et, pour une sous-balise, choisissez une **Balise parent**.
1. Sélectionnez **Créer une balise**. La nouvelle balise est ajoutée à l’invite.

Une balise créée de cette manière est disponible sur le marché actuel. Pour le rendre disponible sur d’autres marchés, modifiez-le dans **Brands Management**.

![Boîte de dialogue Modifier l’invite ouverte dans le panneau Nouvelle balise](/help/dashboards/assets/brands-management-tags-create-tag-inline.png)

#### Ajouter ou supprimer des balises sur de nombreuses invites {#add-or-remove-tags-on-many-prompts}

Utilisez **Attribuer des balises** et **Supprimer des balises** pour modifier les balises sur de nombreuses invites en une seule étape.

1. Choisissez les invites :
   * Pour modifier des invites spécifiques, cochez leurs cases. Les boutons indiquent le nombre d’invites sélectionnées, par exemple **Attribuer des balises (4)**.
   * Pour modifier chaque invite dans la vue actuelle, ne cochez aucune case. La modification s’applique à toutes les invites qui correspondent à votre recherche et à vos filtres actuels.
1. Sélectionnez **Attribuer des balises** ou **Supprimer des balises**.
1. La boîte de dialogue confirme le nombre d’invites auxquelles la modification s’applique. Sélectionnez les balises à ajouter ou à supprimer.
1. Sélectionnez **Attribuer** ou **Supprimer**.

Une fois la mise à jour terminée, la boîte de dialogue indique le nombre d’invites mises à jour, inchangées ou ayant échoué et répertorie toutes les invites ayant échoué avec la raison. Si la mise à jour échoue, sélectionnez **Réessayer**.

![Boîte de dialogue Attribuer des balises avec une balise sélectionnée pour 4 invites](/help/dashboards/assets/brands-management-tags-assign-tags.png)

![&#x200B; Boîte de dialogue Balises mises à jour indiquant le nombre d’invites mises à jour, inchangées et ayant échoué](/help/dashboards/assets/brands-management-tags-assign-tags-result.png)

#### Filtrer les invites par balise {#filter-prompts-by-tag}

Pour filtrer les invites par balise :

1. Dans la bibliothèque d’invites, ouvrez le filtre **Balises**.
1. Sélectionnez une ou plusieurs balises.

La liste affiche les invites possédant **l** une des balises sélectionnées. Lorsque vous sélectionnez une balise qui comporte des sous-balises, la liste inclut également des invites balisées avec ces sous-balises. Pour supprimer une balise du filtre, sélectionnez la **x** sur son libellé.

#### Importer et exporter des balises au format CSV {#import-and-export-tags-with-csv}

* **Exporter au format CSV** comprend une colonne **balises** avec les balises de chaque invite.
* **Import CSV** lit une colonne facultative **balises**. Les autres colonnes sont **invite** et **catégorie** (obligatoire) et **sous-catégorie** (facultatif).

Dans la colonne **balises** :

* Séparez les balises par un point-virgule (`;`).
* Écrivez une sous-balise en tant que `Tag > Sub-tag`.

Par exemple : `Product line > Espresso; Campaign > Holiday 2026`

Si une balise n’existe pas encore dans le fichier, elle sera créée lors de l’importation.

### Attribution de balises lors du suivi des invites {#assign-tags-when-you-track-prompts}

Lorsque vous suivez une rubrique à partir de **Aperçu de la visibilité**, **Invite de recherche** ou **Comparaison de marché**, vous pouvez baliser les nouvelles invites à la même étape. Vous n’avez plus besoin d’ouvrir la bibliothèque d’invites par la suite pour les baliser.

1. Ouvrez **Présentation de la visibilité**, **Recherche rapide** ou **Comparaison de marché**.
1. Dans une ligne de rubrique ou d’invite, sélectionnez **Suivi**.

   ![Tableau des rubriques de comparaison de marchés avec un bouton de suivi sur chaque ligne](/help/dashboards/assets/brands-management-tags-market-comparison-track.png)

1. Dans la boîte de dialogue, sélectionnez les invites à ajouter, puis choisissez les **Marque**, **Marché**, **Langue** et **Catégorie**. Le champ **Balises** s’affiche après avoir choisi la marque et le marché.
1. Dans **Balises**, sélectionnez une ou plusieurs balises. Vous pouvez également sélectionner **Créer une balise** pour créer une balise.
1. Sélectionnez **Ajouter des invites**.

![Ajouter une rubrique à la boîte de dialogue de configuration avec le champ Balises et une balise sélectionnée](/help/dashboards/assets/brands-management-tags-track-dialog.png)

Gardez ces points à l’esprit :

* Les balises sélectionnées sont appliquées à **toutes** les invites que vous ajoutez à cette étape. Pour ajouter des invites à différentes balises, suivez-les séparément ou modifiez leurs balises ultérieurement dans la bibliothèque d&#39;invites.
* Les balises sont spécifiques à une marque et à un marché. Si vous modifiez la marque ou le marché dans la boîte de dialogue, les balises sélectionnées sont effacées.
* Si une invite que vous suivez se trouve déjà dans votre bibliothèque d&#39;invites, ses balises sont remplacées par celles que vous sélectionnez dans la boîte de dialogue. Si vous ne sélectionnez aucune balise, ses balises personnalisées existantes sont supprimées.

### Limites de balises personnalisées {#custom-tag-limits}

| Limite | Valeur |
|---|---|
| Longueur du nom de balise | 100 caractères |
| Niveaux de balises | Balise et un niveau de sous-balise |
| Balises par invite | 50, y compris la catégorie et la sous-catégorie de l&#39;invite |
| Balises dans un filtre de bibliothèque d’invites | 50 |

Pour plus d&#39;informations sur la bibliothèque d&#39;invites, voir [Bibliothèque d&#39;invites](/help/dashboards/prompt-management.md#prompt-library).

## Suivre d’autres marques {#track-other-brands}

Vous pouvez configurer d’autres marques pour fournir un contexte à la présence de votre marque.

Pour chaque marque suivie, spécifiez :

* Nom de la marque
* Site web

Le suivi d’autres marques permet à Présence de la marque de comparer vos performances à celles d’autres marques du même marché.

![Onglet Suivi des autres marques avec des options pour charger un fichier CSV ou ajouter une autre marque](/help/dashboards/assets/brands-management-track-other-brands.png)
