---
title: Transfert de journaux - Cloudflare
description: Découvrez comment transférer les journaux CDN de Cloudflare vers le compartiment S3 d’Adobe pour la collecte de données du trafic généré par l’IA agentique dans Adobe Brand Visibility.
feature: Agentic Traffic
autotag-review: '2026-07-15T17:45:52.167Z'
TQID: 'https://experienceleague.adobe.com/6D7Xe-ysQOSsNMONyart2HaTfdyQR64l0r3AeFNsOpI'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 100%
---

# Transfert de journaux : Cloudflare {#log-forwarding-cloudflare}

Cette page explique comment transférer les journaux CDN de Cloudflare vers le compartiment S3 d’Adobe pour la collecte de données du trafic généré par l’IA agentique. Vous utiliserez la page de configuration du réseau CDN d’Adobe Brand Visibility pour l’intégration à Adobe Brand Visibility. Une fois le processus d’intégration terminé, suivez les étapes indiquées sur cette page pour configurer le transfert des journaux dans la console du tableau de bord Cloudflare.

## Étape 1 : intégration dans Adobe Brand Visibility {#step-1}

Sur la page Adobe Brand Visibility [https://abv.adobe.com/](https://abv.adobe.com/) :

1. Accédez à **Gestion des marques**.

1. Cliquez sur le libellé **CDN**.

   ![Gestion des marques — Transfert des journaux CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. Cliquez sur **Prise en main**.

   <!-- ![Onboard CDN button](/help/overview/assets/log-forwarding/common/onboard-cdn-button.png) -->

1. À côté de **Activer les informations sur le trafic généré par l’IA**, cliquez sur **Configurer**.

   ![Configurer](/help/overview/assets/log-forwarding/common/configure.png)

1. Sélectionnez **Cloudflare (BYOCDN)**.

   ![Sélectionner Cloudflare](/help/overview/assets/log-forwarding/cloudflare/cloudflare-select.png)

1. Cliquez sur **Intégration**.

   <!-- ![Onboard button](/help/overview/assets/log-forwarding/common/onboard-button.png)-->

## Étape 2 : créer une tâche Logpush dans Cloudflare {#step-2}

Dans le tableau de bord [Cloudflare](https://dash.cloudflare.com/login), procédez comme suit :

1. Accédez à la page **Logpush** au niveau du **Domaine (zone)**.
1. Sélectionnez **Créer une tâche Logpush**.
1. Dans **Sélectionner une destination**, choisissez **Amazon S3**.
1. Saisissez les informations de destination suivantes :

   - **Compartiment** - Nom du compartiment S3. Copiez la valeur de la page à partir de la page de configuration du CDN d’Adobe Brand Visibility.

     ![Nom du compartiment](/help/overview/assets/log-forwarding/common/bucket-name.png)

   - **Chemin** : emplacement du compartiment dans le conteneur de stockage. Copiez la valeur de la page à partir de la page de configuration du CDN d’Adobe Brand Visibility.

     ![Chemin Cloudflare](/help/overview/assets/log-forwarding/cloudflare/cloudflare-path.png)

   - **Organisez les journaux dans des sous-dossiers quotidiens** (recommandé).

     ![Sous-dossiers quotidiens](/help/overview/assets/log-forwarding/cloudflare/cloudflare-daily-subfolders.png)

   - **Région du compartiment** : copiez la valeur à partir de la page de configuration du CDN d’Adobe Brand Visibility.

     <!-- ![Region](/help/overview/assets/log-forwarding/cloudflare/cloudflare-region.png)-->

   - Si un chiffrement côté serveur n’est pas nécessaire, ne cochez pas cette case.

   Une fois les étapes ci-dessus terminées, sélectionnez **Continuer**.

1. Pour prouver la propriété, Cloudflare enverra un fichier à la destination que vous avez désignée. Pour trouver le jeton, cliquez sur le bouton **Ouvrir** dans l’onglet **Vue d’ensemble** du fichier de vérification de la propriété. Copiez le jeton de propriété à partir de la page de configuration du CDN d’Adobe Brand Visibility, puis collez-le dans le tableau de bord Cloudflare pour vérifier votre accès au compartiment. Saisissez le jeton de propriété et sélectionnez **Continuer**.

   <!--![Ownership token](/help/overview/assets/log-forwarding/cloudflare/cloudflare-ownership-token.png)-->

1. Sélectionnez le jeu de données **Requêtes HTTP** à envoyer au service de stockage.

1. Configurez votre tâche Logpush :

   - Saisissez le **nom de la tâche**.

   - Dans **Envoyer les champs suivants**, consultez les valeurs de la page de configuration d’Adobe Brand Visibility.

     ![Champs Logpush](/help/overview/assets/log-forwarding/cloudflare/cloudflare-logpush-fields.png)

   - **Format du journal** : JSON.

     <!--![JSON format](/help/overview/assets/log-forwarding/cloudflare/cloudflare-json-format.png)-->

1. Dans **Options avancées** :

   - Sélectionnez le format des champs d’horodatage dans vos journaux : `RFC3339`.

     ![Format de l’horodatage](/help/overview/assets/log-forwarding/cloudflare/cloudflare-timestamp-format.png)

   - Pour les taux d’échantillonnage, sélectionnez **Tous les journaux**.

     ![Taux d’échantillonnage](/help/overview/assets/log-forwarding/cloudflare/cloudflare-sampling-rate.png)

1. Sélectionnez **Envoyer** une fois la configuration de la tâche Logpush terminée.
