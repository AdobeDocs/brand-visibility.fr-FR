---
title: Démarrage rapide
description: Découvrez comment intégrer votre marque et votre domaine, activer votre version d’évaluation et terminer la configuration de Adobe Brand Visibility (anciennement LLM Optimizer).
feature: Quickstart, Onboarding
autotag-review: '2026-07-15T18:07:16.514Z'
TQID: 'https://experienceleague.adobe.com/Hp5j1st4fkfiBVKTTL-eHQX6Ovmw61-2hX2g1T8Ui8Y'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
source-git-commit: ecc41f157b55964e9983288085c17098b17507e4
workflow-type: tm+mt
source-wordcount: 1234
ht-degree: 52%

---


# Démarrage rapide

Pour commencer à utiliser Adobe Brand Visibility, suivez le processus d’intégration. Ensuite, personnalisez les catégories, les rubriques et les prompts, configurez le transfert du journal CDN et ouvrez les [tableaux de bord](/help/dashboards/dashboards-overview.md) pour obtenir des informations plus complètes.

>[!NOTE]
>
>LLM Optimizer est devenu Adobe Brand Visibility, associant les fonctionnalités d’optimisation d’Adobe à l’intelligence du marché de Semrush dans un seul workflow. Les clients peuvent désormais passer facilement de la compréhension des lacunes de visibilité de l’IA à la hiérarchisation des opportunités et au déploiement d’optimisations qui améliorent la visibilité des marques.


## Expérience axée sur la marque {#brand-centric-experience}

Par défaut, les clients commencent dans une interface ciblée et axée sur la marque, avec une configuration pilotée par l’intégration. Dans cette interface, chaque organisation commence par une marque active et d’autres marques suggérées parmi lesquelles choisir. <!--Existing Adobe Brand Visibility customers will shift to this Brand Centric experience gradually.-->

## Vue d’ensemble de l’intégration

Le processus d’intégration commence par votre domaine et le nom de votre marque. Chaque partie du parcours d’intégration est détaillée ci-dessous, avec des conseils utiles pour commencer à utiliser Adobe Brand Visibility dès que possible.

### Autoriser Adobe Brand Visibility à accéder aux pages publiques

Pour fournir un contenu précis et des recommandations techniques, Adobe Brand Visibility doit pouvoir accéder à vos pages destinées au public. Pour ce faire, un robot d’exploration interne sécurisé (agent utilisateur Spacecat/1.0) est utilisé.

Configuration requise :

* Ajoutez l’agent utilisateur Spacecat/1.0 à la liste autorisée dans le fichier robots.txt de votre site ou dans les règles de gestion du trafic de robots.
* Assurez-vous que les pages ne sont pas bloquées au niveau du domaine ou du réseau CDN. Les pages bloquées ne peuvent pas être indexées, ce qui signifie que les tâches d’optimisation et les informations ne peuvent pas être générées pour elles.

Si la visibilité du contenu semble faible dans le tableau de bord, vérifiez que le robot d’exploration a accès à vos domaines. L’accès restreint est une cause courante d’indexation incomplète.

## Étape 1 : Intégrer votre nom de marque et votre domaine {#step-1-onboard-your-domain}

Pour commencer à utiliser Adobe Brand Visibility, commencez par activer votre version d’évaluation (si éligible) et intégrez votre nom de marque et votre domaine.

### Activer votre version d’essai

Le flux d’activation diffère en fonction de votre produit Adobe.

#### Clients AEM Cloud

Pour activer votre version d’essai, en tant que membre de la clientèle AEM Cloud, vous pouvez effectuer l’une des opérations suivantes :

* Accédez à [&#128279;](https://experienceleague.adobe.com/fr/docs/experience-manager-cloud-service/content/experience-hub/experience-hub) et utilisez la carte Annonce de produit pour activer Adobe Brand Visibility. Après avoir sélectionné **Essayer Adobe Brand Visibility**, vous êtes redirigé vers [https://abv.adobe.com](https://abv.adobe.com). Connectez-vous via IMS, puis saisissez un domaine et un nom de marque pour démarrer le processus d’intégration.
* Ou accédez directement à [&#128279;](https://abv.adobe.com) et connectez-vous.

![Version d&#39;évaluation de &#x200B;](/help/overview/assets/llm-trial.png)

#### Adobe Analytics et Adobe Customer Journey Analytics

Pour les clients Adobe Analytics et Adobe Customer Journey Analytics, une bannière s’affiche sur la page d’accueil d’Experience Cloud.

![Page d’accueil d’Experience Cloud avec la bannière Démarrer la version d’essai de Adobe Brand Visibility](/help/overview/assets/experience-cloud-llmo-trial-banner.png)

Vous pouvez activer votre version d’essai de l’une des façons suivantes :

* Sélectionnez **Démarrer la version d’évaluation de Adobe Brand Visibility** dans la bannière.
* Accédez directement à [&#128279;](https://abv.adobe.com) et connectez-vous.

Une fois l’essai actif, continuez en intégrant votre nom de marque et votre domaine.

>[!NOTE]
>
> * **Version d’essai gratuite :** les clients AEM Cloud et Adobe Analytics/Customer Journey Analytics peuvent utiliser la version d’essai gratuite de Adobe Brand Visibility.
> * **Les personnes qui activent l’essai le ou après le 1er avril 2026** peuvent utiliser jusqu’à 100 prompts et un domaine. Elles peuvent également déployer des optimisations sur jusqu’à 10 URL pour un seul type d’opportunité.
> * **Les clients qui ont activé l’essai avant le 1er avril 2026** continuent d’avoir accès à jusqu’à 200 prompts en vertu de leurs conditions actuelles.
>
>L’utilisation au-delà des limites incluses nécessite un contrat de licence distinct. L’accès est fourni en l’état et selon la disponibilité. Il peut être modifié, limité ou supprimé à tout moment. Contactez votre représentant commercial ou représentante commerciale pour plus d’informations.

#### Intégrer votre nom de marque et votre domaine

Intégrez votre nom de marque et votre domaine pour commencer à utiliser Adobe Brand Visibility.

1. Saisissez le nom de votre marque et le domaine associé.

   * Il s’agit du domaine principal dans lequel vous souhaitez analyser et optimiser le contenu.

1. Terminez l’intégration.

   * Une fois envoyé, Adobe Brand Visibility commence à analyser votre domaine et à générer des informations.

>[!NOTE]
>Les invites nouvellement ajoutées n&#39;apparaîtront pas dans la vue de Visibilité des marques [&#128279;](/help/dashboards/brand-visibility-overview.md) tant que le traitement n&#39;est pas terminé.

>[!NOTE]
>Le domaine fourni sera utilisé par toutes les personnes membres de votre organisation et ne peut pas être modifié.

Un petit ensemble de catégories, de rubriques et de prompts sera généré pendant la phase d’intégration. L’analyse de présence de la marque sur ces prompts sera disponible peu de temps après l’intégration de votre site.

La possibilité de déployer des optimisations en périphérie est également disponible. En savoir plus sur [Optimisation sur Edge - Questions fréquentes](/help/dashboards/optimize-at-edge/overview.md#frequently-asked-questions).

Configurez ensuite le [transfert du journal CDN](#step-4) pour l’analyse du trafic. Adobe Brand Visibility a besoin des données et des informations de Présence des marques des agences et du trafic de recommandation pour identifier les opportunités et fournir des recommandations prescriptives qui augmentent la visibilité de l&#39;IA.

### Clientèle non AEM Cloud

Une fois que votre organisation a finalisé l’accord commercial, vous êtes intégré à Adobe Brand Visibility avec le domaine sélectionné par votre organisation. Une fois l’intégration terminée, connectez-vous à [&#128279;](https://abv.adobe.com).

## Étape 2 : personnalisation des catégories, des rubriques et des prompts {#step-2-customize-categories-topics-and-prompts}

Une fois votre site intégré, vous pouvez afficher l’analyse de présence de la marque en fonction du petit ensemble de propts qui ont été générés automatiquement pendant la phase d’intégration. À l’avenir, vous pourrez personnaliser les catégories, les rubriques et les prompts de votre marque.

### Catégories, rubriques et suggestions d’expérience axée sur la marque

Vous pouvez ajouter des catégories, des rubriques et des invites comme suit :

* **Catégories** - Accédez à **Gestion des marques** et cliquez sur **Catégories**. Les catégories sont définies au niveau global et s’appliquent à toutes les marques gérées par Gestion des marques.

  ![Gestion des marques avec catégories dans la navigation](/help/assets/brand-centric-experience/llmo-app-shell.png)

* **Rubriques et invites** - Accédez à **Gestion des invites** pour créer des rubriques et des invites, y compris des invites pour une marque spécifique.

>[!NOTE]
>Les prompts exacts que vous demandez aux LLM ne sont pas disponibles publiquement car ils ne sont pas divulgués par les LLM.

>[!NOTE]
>
> Pour plus d’informations sur la configuration des catégories, rubriques et prompts, reportez-vous à la page [Bonnes pratiques pour la configuration des catégories, rubriques, prompts](/help/overview/best-practices-topics-prompts.md).

## Étape 3 : informations sur la présence de la marque

Une fois votre domaine intégré, des informations initiales s’affichent dans la vue Présence de la marque en fonction des prompts qui ont été générés automatiquement lors de l’intégration. Une fois que vous avez personnalisé vos propres catégories, rubriques et invites, Adobe Brand Visibility déclenche automatiquement l&#39;analyse des Présences des marques sur les invites que vous avez fournies et les résultats seront disponibles dans 24 heures.

Accédez à **Présence des marques** et sélectionnez une marque pour laquelle vous souhaitez afficher la Présence des marques à l’aide de la liste déroulante Marque . Vous pouvez également consulter la visibilité de la marque au niveau de **Toutes les marques** avec cette expérience.

## Étape 4 : fournir des informations pour le transfert du journal CDN {#step-4}

Pour déverrouiller les informations sur le trafic et le Trafic de recommandation Agentic, enregistrez le transfert des journaux CDN afin que Adobe Brand Visibility puisse lire vos journaux d’accès.

### Transfert de journaux CDN

Vous pouvez ajouter des informations de transfert de journal CDN depuis **Brands Management** comme suit : ouvrez **Brands Management** et cliquez sur le libellé **CDN**.

![Gestion des marques – Transfert des journaux CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

>[!NOTE]
>Pour plus de détails concernant le transfert des journaux lors de l’utilisation d’un CDN géré par la clientèle (BYOCDN), consultez [Vue d’ensemble du transfert de journaux BYOCDN](/help/overview/log-forwarding/log-forwarding-overview.md).


## Étape 5 : explorer les tableaux de bord et prendre des mesures

Après avoir fourni des informations pour le transfert du journal de réseau CDN, vous pouvez accéder au tableau de bord de votre choix à partir de la section de navigation à gauche.

* Affichez la vue de la Visibilité des marques [&#128279;](/help/dashboards/brand-visibility-overview.md) affichez votre score de visibilité et suivez vos performances par rapport aux autres marques.
* explorer les tableaux de bord du trafic généré par l’IA [agentique](/help/dashboards/agentic-traffic.md) et du [trafic de recommandation](/help/dashboards/referral-traffic.md), si le transfert des journaux CDN a été configuré ;
* Utiliser les [opportunités](/help/dashboards/opportunities-overview.md) pour identifier les améliorations de contenu et techniques ;
* exporter des données et collaborer avec votre équipe ou inviter vos collègues à utiliser le produit.

Enfin, pour comprendre pleinement les fonctionnalités de Adobe Brand Visibility, vous devez explorer tous les [tableaux de bord](/help/dashboards/dashboards-overview.md) disponibles.

