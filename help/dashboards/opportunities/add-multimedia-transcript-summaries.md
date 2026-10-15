---
title: Ajouter des résumés de transcription multimédia
description: Découvrez comment Adobe Brand Visibility identifie les pages où des informations essentielles sont incorporées dans des vidéos ne contenant aucun texte lisible par l’IA et comment examiner et déployer des résumés de transcription générés par l’IA avec Optimize at Edge.
feature: Opportunities
autotag-review: '2026-07-15T16:47:13.112Z'
TQID: 'https://experienceleague.adobe.com/lsMTVS4cFaGnhZonULQE4MB31bMdkzxoKA62o4IBcz0'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 606e5a712a4f501d5ff2491574b595b70fc0e177
workflow-type: tm+mt
source-wordcount: '779'
ht-degree: 100%
---

# Ajouter des résumés de transcription multimédia

>[!NOTE]
>
> **Accès anticipé** : Ajouter des résumés de transcription multimédia est disponible en accès anticipé. La disponibilité, l’éligibilité et certaines parties du workflow peuvent changer au fur et à mesure que la fonctionnalité est développée. Pour toute question sur l’accès, contactez votre équipe Adobe en charge des comptes.

L’opportunité Ajouter des résumés de transcription multimédia identifie les pages où des informations importantes se trouvent dans des vidéos ou d’autres médias, sans transcriptions ni courts résumés textuels que les agents IA peuvent lire. Elle présente des **résumés de transcription générés par l’IA** fondés sur les médias et le contexte de la page environnante. Elle permet de récupérer des informations de marque clés qui auraient autrement été manquées en rendant le contenu multimédia compréhensible pour les agents IA.

Pour chaque URL affectée, vous pouvez vérifier le **Correctif de contenu** proposé, les détails de **Mise en œuvre** (par exemple, le sélecteur CSS cible et l’opération) et la **Justification**, puis procéder au déploiement avec [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md) pour que le trafic généré par l’IA agentique reçoive le HTML enrichi sans aucune modification requise du système de gestion de contenu (CMS).

## Comment cela résout le problème

Les correctifs sont appliqués à l’aide de [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md), qui :

- Diffuse un instantané HTML prégénéré aux agents d’IA.
- Enrichit la page avec le texte du résumé de la transcription dans le HTML qu’ils récupèrent (par exemple, près de la vidéo intégrée appropriée).
- Fonctionne au niveau de la couche CDN (aucune modification de CMS).
- Est uniquement accessible par l’IA : aucun impact sur les personnes ou les robots d’optimisation du moteur de recherche.
- Se déploie en quelques minutes et est **entièrement réversible** à partir de l’interface d’Adobe Brand Visibility.

## Fonctionnement

Adobe Brand Visibility identifie les pages à fort trafic où les médias incorporés ne contiennent aucun texte lisible par l’IA, en fonction de votre configuration et de la structure de la page. Les URL concernées apparaissent dans le tableau **URL avec suggestions** de l’onglet **Suggestions actuelles**, où vous pouvez développer une ligne pour examiner chaque **Correctif de contenu**, comment il sera appliqué et pourquoi il est recommandé.

Pour chaque page, vous disposez des options suivantes :

**Résumé multimédia** : résumés structurés dérivés du contenu vidéo.
**Aperçu** : comparaison de la page avant et après.

![URL avec suggestions dans Suggestions actuelles, ligne développée avec Correctif de contenu, les détails de Mise en œuvre et la Justification](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-expand.png)

Le tableau **URL avec suggestions** répertorie les pages où un texte de transcription ou de résumé aiderait à la découverte agentique. Les suggestions sont organisées dans **Suggestions actuelles**, **Suggestions corrigées** et **Suggestions ignorées**. Pour chaque URL, vous pouvez effectuer les opérations suivantes :

- **Développer la ligne** pour afficher le texte du **Correctif de contenu**, les détails de **Mise en œuvre** (y compris l’opération DOM prévue et le sélecteur CSS) et la **Justification** de la modification.
- **Afficher un aperçu** de la comparaison avant et après pour le trafic généré par l’IA agentique.
- **Marquer comme résolu** si vous avez traité l’opportunité en dehors d’Adobe Brand Visibility.
- **Ignorer** les suggestions qui ne sont pas pertinentes.

Vous pouvez modifier le texte de correctif de la ligne, le cas échéant (contrôle du crayon), puis utiliser les cases à cocher de la ligne pour sélectionner les éléments à déployer. Le pied de page indique le nombre de sélections et fournit les options **Marquer comme corrigé**, **Ignorer les suggestions** et **Déployer les optimisations**.

### Déploiement de l’optimisation

Lorsque vous êtes prêt à publier en périphérie, cliquez sur **Déployer les optimisations**. Une boîte de dialogue **Déployer sur Edge** répertorie les URL, les sélecteurs et les opérations que vous êtes sur le point d’exécuter. Vérifiez la liste, puis choisissez **Déployer** ou **Annuler**.

![Boîte de dialogue Déployer sur Edge pour les correctifs de contenu de résumé de transcription multimédia](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-deploy-dialog.png)

Après un déploiement réussi, **Déploiement terminé** confirme le nombre d’optimisations activées. Fermez la boîte de dialogue et ouvrez **Suggestions corrigées** pour vérifier le statut.

![Confirmation de déploiement terminé](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-deploy-confirm.png)

>[!NOTE]
>
> Le processus d’intégration à Optimize at Edge doit être terminé pour pouvoir déployer des optimisations. Si vous n’avez pas encore effectué l’intégration, cliquer sur **Déployer des optimisations** vous redirigera vers le processus d’intégration. Pour plus d’informations sur le fonctionnement d’Optimize at Edge, les fournisseurs de réseau CDN pris en charge et le processus d’intégration, consultez la page [Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md).

### Suggestions résolues et Afficher en direct

Dans **Suggestions corrigées**, les URL déployées affichent **Optimisé** dans la colonne de statut. Développez une ligne pour vérifier le **Correctif de contenu** actif, les détails de **Mise en œuvre** et la **Justification**. De plus, vous pouvez utiliser **Détails** pour les analyses ou **Afficher en direct** le cas échéant, pour confirmer ce que le trafic généré par l’IA agentique reçoit.

![Suggestions corrigées avec le statut Optimisé, Correctif de contenu développé et Restaurer](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-fixed.png)

Pour restaurer en bloc, sélectionnez les lignes optimisées à l’aide des cases à cocher, puis utilisez **Restaurer** dans l’en-tête.

![Suggestions corrigées avec des lignes sélectionnées avant la restauration](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-select-in-fixed.png)

## Restauration

Si vous changez d’avis, vous pouvez restaurer une optimisation déployée. Dans **Suggestions corrigées**, sélectionnez les lignes à rétablir, puis cliquez sur **Restaurer**.

La boîte de dialogue **Restaurer** répertorie les suggestions qui seront restaurées et avertit que les optimisations déployées seront supprimées du chemin actif pour le trafic généré par l’IA agentique. Confirmez, puis cliquez sur **Restaurer** ou **Annuler**.

![Boîte de dialogue Restaurer répertoriant les suggestions à rétablir](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-rollback-dialog.png)

Une fois l’opération terminée, un résumé **Restauration réussie** s’affiche ; fermez-le pour revenir au tableau de bord.

![Restauration terminée — Restauration réussie](/help/dashboards/opportunities/assets/add-multimedia-transcript-summaries-rollback-confirm.png)

## Tester l’opportunité avec la démo

Explorez le workflow Ajouter des résumés de transcription multimédia dans la [démonstration de Frescopa](https://play.bv.now/org/demo-org).
