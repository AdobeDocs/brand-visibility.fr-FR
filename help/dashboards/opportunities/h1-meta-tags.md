---
title: Balises H1 et Meta
description: Découvrez comment Adobe Brand Visibility identifie les pages qui offrent le plus d’espace pour améliorer leur H1, leur titre et leur méta-description, et vous aide à examiner et déployer les réécritures suggérées.
feature: Opportunities
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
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
source-git-commit: 51e3a72230d690ae84e92512f4d4272d2ead5d6c
workflow-type: tm+mt
source-wordcount: '1630'
ht-degree: 0%
---

# Balises H1 et Meta

Votre en-tête H1, votre titre de page et votre méta-description font partie des premières choses que les moteurs de recherche lisent pour comprendre ce qu&#39;est une page. Des balises claires et bien ciblées aident vos pages à se classer pour les recherches qui comptent et à gagner plus de clics à partir des résultats de recherche. Les classements peuvent également être importants pour les réponses de l’IA : pour certaines invites, les moteurs de réponses de l’IA exécutent leurs propres recherches web pour trouver les sources, de sorte que les pages qui se classent bien lors de ces recherches sont plus faciles à trouver. Lorsque ces balises sont manquantes ou trop longues et vagues, même les pages les plus importantes peuvent être ignorées. Les balises H1 et Meta identifient les pages qui présentent le plus de possibilités d’amélioration et suggèrent des réécritures pour les balises. Il prend en charge à la fois le SEO (classement dans la recherche traditionnelle) et le GEO (optimisation générative des moteurs : être découvert par les moteurs de réponses de l’IA lorsqu’ils recherchent sur le web).

>[!NOTE]
>
>Cette opportunité est actuellement en version bêta. Dans Adobe Brand Visibility, il apparaît sous la forme **[Beta] Optimiser H1 et les balises de métadonnées**.

## Conditions requises pour l’utilisation des balises H1 et Meta

Les balises H1 et Meta sont actuellement disponibles pour les clients qui répondent à **l&#39;une et l&#39;autre** des exigences suivantes :

- **Taille du site web :** Votre site web comporte moins de 10 000 pages.
- **Type d&#39;entreprise :** Votre entreprise n&#39;est pas une entreprise de commerce électronique.

## Les pages qui sont la cible principale

Adobe Brand Visibility classe les pages de votre site par intention de recherche : conversion, commercial (comparaison et évaluation) et informationnel. Les balises H1 et Meta couvrent les trois et adaptent chaque réécriture à l’intention de la page. Les pages de navigation et les types de page exclus (tels que les pages utilitaires) ne sont pas inclus.

## Comment les pages sont-elles sélectionnées pour l’optimisation ?

1. **Associez chaque page à un cluster de mots-clés.** Adobe Brand Visibility regroupe vos pages en clusters de rubriques en fonction des recherches qu’elles proposent, à l’aide des données de recherche de Semrush. Le cluster fournit le mot-clé principal de la page. Les noms de marque (les vôtres ou ceux de vos concurrents) sont exclus. Une page qui n’appartient pas à un cluster approprié est ignorée plutôt qu’un mot-clé conjecturé lui est attribué.
2. **Choisissez la meilleure page par mot-clé.** Lorsque plusieurs de vos pages ciblent le même cluster, seul le candidat le plus puissant est optimisé, de sorte que vos propres pages ne se font pas concurrence pour la même recherche.
3. **Vérifiez le classement actuel.** Adobe Brand Visibility examine les pages qui se classent entre les positions 4 et 100 pour leur mot-clé, ainsi que les pages qui ne le sont pas encore. Les pages des positions 4 à 20 sont prioritaires, car de petites améliorations peuvent y déplacer une page sur la première page de résultats ou plus haut. Les pages qui ne sont pas encore classées sont incluses en priorité inférieure. Les pages qui se trouvent déjà dans les 3 premiers rangs sont laissées seules.
4. **Vérifiez que la page peut être indexée.** Avant qu’une suggestion ne soit générée, Adobe Brand Visibility confirme le chargement de la page, qu’elle n’est pas marquée comme noindex, qu’elle n’est pas bloquée par robots.txt et qu’elle n’est pas redirigée vers un autre site. Une réécriture ne peut pas aider une page que les moteurs de recherche et les moteurs de réponses de l’IA ne peuvent pas voir.
5. **Hiérarchiser par opportunité.** Les pages sont classées par volume de recherche multiplié par l’écart entre le taux de clic publicitaire que la page pourrait gagner à un meilleur emplacement et le taux qu’elle gagne aujourd’hui. Vos plus grandes opportunités apparaissent en premier.

## Éléments vérifiés une fois qu’une page est sélectionnée en vue de l’optimisation

Pour chaque page sélectionnée, Adobe Brand Visibility examine le H1, le titre et la méta-description par rapport à ces cibles :

| Balise | Longueur idéale | Longueur maximale |
|---|---|---|
| Titre | 40 à 60 caractères | 75 caractères |
| Description du Meta | 140 à 160 caractères | 175 caractères |
| H1 | 70 caractères ou moins | 75 caractères |

Les problèmes qu’il signale sont les suivants :

- **Manquant :** la page n&#39;a pas de H1, de titre ou de méta-description.
- **Longueur idéale trop longue ou supérieure :** la balise est plus longue que la longueur maximale ou plus longue que la plage idéale.
- **Trop court :** le titre comporte moins de 40 caractères ou la méta-description comporte moins de 140 caractères.
- **Mot-clé principal manquant :** la balise n&#39;inclut pas le mot-clé pour lequel la page est censée être classée.
- **H1s multiples :** la page comporte plusieurs en-têtes H1.

Lorsqu’une balise ne pose aucun problème, mais que la réécriture constitue toujours une amélioration évidente, la suggestion est étiquetée comme optimisation du contenu.

## Ce qui façonne chaque suggestion

- **Mot-clé du Principal :** le H1 et le titre incluent le mot-clé principal de la page, formulé de manière naturelle plutôt que forcée. Les mots-clés associés du même cluster peuvent apparaître dans la méta-description.
- **Contenu de la page :** suggestions restent ancrées dans ce que la page dit réellement. Les revendications, produits ou offres qui ne figurent pas sur la page ne sont pas ajoutés.
- **Recommandations de marque :** lorsque des recommandations de marque ont été fournies, elles sont prises en compte dans la réécriture afin que les suggestions restent dans la marque. Le format de titre existant (par exemple, un nom de marque après un séparateur) est conservé.
- **Intention de recherche : les pages de conversion** obtiennent un cadre commercial qui encourage l’action, tandis que les pages d’information restent informatives.
- **Type de page :** La longueur H1 est adaptée au type de page (par exemple, plus courte pour une page d’accueil). Les suggestions sont actuellement générées en anglais.

## Éléments livrés

H1, titre et méta-description suggérés pour chaque page, chacun avec une brève justification expliquant le changement. Chaque suggestion est vérifiée automatiquement avant de s’afficher : les longueurs doivent être comprises dans les cibles, le mot-clé principal doit être présent là où prévu et les termes qui ne sont pas pris en charge par la page sont marqués. Une suggestion qui ne respecte pas les cibles de longueur fait l’objet d’une tentative supplémentaire. Si une balise ne peut pas être améliorée en toute sécurité, sa valeur actuelle est conservée.

Pour chaque page, le tableau de suggestions affiche la **page**, les **problèmes** et le **trafic d’agent (4 semaines)**. Développez une ligne pour afficher, pour chaque balise :

- Le **mot-clé de Principal**, le **classement actuel** de la page et le **volume de recherche**.
- La **valeur actuelle** et la **valeur suggérée**, marquée **AI générée**.

## Vérifier et déployer

Pour chaque suggestion, vous pouvez :

- **Modifier avant de déployer :** utiliser **Modifier la suggestion** pour ajuster toute valeur suggérée. Vous pouvez également utiliser **Ouvrir dans l’éditeur AEM** pour afficher ou modifier la page dans votre instance d’auteur.
- **Déployer à la source :** sélectionnez les suggestions souhaitées et choisissez **Déployer les optimisations**. Adobe Brand Visibility écrit la modification dans votre source de contenu. Sur AEM as a Cloud Service, le H1, le titre et la méta-description peuvent tous être mis à jour. Sous Edge Delivery Services, le titre et la méta-description peuvent être mis à jour, mais pas le H1. Chaque modification est testée avant d’être appliquée à votre site actif et les suggestions déployées sont déplacées vers l’onglet Fixe . Si votre site n’est pas connecté à une instance d’auteur AEM ou à une source de contenu Edge Delivery Services, le choix de Déployer les optimisations vous permet de contacter Adobe pour la configurer.
- **Gérer les suggestions :** choisissez **Marquer comme corrigé** si vous avez effectué la modification vous-même, ou **Ignorer les suggestions** pour mettre les suggestions de côté. Les suggestions ignorées sont conservées dans l’onglet **Suggestions ignorées**.

## Déploiement de l’optimisation

L’opportunité Balises H1 et Meta applique les mises à jour d’en-tête et de métadonnées approuvées directement à votre source de contenu. Les modifications font partie de votre contenu créé plutôt que d’une version distincte de la page diffusée en périphérie.

Le déploiement n’est disponible que pour les suggestions éligibles sur les sites disposant d’une source de contenu connectée et prise en charge. Vous devez disposer des autorisations requises pour mettre à jour le contenu affecté.

| Source de contenu | Mises à jour prises en charge |
|---|---|
| Adobe Experience Manager as a Cloud Service | En-tête H1, titre de page et méta-description |
| Edge Delivery Services avec une source Google Docs prise en charge | Titre de la page et méta-description dans le bloc de métadonnées de la page. Le déploiement H1 n&#39;est pas pris en charge par ce workflow basé sur des documents. |

1. Sélectionnez les suggestions à appliquer.
2. Sélectionnez **Déployer des optimisations**.
3. Passez en revue les mises à jour sélectionnées dans la boîte de dialogue de révision du déploiement .
4. Sélectionnez **Déployer à la source** pour envoyer les mises à jour.

>[!NOTE]
>
>Le déploiement d’une optimisation met à jour la source de contenu. Les modifications ne sont pas automatiquement publiées sur votre site en ligne.

### Révision des modifications de la source

Vérifiez le résultat du déploiement pour chaque suggestion sélectionnée. Si une suggestion n’a pas pu être appliquée, passez en revue la raison signalée avant de réessayer. Gardez à l’esprit que la sélection de plusieurs suggestions ne signifie pas que chaque mise à jour a été déployée avec succès.

Pour AEM as a Cloud Service, ouvrez la page concernée dans l’auteur AEM et passez en revue l’en-tête et les métadonnées mis à jour.

Pour les sites Edge Delivery Services basés sur Google Docs pris en charge, passez en revue le titre et la description dans le bloc Métadonnées du document source. Générez ou actualisez l’aperçu de la page par le biais de votre workflow habituel, puis vérifiez les valeurs mises à jour avant de publier.

>[!NOTE]
>
>Certains modèles AEM utilisent le même champ source pour l’en-tête H1 et le titre de la page. Changer l’un peut aussi changer l’autre. Passez en revue les informations de champ partagé dans la suggestion et vérifiez les deux valeurs lors de la révision de la mise à jour.

### Publier le contenu mis à jour

Lorsque les modifications vous conviennent, suivez votre workflow habituel de révision, d’approbation et de publication.

Pour AEM as a Cloud Service, publiez le contenu mis à jour à partir de l’instance de création AEM. Pour les sites Edge Delivery Services basés sur Google Docs pris en charge, passez en revue l’aperçu mis à jour et publiez la page par le biais de votre workflow Edge Delivery Services habituel.

Tant que le contenu n’est pas publié, les modifications restent dans l’environnement de création ou de prévisualisation. Une fois publiés, ils font partie de la page publique et sont disponibles à la fois pour les utilisateurs et les agents d’IA.

Vérifiez le titre H1 de la page publique, le titre de l’onglet du navigateur et la méta-description. La méta-description fait partie des métadonnées de la page et n’est généralement pas visible dans le corps de la page. Les moteurs de recherche et les moteurs de réponses de l’IA peuvent prendre du temps pour découvrir les mises à jour publiées.

### Rétablissement d’une optimisation

Pour annuler une optimisation, restaurez l’en-tête précédent ou les valeurs de métadonnées dans la source de contenu à l’aide de votre workflow de gestion de contenu habituel. Pour AEM as a Cloud Service, restaurez les valeurs dans l’auteur AEM. Pour les sites Edge Delivery Services basés sur Google Docs pris en charge, restaurez les valeurs des métadonnées dans le document source.

Passez en revue les valeurs restaurées avant de les publier. Si l’optimisation a déjà été publiée, publiez le contenu restauré afin que la modification soit également répercutée sur le site actif. La restauration du contenu dans la source seule ne met pas à jour la page publiée.
