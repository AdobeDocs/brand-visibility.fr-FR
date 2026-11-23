---
title: Démarrage rapide
description: Découvrez comment intégrer votre marque et votre domaine, activer votre version d’essai ou terminer la configuration pour Adobe Brand Visibility (anciennement LLM Optimizer).
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f7c00d6696d5b660bc5563a4e8d1fcfc9e534998
workflow-type: tm+mt
source-wordcount: '1366'
ht-degree: 83%
---

# Démarrage rapide

Pour commencer à utiliser Adobe Brand Visibility, suivez le processus d’intégration. Ensuite, personnalisez les catégories, les rubriques et les prompts, configurez le transfert du journal CDN et ouvrez les [tableaux de bord](/help/dashboards/dashboards-overview.md) pour obtenir des informations plus complètes.

>[!NOTE]
>
>LLM Optimizer est désormais Adobe Brand Visibility, qui associe les fonctionnalités d’optimisation d’Adobe à l’intelligence du marché de Semrush dans un seul workflow. Les clientes et clients peuvent désormais passer facilement de la compréhension des lacunes de visibilité de l’IA à la hiérarchisation des opportunités et au déploiement d’optimisations qui améliorent la visibilité de la marque.


## Expérience axée sur la marque {#brand-centric-experience}

Par défaut, la nouvelle clientèle commence par une interface ciblée et axée sur la marque, avec une configuration axée sur l’intégration. Dans cette interface, chaque organisation commence par une marque active et d’autres marques suggérées parmi lesquelles choisir. <!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## Vue d’ensemble de l’intégration

Le processus d’intégration commence par votre domaine et le nom de votre marque. Chaque partie du parcours d’intégration est détaillée ci-dessous, ainsi que des conseils utiles pour commencer à utiliser Adobe Brand Visibility dès que possible.

### Autoriser Adobe Brand Visibility à accéder aux pages publiques

Pour fournir un contenu précis et des recommandations techniques, Adobe Brand Visibility doit pouvoir accéder à vos pages destinées au public. Pour ce faire, un robot d&#39;exploration interne sécurisé (agent utilisateur Spacecat/1.0) et le service d’IA dédiée au contenu permettent d’y parvenir.

Le service IA dédiée au contenu analyse le contenu accessible au public afin de créer une base de connaissances qui alimente des fonctionnalités telles que les opportunités de FAQ, la vérification des allégations de marque et les recommandations de contenu.

#### Exigences de configuration

* Ajoutez l’agent utilisateur `Spacecat/1.0` à la liste autorisée dans le fichier robots.txt de votre site ou dans les règles de gestion du trafic de robots.
* Placez sur la liste autorisée les adresses IP et plages CIDR répertoriées ci-dessous dans la configuration de gestion du trafic de votre réseau CDN, de votre pare-feu ou de votre trafic de robots pour permettre aux services Adobe Brand Visibility d’accéder à vos pages accessibles au public.
* Assurez-vous que les pages destinées au public ne sont pas bloquées au niveau du domaine ou du réseau CDN. L’accès restreint peut empêcher Adobe Brand Visibility d’analyser le contenu et de générer des informations et des recommandations d’optimisation.

#### Adresses IP à placer sur la liste autorisée

Pour que Adobe Brand Visibility puisse accéder à votre contenu destiné au public, placez sur la liste autorisée les adresses IP et plages CIDR suivantes :

* `18.232.5.47`
* `3.94.219.54`
* `34.205.100.249`
* `44.218.57.115`
* `54.87.205.187`
* `20.14.237.169`
* `20.14.237.68`
* `20.14.237.145`
* `20.14.237.180`
* `52.138.118.227`
* `4.152.82.80/28`
* `4.153.64.32/28`
* `4.152.81.16/28`
* `4.152.81.32/28`
* `4.152.81.48/28`
* `4.152.81.64/28`
* `4.152.81.80/28`
* `4.152.81.96/28`
* `4.152.81.112/28`
* `4.152.81.128/28`
* `4.152.81.144/28`
* `4.152.81.160/28`
* `4.152.81.176/28`
* `4.152.81.192/28`
* `4.152.81.208/28`
* `4.152.81.224/28`
* `4.152.81.240/28`

#### Résolution des problèmes d’accès

Si la visibilité du contenu apparaît faible dans le tableau de bord ou si les recommandations attendues sont manquantes, vérifiez que Adobe Brand Visibility a accès à vos pages accessibles au public.L’accès restreint est une cause courante d’indexation incomplète et peut affecter des fonctionnalités telles que les opportunités de FAQ, la vérification des allégations de marque et les recommandations de contenu.

Assurez-vous également que l’agent utilisateur `Spacecat/1.0` et les adresses IP répertoriées ci-dessus sont autorisés par les configurations de contrôle d’accès applicables de votre site.

## Étape 1 : Intégrer votre nom de marque et votre domaine {#step-1-onboard-your-domain}

Pour commencer à utiliser Adobe Brand Visibility, activez d’abord votre version d’essai (si éligible) et intégrez votre nom de marque et votre domaine.

### Activer votre version d’essai

Le flux d’activation diffère en fonction de votre produit Adobe.

#### Clients AEM Cloud

Pour activer votre version d’essai, en tant que membre de la clientèle AEM Cloud, vous pouvez effectuer l’une des opérations suivantes :

* Accédez à [Experience Hub](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/experience-hub/experience-hub) et utilisez la carte Annonce de produit pour activer Adobe Brand Visibility. Après avoir sélectionné **Essayer Adobe Brand Visibility**, vous accédez à [https://abv.adobe.com](https://abv.adobe.com). Connectez-vous via IMS, puis saisissez un domaine et un nom de marque pour démarrer le processus d’intégration.
* Ou accédez directement à [https://abv.adobe.com](https://abv.adobe.com) et connectez-vous.

![Version d’essai d’Adobe Brand Visibility](/help/overview/assets/llm-trial.png)

#### Adobe Analytics et Adobe Customer Journey Analytics

Pour la clientèle Adobe Analytics et Adobe Customer Journey Analytics, une bannière s’affiche sur la page d’accueil d’Experience Cloud.

![Page d’accueil d’Experience Cloud avec la bannière Démarrer la version d’essai Adobe Brand Visibility](/help/overview/assets/experience-cloud-llmo-trial-banner.png)

Vous pouvez activer votre version d’essai de l’une des façons suivantes :

* Sélectionnez **Démarrer la version d’essai Adobe Brand Visibility** dans la bannière.
* Accédez directement à [https://abv.adobe.com](https://abv.adobe.com) et connectez-vous.

Une fois l’essai actif, continuez en intégrant votre nom de marque et votre domaine.

>[!NOTE]
>
> * **Essai gratuit :** la clientèle AEM Cloud et Adobe Analytics/Customer Journey Analytics peut utiliser la version d’essai gratuite d’Adobe Brand Visibility.
> * **Les personnes qui activent l’essai à partir du 1er avril 2026 inclus** peuvent utiliser jusqu’à 100 prompts et un domaine. Elles peuvent également déployer des optimisations sur un maximum de 50 URL pour un seul type d’opportunité.
> * **Les clients qui ont activé l’essai avant le 1er avril 2026** continuent d’avoir accès à jusqu’à 200 prompts en vertu de leurs conditions actuelles.
>
>L’utilisation au-delà des limites incluses nécessite un contrat de licence distinct. L’accès est fourni en l’état et selon la disponibilité. Il peut être modifié, limité ou supprimé à tout moment. Contactez votre représentant commercial ou représentante commerciale pour plus d’informations.

#### Intégrer votre nom de marque et votre domaine

Saisissez le nom de votre marque et votre domaine pour commencer à utiliser Adobe Brand Visibility.

1. Saisissez le nom de votre marque et le domaine associé.

   * Il s’agit du domaine principal dans lequel vous souhaitez analyser et optimiser le contenu.

1. Terminez l’intégration.

   * Adobe Brand Visibility commence ensuite à analyser votre domaine et à générer des informations.

>[!NOTE]
>Les nouveaux prompts n’apparaîtront pas dans la [vue Visibilité de la marque](/help/dashboards/brand-visibility-overview.md) tant que le traitement ne sera pas terminé.

>[!NOTE]
>Le domaine fourni sera utilisé par toutes les personnes membres de votre organisation et ne peut pas être modifié.

Un petit ensemble de catégories, de rubriques et de prompts sera généré pendant la phase d’intégration. L’analyse de présence de la marque sur ces prompts sera disponible peu de temps après l’intégration de votre site.

La possibilité de déployer des optimisations en périphérie est également disponible. Pour en savoir plus, consultez [Optimize at Edge — Questions fréquentes](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions).

Configurez ensuite le [transfert du journal CDN](#step-4) pour l’analyse du trafic. Adobe Brand Visibility a besoin des données et des informations de présence de la marque issues du trafic généré par l’IA agentique et du trafic de recommandation pour identifier les opportunités et fournir des conseils afin de renforcer la visibilité de l’IA.

### Clientèle non AEM Cloud

Une fois que votre organisation aura finalisé l’accord commercial, l’intégration à Adobe Brand Visibility est effective, avec le domaine sélectionné par votre organisation. Une fois l’intégration terminée, connectez-vous à [https://abv.adobe.com](https://abv.adobe.com).

## Étape 2 : personnalisation des catégories, des rubriques et des prompts {#step-2-customize-categories-topics-and-prompts}

Une fois votre site intégré, vous pouvez afficher l’analyse de présence de la marque en fonction du petit ensemble de propts qui ont été générés automatiquement pendant la phase d’intégration. À l’avenir, vous pourrez personnaliser les catégories, les rubriques et les prompts de votre marque.

### Catégories, rubriques et prompts d’expérience axée sur la marque

Vous pouvez ajouter des catégories, des rubriques et des prompts comme suit :

* **Catégories** — Accédez à **Gestion des marques** et cliquez sur **Catégories**. Les catégories sont définies au niveau global et s’appliquent à toutes les marques gérées par Gestion des marques.

  ![Gestion des marques avec catégories dans la navigation](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **Rubriques et prompts** — Accédez à **Gestion des prompts** pour créer des rubriques et des prompts, y compris des prompts d’une marque spécifique.

>[!NOTE]
>Les prompts exacts que vous demandez aux LLM ne sont pas disponibles publiquement, car ils ne sont pas divulgués par les LLM.

>[!NOTE]
>
> Pour plus d’informations sur la configuration des catégories, rubriques et prompts, reportez-vous à la page [Bonnes pratiques pour la configuration des catégories, rubriques, prompts](/help/overview/best-practices-topics-prompts.md).

## Étape 3 : informations sur la présence de la marque

Une fois votre domaine intégré, des informations initiales s’affichent dans la vue Présence de la marque en fonction des prompts qui ont été générés automatiquement lors de l’intégration. Une fois que vous avez personnalisé vos propres catégories, rubriques et prompts, Adobe Brand Visibility déclenche automatiquement l’analyse de présence de la marque sur les prompts que vous avez fournis et les résultats seront disponibles sous 24 heures.

Accédez à **Présence de la marque** et sélectionnez une marque pour laquelle vous souhaitez consulter la présence à l’aide du menu déroulant de la marque. Vous pouvez également consulter la visibilité de la marque au niveau de **Toutes les marques** avec cette expérience.

## Étape 4 : fournir des informations pour le transfert du journal CDN {#step-4}

Pour accéder aux informations sur le trafic généré par l’IA agentique et le trafic de recommandation, enregistrez le transfert des journaux CDN afin qu’Adobe Brand Visibility puisse lire vos journaux d’accès.

### Transfert des journaux CDN

Vous pouvez ajouter des informations de transfert des journaux CDN à partir de **Gestion des marques** comme suit : ouvrez **Gestion des marques** et cliquez sur le libellé **CDN**.

![Gestion des marques — Transfert des journaux CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>Pour plus de détails concernant le transfert des journaux lors de l’utilisation d’un CDN géré par la clientèle (BYOCDN), consultez [Vue d’ensemble du transfert de journaux BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).


## Étape 5 : explorer les tableaux de bord et prendre des mesures

Après avoir fourni des informations pour le transfert des journaux CDN, vous pouvez accéder au tableau de bord souhaité à partir de la section de navigation à gauche.

* afficher la [vue Visibilité de la marque](/help/dashboards/brand-visibility-overview.md), visualiser votre score de visibilité et suivre vos performances par rapport aux autres marques ;
* explorer les tableaux de bord du trafic généré par l’IA [agentique](/help/dashboards/agentic-traffic.md) et du [trafic de recommandation](/help/dashboards/referral-traffic.md), si le transfert des journaux CDN a été configuré ;
* Utiliser les [opportunités](/help/dashboards/opportunities-overview.md) pour identifier les améliorations de contenu et techniques ;
* exporter des données et collaborer avec votre équipe ou inviter vos collègues à utiliser le produit.

Enfin, pour comprendre pleinement les fonctionnalités d’Adobe Brand Visibility, vous devez explorer tous les [tableaux de bord](/help/dashboards/dashboards-overview.md) disponibles.

