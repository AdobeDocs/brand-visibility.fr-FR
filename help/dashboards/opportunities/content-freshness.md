---
title: Actualisation du contenu
description: Découvrez comment Adobe Brand Visibility identifie les publications de blog informatives obsolètes et vous aide à consulter et déployer des paragraphes d’ouverture actualisés.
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
source-git-commit: a21d531c6f1d460368819b3f6610006208b0fbea
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 0%
---

# Actualisation du contenu

Les moteurs de recherche et les moteurs de réponses de l’IA favorisent le contenu actuel. Lorsqu&#39;un article de blog informatif n&#39;est pas mis à jour pendant des mois, il peut glisser dans les classements de recherche, être cité moins souvent dans les réponses générées par l&#39;IA et envoyer moins de trafic de recommandation à votre site. Content Freshness trouve vos articles de blog informatifs obsolètes et les actualise avec des améliorations de géolocalisation, par exemple, en incluant le mot-clé cible et un lien de produit pertinent, sans changer la signification de l&#39;article. Il prend en charge à la fois le SEO (classement dans la recherche traditionnelle) et le GEO (optimisation générative des moteurs : être cité par les moteurs de réponse de l’IA).

## Conditions requises pour l’utilisation de l’actualisation du contenu

L’actualisation du contenu est actuellement disponible pour les clients qui répondent à **toutes les trois** des exigences suivantes :

- **Taille du site web :** Votre site web comporte moins de 10 000 pages.
- **Type d&#39;entreprise :** Vous exploitez une entreprise qui n&#39;est pas du commerce électronique.
- **Contenu du blog :** Votre site web comprend un blog.

Ces exigences déterminent l’éligibilité pour l’actualisation du contenu. Dans un site Web éligible, les suggestions se concentrent sur des pages de blog informatives, comme décrit ci-dessous.

>[!NOTE]
>
>Le déploiement n’est disponible que pour les suggestions éligibles sur les sites configurés pour le déploiement d’Adobe Experience Manager as a Cloud Service. Vous devez disposer des autorisations requises pour mettre à jour le contenu affecté.

## Les pages qui sont la cible principale

Adobe Brand Visibility classe les pages de votre site selon l’intention de recherche afin que les efforts aillent là où ils ont le plus d’impact. Content Freshness se concentre sur des pages de blog informatives : articles écrits pour répondre à une question ou expliquer un sujet. Il s’agit des pages vers lesquelles les personnes et les moteurs de réponses d’IA se tournent pour obtenir des informations. Il est donc important de les tenir à jour pour plus de visibilité. Les pages de produits, les pages de destination et les pages utilitaires telles que les listes de création et de catégories ne sont pas incluses.

## Comment sélectionner une page obsolète pour l’optimisation ?

1. **Trouver la dernière mise à jour réelle.** Adobe Brand Visibility lit plusieurs signaux « dernière mise à jour » que votre site publie afin de déterminer la date la plus fiable :
   - Les dates sur la page elle-même : les données structurées (schema.org dateModified), les balises meta et les dates « Mis à jour le » visibles dans le corps de la publication. Les dates des barres latérales, des listes de publications connexes et des pieds de page sont ignorées.
   - Date de dernière modification signalée par votre serveur web.
   - Date de dernière modification dans le plan de site XML.

   Adobe Brand Visibility utilise la source la plus fiable disponible. Si cette source affiche plusieurs dates, la plus ancienne est utilisée. Par conséquent, un petit ajustement effectué à un autre endroit de la page ne masque pas le contenu obsolète. Si une page n’affiche que sa date de publication d’origine, cette date est utilisée.
2. **Ignorer les republications à l’échelle du site.** Lorsque la plupart de votre site semble avoir été mis à jour en même temps (au moins 70 % des pages de votre plan de site dans la même fenêtre de 30 jours), cela signifie généralement une republication ou une migration CMS plutôt que de vraies mises à jour de contenu. Dans ce cas, les dates du serveur et du plan du site sont mises de côté, de sorte qu’une republication en bloc ne peut pas donner un aspect frais à des pages obsolètes.
3. **Signaler les pages obsolètes.** Une page est considérée comme obsolète lorsque sa dernière mise à jour réelle date de plus de 90 jours. Les pages sans date ne sont pas marquées, sauf si une republication à l’échelle du site a effacé leurs dates. Ces pages sont toujours marquées pour être examinées.
4. **Choisissez les éléments à actualiser.** Adobe Brand Visibility actualise le paragraphe d’ouverture de la publication, qui définit le contexte pour les lecteurs, les moteurs de recherche et les moteurs de réponses d’IA.

## Ce qui façonne chaque actualisation

- **Mot-clé de Principal :** Adobe Brand Visibility regroupe vos pages en clusters de rubriques en fonction des recherches qu’elles proposent. Le cluster auquel appartient une publication fournit son mot-clé principal ; l’actualisation renforce donc le sujet pour lequel la page est déjà pertinente. Les noms de marque (les vôtres ou ceux de vos concurrents) et les termes de faible qualité sont exclus. Si une publication n’appartient pas à un cluster de sujets, elle est ignorée plutôt que de recevoir un mot-clé conjecturé.
- **Intention de recherche :** sur les pages de conversion, telles que les pages de produit et de destination, un paragraphe d’ouverture actualisé ne déplace pas l’aiguille. Par conséquent, ces pages ne sont pas actualisées. L’actualisation du contenu se concentre plutôt sur les pages de blog informatives. Le contenu actuel correspond à ce que les moteurs de recherche et les moteurs de réponse de l’IA attendent, et le lien du produit ajouté guide les lecteurs vers les pages qui convertissent.
- **Lien de produit interne :** Adobe Brand Visibility ajoute un lien à partir du paragraphe actualisé vers l’une de vos pages de produits ou services pertinentes, en connectant le contenu informatif aux pages qui sont converties. Il sélectionne d’abord le lien en fonction du sujet traité, puis de la valeur commerciale et de la demande de recherche, et enfin de la manière dont le lien se lit naturellement dans la phrase. Si le paragraphe renvoie déjà vers une page de produit appropriée, ce lien est conservé. Chaque lien est considéré comme pertinent ou doit être examiné.

## Éléments livrés

Actualisation du paragraphe d’ouverture qui conserve vos phrases, votre voix, votre longueur, les faits et les liens existants, et qui ajoute uniquement le mot-clé principal et le lien du produit. Il suit les directives de votre marque lorsqu’elles sont fournies et le langage que vous utilisez déjà n’est jamais traité comme un problème.

Chaque actualisation est automatiquement passée en revue avant de s’afficher. Il doit être sûr, conforme aux faits dans l&#39;original, sur le sujet et garder tous vos liens originaux. Il est également noté sur l&#39;utilisation des mots-clés, la qualité d&#39;écriture, la fidélité à l&#39;original et l&#39;ajustement du lien. Si l’actualisation est insuffisante, une tentative supplémentaire est effectuée. Chaque suggestion affiche :

- Un niveau de qualité : **Autofix-ready** (prêt à être déployé tel quel) ou **Révision nécessaire** (à vérifier avant le déploiement). Les actualisations qui ne respectent pas la barre de qualité ne sont jamais affichées. Une suggestion est « Prête pour un correctif automatique » uniquement lorsque son lien de produit est pertinent et qu’elle figure en haut de chaque mesure. Une suggestion sans lien de produit peut tout au plus atteindre le niveau « Révision requise ».
- Le lien du produit et son libellé (pertinent ou à revoir).
- Mot-clé principal et classement de recherche actuel de la page correspondant.

Les suggestions sont hiérarchisées selon la demande de recherche pour le sujet (la plus élevée en premier), puis selon le temps écoulé depuis la dernière mise à jour (la plus ancienne en premier), de sorte que vos plus grandes opportunités apparaissent en haut.

## Vérifier et déployer

Pour chaque suggestion, vous pouvez :

- **Modifier avant de déployer :** vous pouvez ajuster le paragraphe actualisé avant de le déployer. Votre modification est enregistrée avec la suggestion d’origine. Pour protéger votre site, une modification ne peut contenir que du texte et les liens suggérés. Le déploiement reste désactivé pour une modification qui ne peut pas être appliquée en toute sécurité, par exemple lorsqu’elle est trop longue, qu’elle contient d’autres mises en forme ou que la suggestion a été régénérée depuis que vous avez effectué la modification.
- **Déployer sur AEM as a Cloud Service :** les suggestions « Prêt pour le correctif automatique » et « Révision requise » peuvent être déployées. Adobe Brand Visibility effectue la plus petite modification possible dans AEM, la teste sur une copie de votre site et confirme que le texte mis à jour apparaît sur la page rendue avant de l’appliquer à votre site actif.

## Déploiement de l’optimisation

L’actualisation du contenu applique directement les actualisations approuvées au contenu de votre page dans Adobe Experience Manager. Cela met à jour le champ de contenu qui contient le paragraphe d’ouverture, de sorte que l’actualisation fasse partie de votre contenu créé plutôt que d’une version distincte diffusée en périphérie.

Le déploiement n’est disponible que pour les suggestions éligibles sur les sites configurés pour le déploiement d’Adobe Experience Manager as a Cloud Service. Vous devez disposer des autorisations requises pour mettre à jour le contenu affecté.

1. Sélectionnez les suggestions à appliquer.
2. Sélectionnez **Déployer des optimisations**.
3. Passez en revue les mises à jour sélectionnées dans la boîte de dialogue de révision du déploiement .
4. Sélectionnez **Déployer à la source** pour envoyer les mises à jour.

>[!NOTE]
>
>Le déploiement d’une optimisation de l’actualisation du contenu met à jour l’environnement de création AEM. Les modifications ne sont pas automatiquement publiées sur votre site en ligne.

### Vérifier les modifications dans AEM

Vérifiez le résultat du déploiement pour chaque suggestion sélectionnée. Si une suggestion n’a pas pu être appliquée, passez en revue la raison signalée avant de réessayer. La sélection de plusieurs suggestions ne signifie pas que chaque mise à jour a été déployée avec succès.

Après un déploiement réussi, ouvrez la page concernée dans l’auteur AEM. Examinez le paragraphe d’ouverture actualisé dans le contexte de la page entière, y compris son libellé, l’utilisation de mots-clés et tout lien vers un produit ou un service.

### Publier le contenu mis à jour

Lorsque vous êtes satisfait(e) de l’actualisation, suivez votre workflow habituel de révision, d’approbation et de publication dans AEM.

Tant que le contenu mis à jour n’est pas publié, l’actualisation reste dans l’environnement de création. Une fois publié, il devient une partie de la page publique. Les mises à jour du contenu de Source sont disponibles pour les personnes et les agents d’IA, plutôt que de se limiter aux agents d’IA.

Ouvrez la page publique pour confirmer que le paragraphe actualisé est visible. Les moteurs de recherche et les moteurs de réponses de l’IA peuvent prendre du temps pour découvrir la mise à jour publiée.

### Rétablissement d’une actualisation

L’annulation d’une actualisation restaure le contenu précédent dans l’auteur AEM. Examinez le paragraphe restauré avant de le publier.

Si l’actualisation a déjà été publiée, publiez le contenu restauré par l’intermédiaire de votre workflow AEM habituel afin que la modification soit également répercutée sur le site actif. La restauration du contenu dans l’auteur uniquement ne met pas à jour la page publiée.
