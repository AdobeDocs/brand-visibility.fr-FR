---
title: Tentative de citation
description: Découvrez comment les suggestions de tentative de citation vous aident à identifier les lacunes de la bibliothèque de prompts en recommandant des prompts pour les pages que les systèmes d’IA citent déjà.
source-git-commit: ec95f76ba93fe891f748a03772e2bda206c3fd6a
workflow-type: tm+mt
source-wordcount: '433'
ht-degree: 100%
---

# Tentative de citation

Les suggestions de tentative de citation vous aident à identifier les lacunes de votre bibliothèque de prompts en recommandant des prompts pour les pages auxquelles les systèmes d’IA accèdent déjà en tant que sources de citation potentielles.

Au lieu de décider manuellement des prompts à suivre, Adobe Brand Visibility analyse l’activité de tentative de citation à partir du tableau de bord du trafic généré par l’IA agentique afin d’identifier les pages qui sont déjà pertinentes pour les systèmes d’IA. Il génère ensuite des suggestions rapides basées sur le contenu de ces pages, ce qui vous permet d’étendre votre couverture rapide là où cela importe le plus.

## Fonctionnement des suggestions de tentative de citation {#how-it-works}

Adobe Brand Visibility génère des suggestions de tentative de citation à l’aide d’un workflow en quatre étapes.

### Identifier les pages à signal élevé {#identify-high-signal-pages}

Adobe Brand Visibility analyse l’activité de tentative de citation afin d’identifier les pages auxquelles les systèmes d’IA accèdent de manière cohérente en tant que sources potentielles lors de la génération de réponses.

Plutôt que d’examiner l’activité à un instant donné, l’analyse se concentre sur des pages qui montrent une activité de citation cohérente au fil du temps, en s’assurant que les suggestions sont basées sur un engagement significatif de l’IA.

### Analyser le contenu de la page {#analyze-page-content}

Pour chaque page de qualification, Adobe Brand Visibility analyse le contenu de la page afin de comprendre :

* le thème de la page ;
* le type de contenu, tel qu’un produit, une ressource, une assistance ou une page hub ;
* l’intention principale de l’utilisateur ou utilisatrice à laquelle la page est conçue pour répondre.

Ces informations permettent de générer des prompts qui reflètent précisément l’objectif et le contenu de la page.

### Vérifier la couverture de prompts existante {#check-existing-coverage}

Avant de générer de nouvelles suggestions, Adobe Brand Visibility compare chaque page à votre bibliothèque de prompts existante.

Si la page est déjà correctement représentée par un ou plusieurs prompts configurés, aucune nouvelle suggestion n’est générée. Les pages qui ne sont pas suffisamment couvertes sont identifiées comme des lacunes de couverture et deviennent des candidates pour de nouvelles suggestions rapides.

### Générer des suggestions de prompt {#generate-prompt-suggestions}

Pour chaque lacune de couverture, Adobe Brand Visibility génère des prompts basés sur le contenu de la page et l’audience visée.

Les prompts générés sont :

* fondés sur le contenu de la page ;
* examinés pour vérifier la qualité et la pertinence ;
* vérifiés pour supprimer les prompts en double ou trop similaires ;
* balisés avec la catégorie et la rubrique ou la sous-catégorie appropriées ;
* accompagnés d’une explication décrivant pourquoi le prompt a été recommandé.

## Consulter les suggestions de tentatives de citation {#review-suggestions}

Accédez à **Gestion des prompts** > **Stratégie des prompts** et sélectionnez le filtre **Tentative de citation**.

Les suggestions sont regroupées par lacune de couverture et comprennent :

* un résumé expliquant pourquoi la recommandation a été générée ;
* l’URL cible ;
* un ou plusieurs prompts suggérés ;
* les métadonnées associées, notamment :
  * Catégorie
  * Rubrique
  * Marché
  * Intention
  * Indicateur de marque
  * Raisonnement

Ce raisonnement permet d’expliquer pourquoi Adobe Brand Visibility a sélectionné l’URL cible pour la génération de prompts.

![File d’attente de stratégie de prompts filtrée par tentative de citation, montrant une carte d’écart de couverture avec une URL de ciblage et une colonne de raisonnement](/help/dashboards/assets/citation-attempt-suggestions.png)
