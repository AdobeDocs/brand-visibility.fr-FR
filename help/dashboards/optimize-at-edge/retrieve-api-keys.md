---
title: Récupérer vos clés API
description: Comment récupérer les clés API Edge Optimize des environnements de production et d’évaluation depuis Adobe Brand Visibility.
feature: Opportunities
autotag-review: '2026-07-15T18:05:12.505Z'
TQID: 'https://experienceleague.adobe.com/X3vIzxrlaqJ5Mx3K8rOpX2QqgGyxT6p8qfdLzTWC1gQ'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 5fccad27de627c8685a0cfe51de3ce78205ab8e2
workflow-type: tm+mt
source-wordcount: '332'
ht-degree: 100%
---

# Récupérer vos clés API

Avant de configurer votre CDN, récupérez les clés API Edge Optimize depuis l’interface d’utilisation d’Adobe Brand Visibility. Vous avez besoin d’une clé API de **production** pour le trafic en direct. Vous pouvez également récupérer une clé API de **préproduction** pour tester d’abord le routage sur un nom d’hôte de préproduction.

## Clé API de production

1. Accédez à **Gestion des marques** et cliquez sur le libellé **CDN**.

   ![Gestion des marques — Transfert des journaux CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

2. Repérez la section **Déployer les optimisations vers les agents IA**. Cliquez sur le bouton **Ajouter**.

   ![Déployer des optimisations vers les agents IA - En attente](/help/assets/optimize-at-edge/cs-fastly-enable-button.png)

3. Sélectionner **Activer** dans la boîte de dialogue de confirmation.

   ![Activez la boîte de dialogue de confirmation du moteur d’optimisation.](/help/assets/optimize-at-edge/byocdn-enable-optimization-engine-dialog.png)

4. Sélectionnez **Afficher les détails**. Dans la boîte de dialogue **Détails des optimisations de déploiement**, copiez la **clé API de production** (utilisez **Copier** à côté du champ).

   ![Clé API de production dans les détails des optimisations de déploiement](/help/assets/optimize-at-edge/byocdn-production-api-key-details.png)

   >[!NOTE]
   >La boîte de dialogue peut indiquer que l’installation n’est pas terminée. Ceci est normal tant que le routage n’a pas été vérifié ; vous pouvez toujours copier la clé API afin que votre équipe informatique ou CDN puisse terminer la configuration.

De plus, si vous avez besoin d’aide pour les étapes ci-dessus, contactez votre équipe de équipe Adobe en charge des comptes ou `abv-at-edge@adobe.com`.

## Clé API d’évaluation (facultative)

Pour valider le routage dans un environnement inférieur avant d’activer le routage en production, vous pouvez configurer un nom d’hôte de préproduction.

**Conditions requises**

* Le nom d’hôte de préproduction doit être sur le **même domaine enregistrable** que la production (par exemple, `https://staging.example.com` lorsque la production est `https://www.example.com`).
* **Un seul** domaine de préproduction par site. Une fois enregistré, vous devez contacter Adobe pour toute modification.

**Étapes**

1. Accédez à **Gestion des marques** et cliquez sur le libellé **CDN**.
2. Sous **Déployer les optimisations sur les agents d’IA**, sélectionnez **Ajouter un domaine de préproduction** (ou **Domaine de préproduction** si un domaine de préproduction est déjà configuré).
3. Saisissez l’URL complète de l’environnement de test, y compris `https://` et sélectionnez **Définir le domaine**.
4. Copiez la clé API de **préproduction** depuis la boîte de dialogue de confirmation.

   ![Clé API du domaine de préproduction](/help/assets/optimize-at-edge/byocdn-staging-domain-api-key.png)

Déployez les mêmes règles de routage sur votre environnement de préproduction à l’aide de la clé API de préproduction.

Si vous avez besoin d’aide, contactez `abv-at-edge@adobe.com`.

## Étapes suivantes

Après avoir récupéré vos clés API, revenez à votre [guide de configuration du réseau CDN](/help/dashboards/optimize-at-edge/overview.md#cdn-configuration-guides) pour configurer le routage.
