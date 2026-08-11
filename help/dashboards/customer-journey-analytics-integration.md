---
title: Intégration de Customer Journey Analytics
description: Découvrez comment connecter Customer Journey Analytics (CJA) à Adobe Brand Visibility pour mesurer les résultats commerciaux, l’engagement sur le site et les découvertes pilotées par l’IA dans le tableau de bord du Trafic de recommandation.
feature: Referral Traffic
source-git-commit: 5fbf99d1003739eb239cd7ad725c858ba5d7c853
workflow-type: tm+mt
source-wordcount: '1534'
ht-degree: 9%

---


# Intégration de Customer Journey Analytics

L’intégration de Customer Journey Analytics (CJA) connecte Adobe Brand Visibility aux données CJA de votre entreprise afin que vous puissiez mesurer la manière dont la découverte pilotée par l’IA se traduit par un engagement réel du site web, des conversions et des résultats commerciaux. Une fois l&#39;intégration configurée, les données sont disponibles dans le tableau de bord **Trafic de recommandation** sous l&#39;onglet **Impact commercial**.

En connectant CJA, vous pouvez comprendre :

* Engagement sur les pages atteintes à partir des plateformes d’IA.
* Tendances de trafic et de conversion associées aux recommandations par l’IA.
* Chiffre d’affaires et résultats commerciaux, lorsque ces champs sont disponibles dans la vue de données sélectionnée.
* L’impact en aval du travail d’optimisation de la géolocalisation et de la visibilité de l’IA

## Disponibilité {#availability}

L’intégration de CJA est disponible une fois qu’elle a été activée pour votre organisation. Lorsqu’il est disponible, **&#x200B;**&#x200B;apparaît avec Adobe Analytics et GA4 dans le sélecteur de fournisseur d’analyses sous **Gestion des marques > Analytics**.

L’accès à CJA est distinct de l’accès à Adobe Brand Visibility. L’utilisateur Adobe connecté doit disposer d’un droit CJA actif et d’un accès à la vue de données requise dans la même organisation IMS que le site Adobe Brand Visibility sélectionné.

## Avant de commencer {#before-you-begin}

Pour établir la connexion, vous devez :

* Une Adobe ID avec un accès Customer Journey Analytics actif.
* Accès à la vue de données CJA que vous souhaitez connecter.
* Accès dans la même organisation IMS que le site Adobe Brand Visibility sélectionné.
* Autorisation de gérer la configuration dans Adobe Brand Visibility (sinon la configuration est visible, mais ses actions sont désactivées).

Vous n’avez **pas** besoin de créer un projet Adobe Developer Console, de configurer des informations d’identification de serveur à serveur, de fournir un compte technique ou de saisir un identifiant client ou un secret client. Adobe Brand Visibility utilise votre connexion Adobe existante pour découvrir les vues de données CJA auxquelles vous avez déjà accès. Aucune fenêtre OAuth distincte ni aucun aller-retour de consentement ne sont requis.

## Connexion de Customer Journey Analytics au tableau de bord du Trafic de recommandation {#connect}

Le flux de connexion commence à partir du tableau de bord du [Trafic de recommandation](/help/dashboards/referral-traffic.md) comme suit :

1. Ouvrez le Trafic de recommandation **&#x200B;**&#x200B;dans Adobe Brand Visibility. La vue par défaut est **Informations sur le trafic**.

1. Sélectionnez l’onglet **Impact commercial**. Si aucun fournisseur Analytics n’est connecté, une bannière s’affiche : **Se connecter pour voir l’impact commercial**, avec **Se connecter à Analytics**.

   ![Trafic de recommandation, onglet Impact commercial avec la bannière Se connecter pour voir l’impact commercial](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Sélectionnez **Se connecter à Analytics**, qui vous acheminera automatiquement vers **Gestion des marques > Analytics**. Dans le sélecteur de fournisseur Analytics, sélectionnez **Connecter Customer Journey Analytics**.

   ![Sélecteur de fournisseur Analytics dans la gestion des marques, avec Adobe Analytics, Google Analytics 4 et Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Si vous y êtes invité, sélectionnez **Se connecter** et authentifiez-vous auprès de l’Adobe ID ayant accès à CJA dans l’organisation IMS du site, puis sélectionnez **Se connecter**. Adobe Brand Visibility détecte les vues de données CJA disponibles par le biais de votre accès Adobe existant et les regroupe par connexion CJA lorsque ces informations sont disponibles.

   ![Étape de connexion Customer Journey Analytics avec le bouton Connexion](/help/dashboards/assets/brands-management-cja-connect.png)

1. Examinez la **Vue de données** suggérée. Adobe Brand Visibility présélectionne une vue de données recommandée lorsque cela est possible ; vous pouvez en sélectionner une autre.

   ![Sélecteur de vue de données regroupé par connexion CJA](/help/dashboards/assets/brands-management-cja-select-data-view.png)

1. Examinez la suggestion **Mappage de champs**. Les identifiants de composant CJA varient selon la vue de données. Adobe Brand Visibility mappe donc les dimensions et les mesures de la vue de données sélectionnée aux champs utilisés par l’impact commercial. Confirmez chaque mappage requis :

   * Dimensions requises : **URL de la page**, **Domaine référent**, **Pays** et **Type d’appareil**.
   * Mesures requises : **Pages vues**, **Visites** et **Visiteurs**.
   * Incluez éventuellement des champs supplémentaires disponibles dans la vue de données, tels que Revenu, Commandes, Unités, Paniers, Passages en caisse, Durée de la visite, Entrées, Sorties et Rebonds.

   ![Mappage de champs obligatoire entre les champs d’impact commercial et les composants CJA](/help/dashboards/assets/brands-management-cja-review-required-mapping.png)

1. Sélectionnez **Enregistrer et activer**. Après l’enregistrement, la configuration affiche le statut **Connecté**. Sélectionnez **Accéder au tableau de bord du Trafic de recommandation** pour revenir à **Trafic de recommandation > Impact commercial**.

   Configuration de ![Adobe Brand Visibility affichant le statut Connecté pour Customer Journey Analytics](/help/dashboards/assets/brands-management-cja-connected.png)

>[!NOTE]
>
>Les vues de données et les mappages de champs suggérés sont indicatifs. Examinez-les avant d’enregistrer, en particulier lorsque la vue de données utilise des noms de composant XDM personnalisés.

### Après la connexion {#after-connect}

* Lors de la première activation, Adobe Brand Visibility renvoie les **quatre dernières semaines calendaires complètes** et la **semaine calendaire actuelle au jour précédent**.
* Après le renvoi, les données sont actualisées **quotidiennement** avec une extraction de la **journée complète précédente**.
* Lorsqu’une configuration CJA existante est mise à jour (par exemple, pour modifier la vue de données), Adobe Brand Visibility actualise la semaine calendaire en cours tout en conservant les semaines historiques chargées précédemment.

>[!NOTE]
>
>Le renvoi initial peut prendre quelques heures. Le tableau de bord de l’impact commercial commence à se remplir progressivement à mesure que les données arrivent ; aucune action n’est requise pendant l’exécution du renvoi.

## Fonctionnement {#how-it-works}

### Modèle de connexion

La connexion utilise votre connexion Adobe IMS existante pour confirmer l’accès CJA actif dans l’organisation IMS du site sélectionné et pour découvrir les vues de données que vous pouvez utiliser. Les informations d’identification gérées par Adobe effectuent les lectures planifiées de l’API CJA sur le serveur principal de Adobe Brand Visibility ; vous ne créez ou n’envoyez jamais d’informations d’identification et votre jeton d’accès Adobe n’est pas conservé dans le planning d’ingestion. La connexion n’accorde pas de nouvel accès à CJA ; elle expose uniquement les vues de données déjà disponibles.

### Mappage des champs et des vues de données

Les vues de données CJA peuvent exposer le même concept commercial sous différents identifiants de composant XDM. Par conséquent, Adobe Brand Visibility suggère un mappage des composants de la vue de données sélectionnée vers un schéma d’impact commercial stable lors de la configuration. Les mappages obligatoires doivent être confirmés avant que l’intégration puisse être activée.

| Champ Impact commercial | Composant CJA sélectionné lors de la configuration |
| --- | --- |
| URL de page | Dimension contenant l’URL ou l’identifiant de page |
| Domaine référent | Dimension contenant l’hôte ou le domaine référent |
| Pays | Dimension contenant le pays du visiteur |
| Type d’appareil | Dimension contenant la catégorie ou le type d’appareil |
| Pages vues | Mesure représentant les pages vues |
| Visites | Mesure représentant des visites ou des sessions |
| Visiteurs et visiteuses | Mesure représentant les visiteurs |

Les mappages facultatifs (Revenu, Commandes, Unités, Paniers, Passages en caisse, Durée de la visite, Entrées, Sorties, Rebonds et champs similaires) sont inclus uniquement lorsqu’ils sont activés et disponibles dans la vue de données sélectionnée.

### Comment le trafic LLM est identifié

Adobe Brand Visibility utilise la dimension **domaine référent** mappée pour identifier le trafic provenant des plateformes d’IA prises en charge. Contrairement à l’intégration d’Adobe Analytics, ce flux ne dépend pas de la classification de type Référent d’Adobe Analytics. La liste des domaines référents pris en charge est gérée par Adobe et peut s’allonger au fil du temps.

### Données ingérées {#data-ingested}

Chaque extraction planifiée récupère les données de rapport CJA agrégées pour le mappage de champs configuré.

**Dimensions requises**

* Dimension d’URL de page sélectionnée
* Domaine référent
* Pays
* Type d’appareil

**Mesures requises**

* Pages vues
* Visites
* Visiteurs et visiteuses

**Mesures facultatives, une fois mappées et activées**

* Entrées
* Sorties
* Rebonds
* Visites sur une seule page
* Temps passé
* Paniers
* Ajouts au panier
* Retraits du panier
* Consultations du panier
* Passages en caisse
* Commandes
* Revenu
* Unités

La disponibilité du champ dépend de la vue de données CJA sélectionnée. Un champ facultatif qui n’est pas mappé n’est jamais demandé à CJA.

### Utilisation de ces données par Adobe Brand Visibility

Ce jeu de données alimente les informations sur l’impact commercial pour :

* Performances du référencement LLM au niveau de la page.
* Performances des référents sur plusieurs sources d’IA.
* Tendances des pays et des appareils.
* Résultats d’engagement et de commerce, lorsque ces champs sont mappés.
* Tendances quotidiennes et hebdomadaires du trafic.

## Questions fréquentes {#faq}

Q : Ai-je besoin d’un compte technique, d’un identifiant client ou d’un secret client ?

Non. Utilisez votre connexion Adobe existante. Adobe Brand Visibility gère les informations d’identification utilisées pour les lectures planifiées de l’API CJA.

Q : La connexion ouvre-t-elle une fenêtre OAuth distincte ?

Non. L’intégration à CJA utilise la session Adobe déjà active dans Adobe Brand Visibility.

Q : Pourquoi Customer Journey Analytics est-il absent du sélecteur de fournisseur ?

L’intégration doit être activée pour votre organisation. S’il doit être disponible, mais qu’il ne s’affiche pas, contactez votre représentant Adobe ou votre équipe d’assistance.

Q : Pourquoi ma vue de données est-elle manquante ?

Vérifiez que l’Adobe ID connecté dispose d’un accès CJA actif, que la vue de données appartient à la même organisation IMS que le site Adobe Brand Visibility sélectionné et que vous pouvez accéder à cette vue de données directement dans CJA. Une fois l’accès modifié, déconnectez-vous et reconnectez-vous si nécessaire, puis sélectionnez de nouveau **Se connecter**.

Q : Pourquoi l’option Enregistrer et activer est-elle désactivée ?

Chaque dimension et mesure requise doit avoir un mappage, et vous avez besoin d’une autorisation pour gérer la configuration dans Adobe Brand Visibility.

Q : Puis-je modifier le mappage des champs suggéré ?

Oui. Les suggestions sont préremplies pour plus de commodité : sélectionnez un autre composant CJA compatible pour n’importe quel champ avant d’enregistrer. Les champs obligatoires ne peuvent pas être omis ; les champs facultatifs peuvent être activés ou désactivés.

Q : Quelles données sont collectées ou stockées ?

Voir [Données ingérées](#data-ingested) ci-dessus. Adobe Brand Visibility récupère les résultats de rapports CJA agrégés pour les dimensions et les mesures sélectionnées lors de la configuration. Il ne demande pas de lignes brutes au niveau de l’événement via cette intégration.

Q : Les identifiants d’utilisateur sont-ils ingérés ?

Non. Adobe Brand Visibility ne demande pas d’ECID, d’adresse IP, de cookie ou d’identifiant d’appareil via cette intégration.

Q : Les URL complètes, les chaînes de requête ou le contenu de page sont-ils ingérés ?

La valeur renvoyée pour la dimension URL de la page sélectionnée dépend de la configuration de votre vue de données CJA. Elle peut contenir une URL complète, un chemin, un nom de page ou un autre identifiant de page. Le contenu de page lui-même n’est jamais ingéré.

Q : À quelle fréquence les données sont-elles actualisées ?

Les données sont actualisées **tous les jours** (le jour précédent complet une fois le renvoi terminé).

Q : Les données historiques sont-elles renvoyées ?

Oui. La première configuration renvoie les quatre dernières semaines calendaires complètes et la semaine calendaire en cours jusqu’au jour précédent. Voir aussi [Après la connexion](#after-connect).

Q : Puis-je modifier la vue de données ultérieurement ?

Oui. Sélectionnez **Reconfigurer** dans le résumé connecté, choisissez une autre vue de données, vérifiez son mappage de champs et enregistrez à nouveau.
