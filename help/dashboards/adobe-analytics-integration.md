---
title: Intégration d’Adobe Analytics
description: Découvrez comment connecter Adobe Analytics à Adobe Brand Visibility pour mesurer les résultats commerciaux, l’engagement sur le site et les découvertes pilotées par l’IA dans le tableau de bord du Trafic de recommandation.
feature: Referral Traffic
autotag-review: '2026-07-15T16:46:49.693Z'
TQID: 'https://experienceleague.adobe.com/H0p8HV2bf1KuKYqF1ByAF2BpGlb4YScsWDQU5mMkTRY'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: e69d5a42-0217-4ca5-9396-a9a826a170da
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: 958
ht-degree: 64%

---


# Intégration d’Adobe Analytics

L’intégration d’Adobe Analytics connecte Adobe Brand Visibility aux données Adobe Analytics de votre entreprise afin que vous puissiez mesurer la manière dont les découvertes pilotées par l’IA se traduisent par un engagement réel sur le site web et des résultats commerciaux. Une fois le processus d’intégration terminé, les données sont disponibles dans le tableau de bord **Trafic de recommandation** sous l’onglet **Impact commercial**.

En liant les données d’analyse aux informations de visibilité de l’IA, Adobe Brand Visibility vous permet de suivre :

* Interaction de la clientèle sur les pages recommandées par l’IA.
* Signaux de conversion liés aux parcours de découverte de l’IA.
* Impact des optimisations GEO sur les performances.

Cette intégration permet de combler le fossé entre la mesure de visibilité de l’IA et l’analyse des performances commerciales. Les équipes peuvent désormais voir non seulement où la marque apparaît dans les réponses de l’IA, mais aussi ce qui se passe après l’arrivée des utilisateurs et utilisatrices.

## Disponibilité {#availability}

>[!IMPORTANT]
>
>L’intégration d’Adobe Analytics est incluse dans l’offre Adobe Brand Visibility payante. La clientèle en version d’essai gratuite ne pourra pas connecter Adobe Analytics tant qu’elle n’aura pas effectué la mise à niveau vers une offre payante.

## Connexion d’Adobe Analytics au tableau de bord du Trafic de recommandation {#connect}

Le flux de connexion commence à partir du tableau de bord du [Trafic de recommandation](/help/dashboards/referral-traffic.md) comme suit :

1. Ouvrez le tableau de bord du [Trafic de recommandation](/help/dashboards/referral-traffic.md). La vue par défaut est **Informations sur le trafic**.

1. Sélectionnez l’onglet **Impact commercial**. Si aucun fournisseur Analytics n’est connecté, une bannière s’affiche : **Se connecter pour voir l’impact commercial**, avec **Se connecter à Analytics**.

   ![Trafic de recommandation, onglet Impact commercial avec la bannière Se connecter pour voir l’impact commercial](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. Sélectionnez **Se connecter à Analytics**, qui vous acheminera automatiquement vers **Gestion des marques > Analytics**. Dans le sélecteur de fournisseur Analytics, sélectionnez **Connecter Adobe Analytics**.

   ![Sélecteur de fournisseur Analytics dans la gestion des marques, avec Adobe Analytics, Google Analytics 4 et Customer Journey Analytics](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. Sous **Informations d’identification**, saisissez l’**ID client** et le **Secret client**, puis sélectionnez **Vérifier et continuer**. Veuillez noter les points suivants :

   * L’option **Vérifier et continuer** n’est disponible que lorsque les deux champs sont remplis.
   * Après une vérification réussie, les suites de rapports sont chargées.
   * Utilisez l’**ID client** et le **Secret client** d’un [compte technique](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/) qui a accès à la suite de rapports dont vous avez besoin.

1. Sous **Configuration**, choisissez une **Suite de rapports**.

   Lorsqu’une suite de rapports est sélectionnée, Adobe Brand Visibility charge les options **Dimension d’URL de page** disponibles pour cette suite.

1. Choisissez une **Dimension d’URL de page** (liste de dimensions spécifique à la suite), puis sélectionnez **Enregistrer et activer**.

   * La **Dimension d’URL de page** reste désactivée jusqu’à ce qu’une suite de rapports soit sélectionnée et que les dimensions soient chargées.
   * L’option **Enregistrer et activer** n’est disponible qu’après avoir sélectionné une dimension d’URL de page.

1. Après l’enregistrement, la configuration doit afficher le statut **Connecté**. Vous pouvez revenir au tableau de bord du Trafic de recommandation avec **Accéder au tableau de bord Trafic de recommandation**. Dans **Trafic de recommandation** dans l’onglet **Impact commercial**, le statut doit apparaître comme **Connecté à Adobe Analytics**.

### Après la connexion {#after-connect}

* Adobe Brand Visibility renvoie les **quatre dernières semaines calendaires complètes** et la **semaine calendaire en cours à ce jour**.
* Après le renvoi, les données sont actualisées **quotidiennement** avec une extraction de la **journée complète précédente**.

>[!NOTE]
>
>Le renvoi peut prendre quelques heures.

## Voir Impact commercial en action

La visibilité de l&#39;IA n&#39;est qu&#39;une partie de l&#39;histoire. Pour comprendre si vos efforts d’optimisation génèrent des résultats commerciaux, vous devez savoir ce qui se passe une fois que les visiteurs et visiteuses arrivent sur votre site.

Cette vidéo présente la vue **Impact commercial**, qui associe Adobe Brand Visibility à Adobe Analytics afin de montrer comment le trafic référencé par l’IA se traduit par de l’engagement, des conversions et des recettes. Vous pouvez ainsi mesurer la valeur réelle de votre présence IA.

>[!VIDEO](https://video.tv.adobe.com/v/3492507/?captions=fre_fr&learn=on){transcript=true}

## Fonctionnement {#how-it-works}

### Configuration

Lors de la configuration, vous définissez la suite de rapports et la dimension de page que Adobe Brand Visibility utilise pour l’ingestion Adobe Analytics. La dimension de page peut être le mappage de `variables/page` standard ou un `eVar` personnalisé, selon votre suite de rapports.

### Comment le trafic LLM est identifié

Le trafic provenant de LLM est identifié à l’aide d’Adobe Analytics [Type de référent : outils d’IA dédié à la conversation](https://experienceleague.adobe.com/fr/docs/analytics/components/dimensions/referrer-type#conversational-ai-tools).

### Données ingérées {#data-ingested}

Les données suivantes sont ingérées par Adobe Brand Visibility :

**Dimensions**

* Domaine du référent
* Type de référent
* Pays
* Type d’appareil
* Dimension de page sélectionnée

**Mesures**

* Pages vues
* Visites
* Visiteurs et visiteuses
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

### Utilisation de ces données par Adobe Brand Visibility

Ce jeu de données alimente les informations Adobe Brand Visibility pour :

* Performances du trafic LLM au niveau de la page.
* Performances des référents entre les sources LLM.
* Tendances régionales et au niveau des appareils.
* Résultats commerciaux en aval.

## Questions fréquentes {#faq}

Q : L’intégration d’Adobe Analytics est-elle disponible pendant la période d’essai ?

Non. L’intégration est disponible uniquement pour les clients Adobe Brand Visibility payants.

Q : Quelles données sont collectées ou stockées ?

Consultez le chapitre [Données ingérées](#data-ingested) ci-dessus. Adobe Brand Visibility fonctionne avec des mesures agrégées issues des API Adobe Analytics autorisées par votre organisation, et non avec les données brutes au niveau de l’accès.

Q : Comment les données sont-elles ingérées ?

Votre entreprise autorise Adobe Brand Visibility à interroger les API Adobe Analytics. Le trafic de recommandation aligné sur les sources LLM est consommé via ces API.

Q : À quelle fréquence les données sont-elles actualisées ?

Les données sont actualisées **tous les jours** (le jour précédent complet une fois le renvoi terminé).

Q : Les données brutes au niveau de l’accès sont-elles stockées dans Adobe Brand Visibility ?

Non. Seules les mesures **agrégées** sont utilisées pour comprendre les modèles et les tendances de trafic.

Q : Les URL complètes, les chaînes de requête ou le contenu des pages sont-ils stockés ?

Les URL complètes utilisées pour la dimension de page sélectionnée peuvent être ingérées ; les chaînes de requête et le contenu des pages ne sont pas ingérés pour cette intégration.

Q : Les identifiants d’utilisation (ECID, adresse IP, ID de cookie) sont-ils stockés ?

Non.

Q : Combien de temps les données sont-elles conservées ?

Gardez à l’esprit que les politiques de conservation peuvent évoluer. Actuellement, les données sont stockées indéfiniment.

Q : Les données sont-elles chiffrées en transit et au repos ?

Actuellement, les données sont chiffrées en transit et non au repos. Cela peut changer dans les futures mises à jour.

Q : Les données historiques sont-elles renvoyées ?

Oui. Après une configuration réussie, les quatre dernières semaines calendaires complètes et la semaine calendaire en cours sont renvoyées. Voir aussi [Après la connexion](#after-connect).
