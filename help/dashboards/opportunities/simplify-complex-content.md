---
title: Simplifier les contenus complexes
description: Découvrez comment Adobe Brand Visibility identifie les pages à trafic élevé avec une copie dense difficile à interpréter pour les agents IA, et comment vérifier et déployer du texte simplifié avec Optimize at Edge.
feature: Opportunities
autotag-review: '2026-07-15T18:04:55.581Z'
TQID: 'https://experienceleague.adobe.com/uMK9qeAGMNrtvR0TYbeg8SIOKlwKf4L5NIE9ZgsJaUw'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
subfeature_v2:
  - id: bbfc1b77-44c5-4fe8-b65f-ec160fe0d021
    internal-label: Content optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '789'
ht-degree: 100%
---

# Simplifier les contenus complexes

L’opportunité Simplifier le contenu complexe identifie les pages à trafic élevé où le texte dense ou complexe rend plus difficile, pour les agents IA, l’interprétation des informations clés. Elle introduit des versions plus claires et plus faciles à analyser de la copie existante tout en préservant la signification d’origine. Cela permet aux agents d’analyser, de résumer et d’extraire des informations importantes de manière plus fiable.

Pour chaque URL affectée, vous pouvez examiner les suggestions **Texte amélioré**, les comparer avec **Aperçu**, puis les déployer avec [Optimize et Edge](/help/dashboards/optimize-at-edge/overview.md) afin que le trafic généré par l’IA agentique reçoive du HTML plus clair sans aucune modification requise du système de gestion de contenu (CMS).

## Comment cela résout le problème

Les correctifs sont appliqués à l’aide de [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md), qui :

- Diffuse un instantané HTML prégénéré aux agents d’IA.
- Met à jour la page visible par l’agent afin que les passages complexes soient remplacés ou augmentés avec **Texte amélioré** aligné sur la page active.
- Fonctionne au niveau de la couche CDN (aucune modification de CMS).
- Est uniquement accessible par l’IA : aucun impact sur les personnes ou les robots d’optimisation du moteur de recherche.
- Se déploie en quelques minutes et est **entièrement réversible** à partir de l’interface d’Adobe Brand Visibility.

## Fonctionnement

Adobe Brand Visibility identifie les pages qui reçoivent du trafic généré par l’IA agentique élevé et où le contenu a un score inférieur aux seuils de lisibilité, puis suggère des réécritures de la copie. Pour chaque page, vous disposez des options suivantes :

**Texte amélioré** : contenu simplifié, fondé sur ce qui se trouve déjà sur la page.
**Aperçu** : comparaison avant et après pour le trafic généré par l’IA agentique.

Les URL concernées apparaissent dans le tableau **URL avec suggestions** de l’onglet **Suggestions actuelles**, où vous pouvez développer une ligne pour examiner chaque recommandation.

![URL avec suggestions dans Suggestions actuelles, ligne développée avec Texte amélioré et Aperçu](/help/dashboards/opportunities/assets/simplify-complex-content-expand.png)

Le tableau **URL avec suggestions** répertorie les pages où du contenu simplifié aiderait à la compréhension agentique. Les suggestions sont organisées dans **Suggestions actuelles**, **Suggestions corrigées** et **Suggestions ignorées**. Pour chaque URL, vous pouvez effectuer les opérations suivantes :

- **Développer la ligne** pour afficher les suggestions de **Texte amélioré** pour cette page.
- **Afficher un aperçu** de la comparaison avant et après pour le trafic généré par l’IA agentique.
- **Marquer comme résolu** si vous avez traité l’opportunité en dehors d’Adobe Brand Visibility.
- **Ignorer** les suggestions qui ne sont pas pertinentes.

Les **vues** incluent **Suggestions actuelles**, **Suggestions corrigées** (statut **Optimisé** lorsqu’elles sont déployées) et **Suggestions ignorées**. Vous pouvez vérifier le déploiement en direct à l’aide de **Afficher en direct** dans **Suggestions corrigées** et restaurer à tout moment.

Sélectionnez les URL ou les éléments de ligne avec **Texte amélioré** à envoyer à l’aide des cases à cocher, puis utilisez **Marquer comme corrigé**, **Ignorer les suggestions** ou **Déployer les optimisations** dans l’en-tête **Plan d’opportunités**. L’interface utilisateur de démonstration affiche également un nombre de sélections et les actions associées à la liste.

![Plan d’opportunités, Suggestions actuelles, ligne développée et Déployer les optimisations dans l’en-tête du plan](/help/dashboards/opportunities/assets/simplify-complex-content-select.png)

### Déploiement de l’optimisation

Lorsque vous êtes en mesure de publier en périphérie, cliquez sur **Déployer les optimisations**. Une boîte de dialogue **Déployer sur Edge** répertorie les URL sélectionnées et les détails d’optimisation. Vérifiez la liste, puis choisissez **Déployer** ou **Annuler**.

![Boîte de dialogue Déployer sur Edge](/help/dashboards/opportunities/assets/simplify-complex-content-deploy-dialog.png)

Après un déploiement réussi, **Déploiement terminé** confirme le nombre d’optimisations activées et note que les agents d’IA peuvent prendre du temps pour indexer la mise à jour. Fermez la boîte de dialogue et ouvrez **Suggestions résolues** pour vérifier le statut.

![Confirmation de déploiement terminé](/help/dashboards/opportunities/assets/simplify-complex-content-deploy-confirm.png)

>[!NOTE]
>
>Le processus d’intégration à Optimize at Edge doit être terminé pour pouvoir déployer des optimisations. Si vous n’avez pas encore effectué l’intégration, cliquer sur **Déployer des optimisations** vous redirigera vers le processus d’intégration. Pour plus d’informations sur le fonctionnement d’Optimize at Edge, les fournisseurs de réseau CDN pris en charge et le processus d’intégration, consultez la page [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md).

### Suggestions résolues et Afficher en direct

Dans **Suggestions corrigées**, les URL déployées affichent **Optimisé** dans la colonne de statut. Développez une ligne pour passer en revue le **Texte amélioré** déployé et les instructions.

![Onglet Suggestions corrigées avec le statut Optimisé, copie simplifiée développée, Afficher en direct et Détails](/help/dashboards/opportunities/assets/simplify-complex-content-fixed.png)

Cliquez sur **Afficher en direct** sur la ligne pour ouvrir une vue en lecture seule du **contenu actuel de la page** diffusé à des fins de vérification (y compris les passages simplifiés, le cas échéant). Utilisez **Détails** pour les analyses.

![Afficher en direct — Contenu actuel de la page, y compris le texte simplifié pour les agents](/help/dashboards/opportunities/assets/simplify-complex-content-view-live.png)

Lorsque vous devez annuler des modifications de périphérie en bloc, sélectionnez les lignes optimisées à l’aide des cases à cocher, puis utilisez **Restaurer** dans l’en-tête.

![Suggestions corrigées avec la ligne déployée développée, le statut Optimisé et l’option Restaurer dans l’en-tête](/help/dashboards/opportunities/assets/simplify-complex-content-rollback.png)

## Restauration

Si vous changez d’avis, vous pouvez annuler toute optimisation déployée. Dans la vue **Suggestions résolues**, sélectionnez les lignes optimisées à rétablir, puis cliquez sur **Restaurer** dans l’en-tête.

La boîte de dialogue **Restaurer** répertorie les suggestions qui seront restaurées, avec un court avertissement indiquant que les optimisations déployées seront rétablies. Confirmez la liste, puis cliquez sur **Restaurer** ou **Annuler**.

![Boîte de dialogue Restaurer répertoriant les suggestions à rétablir](/help/dashboards/opportunities/assets/simplify-complex-content-rollback-dialog.png)

Une fois l’opération terminée, un résumé **Restauration réussie** s’affiche ; fermez-le pour revenir au tableau de bord.

![Restauration terminée — Restauration réussie](/help/dashboards/opportunities/assets/simplify-complex-content-rollback-confirm.png)

## Tester l’opportunité avec la démo

Explorez le workflow Simplifier le contenu complexe dans la [démonstration de Frescopa](https://play.bv.now/org/demo-org).
