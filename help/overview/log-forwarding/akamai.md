---
title: Transfert de journaux - Akamai
description: Découvrez comment transférer les journaux CDN d’Akamai vers le compartiment S3 d’Adobe pour la collecte de données du trafic généré par l’IA agentique dans Adobe Brand Visibility.
feature: Agentic Traffic
autotag-review: '2026-07-15T17:40:31.728Z'
TQID: 'https://experienceleague.adobe.com/I-FHVzjiUvTwncGnfR2aAV2lOgtyltvac8aRN5LEQoE'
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
source-wordcount: '624'
ht-degree: 100%
---

# Transfert de journaux : Akamai {#log-forwarding-akamai}

Cette page explique comment transférer des journaux de CDN d’Akamai vers le compartiment S3 d’Adobe pour la collecte de données du trafic généré par l’IA agentique. Vous utiliserez la page de configuration du réseau CDN d’Adobe Brand Visibility pour l’intégration à Adobe Brand Visibility. Une fois le processus d’intégration terminé, suivez les étapes détaillées sur cette page pour configurer le transfert des journaux dans le panneau de configuration d’Akamai.

## Étape 1 : intégration dans Adobe Brand Visibility {#step-1}

Sur la page Adobe Brand Visibility [https://abv.adobe.com/](https://abv.adobe.com/) :

1. Accédez à **Gestion des marques**.

1. Cliquez sur le libellé **CDN**.

   ![Gestion des marques — Transfert des journaux CDN](/help/assets/brand-centric-experience/brands-management-cdn.png)

1. Cliquez sur **Prise en main**.

   <!--![Onboard CDN button](/help/overview/assets/log-forwarding/common/onboard-cdn-button.png)-->

1. À côté de **Activer les informations sur le trafic généré par l’IA**, cliquez sur **Configurer**.

   ![Configurer](/help/overview/assets/log-forwarding/common/configure.png)

1. Sélectionnez **Akamai (BYOCDN)**.

   ![Sélectionnez Akamai](/help/overview/assets/log-forwarding/akamai/akamai-select.png)

1. Cliquez sur **Intégration**.

   <!--![Onboard button](/help/overview/assets/log-forwarding/common/onboard-button.png)-->

## Étape 2 : créer un flux dans Akamai {#step-2}

Dans le panneau de configuration d’Akamai [https://control.akamai.com/](https://control.akamai.com/), suivez les étapes de la documentation officielle d’Akamai pour [créer un flux](https://techdocs.akamai.com/datastream2/docs/create-stream).

## Étape 3 : sélectionner les paramètres des données {#step-3}

Après avoir créé le flux, dans le panneau de configuration d’Akamai, cliquez sur **Suivant** pour poursuivre vers l’onglet **Jeux de données**. Suivez les étapes de la documentation officielle d’Akamai pour sélectionner les [paramètres des données](https://techdocs.akamai.com/datastream2/docs/choose-data-parameters). Les champs suivants issus de la configuration d’Adobe Brand Visibility seront nécessaires :

![Champs de configuration d’Adobe Brand Visibility](/help/overview/assets/log-forwarding/akamai/akamai-llmo-config-fields.png)

Le mapping doit être effectué comme suit :

* **Informations de journalisation**
reqTimeSec -> Heure de la requête
* **Données géographiques**
country -> Pays/Région géographique
* **Données d’échange des messages**
reqHost -> Hôte de la requête
reqPath -> Chemin de la requête
queryStr -> Chaîne de requête (facultatif)
reqMethod -> Méthode de requête
ua -> Agent utilisateur
statusCode -> Code d’état HTTP
rspContentType -> Type de contenu de la réponse
* **Données d’en-tête de requête**
referer -> Référent
* **Données de performances du réseau**
timeToFirstByte -> Time To First Byte

>[!NOTE]
>
>Le paramètre `queryStr`est facultatif. Vous pouvez l’omettre si la chaîne de requête contient des informations des informations personnelles identifiables (PII).

Les champs de jeux de données Akamai (y compris les identifiants) sont les suivants :

1100, # reqTimeSec -> Heure de la demande
2012, # country -> Pays/Région géographique
1011, # reqHost -> Hôte de la requête
1013, # reqPath -> Chemin de la requête
2009, # queryStr -> Chaîne de requête (facultatif)
1012, # reqMethod -> Méthode de requête
1017, # ua -> Agent utilisateur
1008, # statusCode -> Code d’état HTTP
1032, # referer -> Référent
1016, # rspContentType -> Type de contenu de la réponse
2025  # timeToFirstByte -> Time To First Byte

## Étape 4 : configurer la destination {#step-4}

Après avoir créé les flux de données et choisi les paramètres, vous devez configurer la destination. Pour configurer la destination, procédez comme suit :

1. Dans **Destination**, sélectionnez **S3**.
2. Dans **Nom**, entrez une description lisible et compréhensible pour la destination.
3. Dans **Compartiment**, copiez le **Nom du compartiment** à partir de la page de configuration d’Adobe Brand Visibility.

   ![Nom du compartiment](/help/overview/assets/log-forwarding/common/bucket-name.png)

4. Dans **Chemin du dossier**, copiez le **Chemin** à partir de la page de configuration d’Adobe Brand Visibility.

   ![Configuration du chemin](/help/overview/assets/log-forwarding/akamai/akamai-path-config.png)

5. Dans **Région**, copiez la **Région** à partir de la page de configuration d’Adobe Brand Visibility.

   <!--![Region](/help/overview/assets/log-forwarding/common/region.png)-->

6. Dans **Identifiant de clé d’accès** et **Clé d’accès secrète**, copiez les deux valeurs à partir de la page de configuration d’Adobe Brand Visibility.

   ![Clés d’accès](/help/overview/assets/log-forwarding/common/access-keys.png)

7. Cliquez sur **Valider et enregistrer** pour valider la connexion à la destination et enregistrer les détails que vous avez renseignés. Dans le cadre de ce processus de validation, le système utilise l’identifiant de clé d’accès et la clé d’accès secrète fournis pour créer un fichier de vérification dans votre dossier S3, avec un horodatage au format `Akamai_access_verification_[TimeStamp].txt` inclus dans le nom du fichier. Ce fichier n’est visible que si le processus de validation a réussi et que vous avez accès au compartiment et au dossier Amazon S3 vers lesquels vous tentez d’envoyer des fichiers journaux.

8. Dans le menu **Options de diffusion**, modifiez le champ **Nom de fichier** comme suit :

   a. Modifiez le **préfixe**. Copiez la valeur à partir de la page de configuration d’Adobe Brand Visibility, dans **Préfixe du fichier journal** :

   ```
   {%Y}-{%m}-{%d}T{%H}:{%M}:{%S}.000
   ```

   b. Modifiez le **suffixe**. Copiez la valeur à partir de la page de configuration d’Adobe Brand Visibility, dans **Suffixe du fichier journal**.

9. Modifiez la **Fréquence d’envoi**. Copiez la valeur à partir de la page de configuration d’Adobe Brand Visibility, dans **Intervalle de journalisation**.

   ![Intervalle de journalisation](/help/overview/assets/log-forwarding/akamai/akamai-log-interval.png)

10. Cliquez sur **Suivant** pour terminer le processus.

Avant la validation finale, la configuration doit ressembler à cet exemple :

![Validation de la configuration](/help/overview/assets/log-forwarding/akamai/akamai-validation.png)
