---
source-git-commit: cd6e1b8e3b3c77933ec79da49fb81f459ad528f1
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 100%
---
# Fragments de code

## Vérifier le statut du routage dans Adobe Brand Visibility {#verify-routing-status-in-ui}

Le statut du routage du trafic peut également être vérifié dans l’interface d’utilisation d’Adobe Brand Visibility. Accédez à **Configuration cliente** et sélectionnez l’onglet **Configuration du CDN**.

![Déployer des optimisations vers les agents IA — Terminé](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick.png)

## Autorisation d’Optimize at Edge via des règles de pare-feu (facultatif) {#waf-allowlist-setup}

Si votre CDN utilise un WAF ou un Bot Manager :

* Placez sur la liste autorisée l’agent utilisateur ou utilisatrice `*AdobeEdgeOptimize/1.0*` dans votre WAF ou Bot Manager afin que le service Optimize at Edge puisse récupérer votre contenu d’origine.
* Si votre pare-feu nécessite une vérification supplémentaire au-delà de l’agent utilisateur, générez un secret (par exemple, `openssl rand -hex 32`) et :
  * Ajoutez `x-edgeoptimize-fetcher-key` avec le secret dans vos règles de routage à côté des autres en-têtes `x-edgeoptimize-*`.
  * Ajoutez une règle WAF ou Bot Manager pour autoriser les demandes où `x-edgeoptimize-fetcher-key` correspond au même secret.
* Optimize at Edge transmet cet en-tête en l’état : vous êtes propriétaire de l’ensemble du cycle de la clé.

## Revenir à la vue d’ensemble {#return-to-overview}

Pour en savoir plus sur Optimize at Edge, y compris sur les opportunités disponibles, les workflows d’optimisation automatique et les questions fréquentes, revenez à la [Vue d’ensemble d’Optimize at Edge](/help/dashboards/optimize-at-edge/overview.md).
