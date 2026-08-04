---
title: Tentative de citation
description: Découvrez comment les suggestions de tentative de citation vous aident à identifier les lacunes de la bibliothèque d’invites en recommandant des invites pour les pages que les systèmes d’IA citent déjà.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 2%

---


# Tentative de citation

Les suggestions de tentatives de citation vous aident à identifier les lacunes de votre bibliothèque d’invites en recommandant des invites pour les pages auxquelles les systèmes d’IA accèdent déjà en tant que sources de citation potentielles.

Au lieu de décider manuellement des invites à suivre, Adobe Brand Visibility analyse l&#39;activité de tentative de citation à partir du tableau de bord du trafic d&#39;agent afin d&#39;identifier les pages qui sont déjà pertinentes pour les systèmes d&#39;IA. Il génère ensuite des suggestions rapides basées sur le contenu de ces pages, ce qui vous permet d’étendre votre couverture rapide là où cela importe le plus.

## Fonctionnement des suggestions de Tentative de citation {#how-it-works}

Adobe Brand Visibility génère des suggestions de Tentative de citation à l’aide d’un workflow en quatre étapes.

### Identification des pages à signal élevé {#identify-high-signal-pages}

Adobe Brand Visibility analyse l’activité de tentative de citation afin d’identifier les pages auxquelles les systèmes d’IA accèdent de manière cohérente en tant que sources potentielles lors de la génération de réponses.

Plutôt que d’examiner l’activité à partir d’un seul moment, l’analyse se concentre sur des pages qui montrent une activité de citation cohérente au fil du temps, en s’assurant que les suggestions sont basées sur un engagement significatif de l’IA.

### Analyse du contenu des pages {#analyze-page-content}

Pour chaque page de qualification, Adobe Brand Visibility analyse le contenu de la page afin de comprendre :

* De quoi parle la page ?
* Type de contenu, tel qu’un produit, une ressource, une assistance ou une page hub.
* Motif principal de l’utilisateur auquel la page est conçue pour répondre.

Ces informations permettent de générer des invites qui reflètent précisément l’objectif et le contenu de la page.

### Vérifier la couverture d&#39;invite existante {#check-existing-coverage}

Avant de générer de nouvelles suggestions, Adobe Brand Visibility compare chaque page à votre bibliothèque d&#39;invites existante.

Si la page est déjà correctement représentée par une ou plusieurs invites configurées, aucune nouvelle suggestion n&#39;est générée. Les pages qui ne sont pas suffisamment couvertes sont identifiées comme des lacunes de couverture et deviennent candidates pour de nouvelles suggestions rapides.

### Générer des suggestions d’invite {#generate-prompt-suggestions}

Pour chaque lacune de couverture, Adobe Brand Visibility génère des invites basées sur le contenu de la page et l&#39;audience visée.

Les invites générées sont les suivantes :

* Fondé sur le contenu de la page.
* Vérifié pour la qualité et la pertinence.
* Cochée pour supprimer les invites en double ou trop similaires.
* Balisé avec la catégorie et le sujet ou la sous-catégorie appropriés.
* Accompagné d’une explication décrivant pourquoi l’invite a été recommandée.

## Consulter les suggestions de tentatives de citations {#review-suggestions}

Accédez à **Gestion des invites** > **Stratégie des invites** et sélectionnez le filtre **Tentative de citation**.

Les suggestions sont regroupées par lacune de couverture et comprennent :

* Un résumé expliquant pourquoi la recommandation a été générée.
* URL cible.
* Une ou plusieurs invites suggérées.
* Métadonnées de prise en charge, notamment :
  * Catégorie
  * Rubrique
  * Marché
  * Intention
  * Indicateur de marque
  * Raisonnement

Ce raisonnement permet d’expliquer pourquoi Adobe Brand Visibility a sélectionné l’URL cible pour la génération d’invites.

![File d’attente de stratégie d’invite filtrée par tentative de citation, montrant une carte d’écart de couverture avec une URL de ciblage et une colonne de raisonnement](/help/dashboards/assets/citation-attempt-suggestions.png)
