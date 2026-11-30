---
title: Vues personnalisées
description: Découvrez comment utiliser les vues personnalisées dans Adobe Brand Visibility pour créer des tableaux de bord personnalisés avec les mesures, visualisations et filtres importants pour votre marque.
source-git-commit: a5dc58108ea63070d65876a4e3499c673ac0e69a
workflow-type: tm+mt
source-wordcount: '1330'
ht-degree: 6%
---

# Vues personnalisées {#custom-views}

Les vues personnalisées dans Adobe Brand Visibility vous permettent de créer des tableaux de bord personnalisés qui rassemblent les mesures et les visualisations pertinentes pour votre marque. Vous pouvez utiliser des vues préconfigurées comme point de départ ou créer vos propres vues en sélectionnant des mesures, des types de visualisation, des dimensions et des filtres.

Utilisez les vues personnalisées pour :

* Créez des tableaux de bord adaptés à vos besoins de création de rapports et d’analyse.
* Regroupez les mesures de différentes zones de Adobe Brand Visibility dans une vue unique.
* Personnalisez la visualisation des données de performances.
* Appliquez des filtres pour cibler votre analyse.
* Annotez des événements importants, tels que des lancements de campagne ou des modifications de produit sur des graphiques de série temporelle.
* Enregistrez les vues fréquemment utilisées en tant que favoris.
* Vues d’import et d’export.

## Accès aux vues personnalisées {#access}

1. Connectez-vous à Adobe Brand Visibility.
1. Accédez à **Vues personnalisées**.
1. Sélectionnez la marque et le site que vous souhaitez analyser.

La page Vues personnalisées permet d&#39;accéder aux vues préconfigurées et aux vues que vous créez.

![Page Vues personnalisées affichant les onglets Tous et Favoris, le champ Vues de recherche et la liste des vues préconfigurées](/help/dashboards/assets/custom-views-list.png)

### Parcourir les vues disponibles {#browse}

Utilisez les onglets suivants pour parcourir vos vues :

* **Tous :** affiche toutes les vues disponibles.
* **Favoris :** affiche les vues que vous avez marquées comme favorites.

Utilisez **Vues de recherche** pour trouver une vue spécifique.

La liste des vues affiche les informations suivantes :

| Colonne | Description |
|---|---|
| Nom | Nom et description de la vue. |
| Création par | Utilisateur ou système ayant créé la vue. |
| Modification par | Dernier utilisateur à avoir modifié la vue. |
| Visibilité | Paramètre de visibilité associé à la vue. |
| Dernière mise à jour | Date et heure de la dernière mise à jour de la vue. |

## Vues préconfigurées {#preconfigured-views}

Adobe Brand Visibility fournit un ensemble de vues préconfigurées pour vous aider à commencer sans créer un tableau de bord à partir de zéro.

| Afficher | Description |
|---|---|
| Présentation | Fournit une vue consolidée de la visibilité des marques, du trafic d’agents, du trafic de recommandation, du sentiment et des performances concurrentielles. |
| Présence de la marque | Découvrez où, à quelle fréquence et dans quels sujets votre marque est mentionnée dans les réponses générées par l’IA. |
| Trafic généré par l’IA agentique | Surveillez les interactions des agents AI et les modèles de trafic automatisés. |
| Trafic de recommandation | Analysez les sources de trafic de recommandation, les modèles de référence et les mesures de conversion. |
| Opportunités | Examiner les opportunités existantes, les problèmes identifiés et les chiffres prévisionnels du trafic. |
| Analyse des sentiments des utilisateurs et utilisatrices | Analysez les pourcentages de sentiment, mentionnez la distribution, les tendances et les comparaisons de marques. |
| Performances des concurrents | Comparez la part de voix, la visibilité, la position et les mentions entre les marques. |

Sélectionnez une vue préconfigurée pour explorer ses mesures et visualisations. Vous pouvez également dupliquer un aperçu préconfiguré et personnaliser la copie pour répondre à vos besoins de création de rapports.

## Création d’une vue personnalisée {#create-view}

Vous pouvez créer entièrement une vue personnalisée et ajouter des widgets pour créer votre tableau de bord.

Pour créer une vue personnalisée :

1. Accédez à **Vues personnalisées**.
1. Sélectionnez **Créer une vue**.
1. Saisissez le nom de la vue.
1. Saisissez une description.
1. Sélectionnez **Créer**.

![Boîte de dialogue Créer une vue avec les champs Nom et Description](/help/dashboards/assets/custom-views-create-view.png)

La vue nouvellement créée s’ouvre avec un tableau de bord vide. Sélectionnez **Ajouter un widget** pour ajouter votre première visualisation.

![Affichage personnalisé vide avec les boutons Exporter, Modifier, Annotations et Ajouter un widget](/help/dashboards/assets/custom-views-empty-view.png)

## Ajout et configuration de widgets {#widgets}

Les widgets sont les composants individuels d’une vue personnalisée. Chaque widget affiche les données en fonction des mesures, du type de visualisation, des dimensions de regroupement et des filtres sélectionnés.

Pour ajouter un widget :

1. Ouvrez une vue personnalisée.
1. Sélectionnez **Ajouter un widget**.
1. Saisissez un titre de widget.
1. Sélectionnez les mesures à visualiser.
1. Sélectionnez un type de visualisation.
1. Configurez d’autres paramètres de visualisation, dimensions de regroupement et filtres, le cas échéant.
1. Vérifiez l’aperçu.
1. Sélectionnez **Enregistrer le widget**.

![Créer une boîte de dialogue de widget avec le sélecteur de mesure ouvert](/help/dashboards/assets/custom-views-widget-metric-selector.png)

### Sélectionner des mesures {#select-metrics}

Utilisez le sélecteur **Mesure** pour parcourir et sélectionner les mesures à inclure dans un widget. Les mesures sont organisées par catégorie. Utilisez **Rechercher une mesure** pour trouver une mesure spécifique.

Par exemple, les mesures de Présence des marques incluent :

* Part de voix
* Brand Visibility
* Visibilité source
* Prompts mentionnant la marque
* Prompts citant la marque
* Nombre de prompts

### Sélectionner un type de visualisation {#select-visualization}

Utilisez le sélecteur **Visualisation** pour choisir l’affichage des mesures sélectionnées. Les types de visualisation disponibles sont les suivants :

| Visualisation | Description |
|---|---|
| KPI | Afficher les valeurs des mesures clés. |
| Ligne | Visualisez les modifications apportées aux mesures au fil du temps. |
| Barre verticale | Comparez les valeurs en utilisant des barres verticales. |
| Barre horizontale | Comparez les valeurs à l’aide de barres horizontales. |
| Anneau | Visualisez la distribution des valeurs. |
| Tableau | Affichez les données sous la forme d’un tableau. |

Selon la visualisation sélectionnée, d’autres options de configuration peuvent être disponibles :

* **Thème de couleur :** personnalisez les couleurs utilisées dans la visualisation.
* **Série de piles :** affichage de la série de données sous forme de barres empilées dans les visualisations prises en charge.

### Données du groupe {#group-data}

Utilisez le sélecteur **Regrouper par** pour ventiler les mesures sélectionnées en fonction des dimensions disponibles. Les dimensions de regroupement disponibles dépendent de la mesure sélectionnée.

Par exemple, lorsque vous visualisez la Part de voix, vous pouvez regrouper les données par concurrent pour comparer la part de voix entre les marques concurrentes.

### Application de filtres de widget {#widget-filters}

Sélectionnez **Ajouter un filtre** dans le créateur de widgets pour affiner les données affichées dans le widget.

Les filtres disponibles dépendent des mesures et de la configuration du widget sélectionnées.

## Filtrer une vue personnalisée {#filter-view}

Utilisez les filtres en haut d’une vue personnalisée pour affiner votre analyse.

| Filtrer | Description |
|---|---|
| Marque | Sélectionnez la marque que vous souhaitez analyser. |
| Site | Sélectionnez le site web que vous souhaitez analyser. |
| Plateforme | Sélectionnez la plateforme d’IA. |
| Période | Sélectionnez la période de création de rapports. |

Sélectionnez **Ajouter un filtre** pour appliquer des filtres supplémentaires pris en charge par les widgets dans l’affichage.

>[!NOTE]
>
>La disponibilité de filtres supplémentaires dépend des widgets dynamiques inclus dans l’affichage. Si aucun des widgets actuels ne prend en charge les filtres supplémentaires, l’option Ajouter un filtre n’est pas disponible.

## Ajouter des annotations {#annotations}

Les annotations vous permettent de marquer des dates importantes sur les graphiques de série temporelle dans une vue personnalisée. Par exemple, vous pouvez ajouter des annotations pour les lancements de campagne ou les modifications de produit afin de passer en revue les tendances de performances avec ces événements.

Pour ajouter une annotation :

1. Ouvrez une vue personnalisée.
1. Sélectionnez **Annotations**.
1. Sélectionnez la date de l’événement.
1. Saisissez un libellé.
1. Vous pouvez aussi saisir une description.
1. Sous **S&#39;applique à**, sélectionnez l&#39;une des options suivantes :
   * **Toutes les marques :** Appliquez l’annotation à toutes les marques.
   * **Marques spécifiques :** Appliquez l’annotation à des marques sélectionnées.
1. Sélectionnez **Ajouter**.
1. Sélectionnez **Terminé**.

Les annotations fournissent un contexte supplémentaire lors de l’interprétation des modifications dans les graphiques de série temporelle.

## Gestion des vues personnalisées {#manage}

Dans la liste Vues personnalisées , sélectionnez les points de suspension (...) à côté d’une vue pour accéder à ses actions disponibles.

| Action | Description |
|---|---|
| Afficher | Ouvrez la vue pour explorer ses mesures et visualisations. |
| Modifier | Modifiez la vue. |
| Doublon | Créez une copie de la vue. |
| Exporter | Exportez la vue. |
| Supprimer | Supprimez la vue, le cas échéant. |

>[!NOTE]
>
>Les actions disponibles peuvent varier en fonction de la vue. Impossible de supprimer les vues créées par le système.

### Modification d’une vue personnalisée {#edit}

Ouvrez une vue personnalisée et sélectionnez **Modifier la vue** pour modifier la vue. Vous pouvez également accéder à l’action Modifier à partir de la liste Vues personnalisées .

### Dupliquer une vue {#duplicate}

Pour créer une copie d&#39;une vue existante :

1. Accédez à **Vues personnalisées**.
1. Recherchez la vue à dupliquer.
1. Sélectionnez les points de suspension (...) à côté de la vue.
1. Sélectionnez **Dupliquer**.

Utilisez la vue dupliquée comme point de départ pour votre propre tableau de bord.

### Ajout d’une vue aux favoris {#favorites}

Sélectionnez l’icône en forme d’étoile en regard d’une vue pour la marquer comme favori. Vous pouvez marquer un affichage comme favori dans la liste des affichages personnalisés ou à partir de l&#39;affichage.

Pour accéder à vos vues préférées, accédez à l’onglet **Favoris**. Sélectionnez à nouveau l’icône en forme d’étoile pour supprimer une vue de vos favoris.

## Vues d’import et d’export {#import-export}

Les vues personnalisées prennent en charge l&#39;importation et l&#39;exportation de vues.Pour importer une vue, accédez à **Vues personnalisées** et sélectionnez **Importer**.

Pour exporter une vue, utilisez l&#39;une des options suivantes :

* Sélectionnez les points de suspension (...) en regard d&#39;une vue dans la liste Vues personnalisées et sélectionnez **Exporter**.
* Ouvrez une vue et sélectionnez **Exporter**.

## Vues personnalisées en action {#in-action}

### Comparer la part de voix entre les concurrents {#compare-share-of-voice}

Créez un widget pour comparer la part de voix entre les marques concurrentes.

Configurez le widget comme suit :

| Configuration | Sélection |
|---|---|
| Titre du widget | Part de voix par concurrent |
| Mesure | Part de voix |
| Visualisation | Barre verticale |
| Regrouper par | Concurrent |

Vérifiez la visualisation dans la section Aperçu et sélectionnez **Enregistrer le widget** pour l’ajouter à votre vue personnalisée.

![Créez une boîte de dialogue de widget configurée pour afficher la Part de voix par concurrent sous la forme d’un graphique à barres vertical](/help/dashboards/assets/custom-views-widget-share-of-voice.png)

![Affichage personnalisé affichant le widget Part de voix par concurrent](/help/dashboards/assets/custom-views-share-of-voice-widget-added.png)
