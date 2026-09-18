<?xml version="1.0" encoding="UTF-8"?>
<xliff xmlns="urn:oasis:names:tc:xliff:document:1.2" xmlns:okp="okapi-framework:xliff-extensions" xmlns:its="http://www.w3.org/2005/11/its" xmlns:itsxlf="http://www.w3.org/ns/its-xliff/" version="1.2" its:version="2.0">
<file original="help/dashboards/optimize-at-edge/apache-http-server.md.mdsc" source-language="en-US" target-language="en-XX" datatype="x-text/markdown">
<body>
<trans-unit id="tu15" xml:space="preserve">
<source xml:lang="en-US">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</source>
<target xml:lang="en-XX">https://github.com/adobe/llmo-code-samples/tree/main/optimize-at-edge/apache</target>
</trans-unit>
<trans-unit id="tu1" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Optimize at Edge - Apache HTTP Server</source>
<target xml:lang="en-XX">Optimize at Edge - Apache HTTP Server</target>
</trans-unit>
<trans-unit id="tu2" restype="x-YAML_METADATA_HEADER_VALUE" xml:space="preserve">
<source xml:lang="en-US">Learn how to configure Apache HTTP Server (self-hosted reverse proxy) BYOCDN for Optimize at Edge in Adobe Brand Visibility.</source>
<target xml:lang="en-XX">Découvrez comment configurer Apache HTTP Server (proxy inverse auto-hébergé) BYOCDN pour Optimize at Edge dans Adobe Brand Visibility.</target>
</trans-unit>
<trans-unit id="tu3" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server</source>
<target xml:lang="en-XX">Serveur HTTP Apache</target>
</trans-unit>
<trans-unit id="tu4" xml:space="preserve">
<source xml:lang="en-US">This configuration applies when Apache HTTP Server acts as the reverse proxy in front of your origin (a self-hosted setup, <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>without<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> AEM Dispatcher). It routes agentic traffic (requests from AI bots and LLM user agents) to the Edge Optimize backend service (<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>). Human visitors and SEO bots continue to be served from your origin as usual. To test the configuration, after the setup is complete, look for the header <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> in the response.</source>
<target xml:lang="en-XX">Cette configuration s’applique lorsqu’Apache HTTP Server agit comme proxy inverse devant votre origine (une configuration auto-hébergée, <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>sans<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> AEM Dispatcher). Cette configuration achemine le trafic généré par l’IA agentique (demandes provenant de robots d’IA et d’agents utilisateurs de LLM) vers le service principal Edge Optimize (<ph id="3" ctype="x-CODE">`live.edgeoptimize.net`</ph>). Les personnes humaines et les robots d’optimisation du moteur de recherche continuent d’être servis depuis votre origine comme d’habitude. Pour tester la configuration, une fois celle-ci terminée, recherchez l’en-tête <ph id="4" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> dans la réponse.</target>
</trans-unit>
<trans-unit id="tu5" xml:space="preserve">
<source xml:lang="en-US">The integration is a set of native Apache <ph id="1" ctype="x-CODE">`Include`</ph> files — there is no code or worker to deploy. You download three files, set your API key, and add two <ph id="2" ctype="x-CODE">`Include`</ph> lines to your virtual host.</source>
<target xml:lang="en-XX">L’intégration consiste en un ensemble de fichiers Apache <ph id="1" ctype="x-CODE">`Include`</ph> natifs (aucun code ni worker à déployer). Vous téléchargez trois fichiers, définissez votre clé API et ajoutez deux lignes <ph id="2" ctype="x-CODE">`Include`</ph> à votre hôte virtuel.</target>
</trans-unit>
<trans-unit id="tu6" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>Prerequisites<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>Conditions préalables<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu7" xml:space="preserve">
<source xml:lang="en-US">Before you set up the Apache routing rules, ensure you have:</source>
<target xml:lang="en-XX">Avant de configurer les règles de routage Apache, vérifiez que vous disposez des éléments suivants :</target>
</trans-unit>
<trans-unit id="tu8" xml:space="preserve">
<source xml:lang="en-US">Apache HTTP Server 2.4 or later with these modules enabled: <ph id="1" ctype="x-CODE">`proxy`</ph>, <ph id="2" ctype="x-CODE">`proxy_http`</ph>, <ph id="3" ctype="x-CODE">`ssl`</ph>, <ph id="4" ctype="x-CODE">`rewrite`</ph>, <ph id="5" ctype="x-CODE">`headers`</ph>, <ph id="6" ctype="x-CODE">`env`</ph>, and <ph id="7" ctype="x-CODE">`setenvif`</ph>.</source>
<target xml:lang="en-XX">Apache HTTP Server 2.4 ou version ultérieure avec ces modules activés : <ph id="1" ctype="x-CODE">`proxy`</ph>, <ph id="2" ctype="x-CODE">`proxy_http`</ph>, <ph id="3" ctype="x-CODE">`ssl`</ph>, <ph id="4" ctype="x-CODE">`rewrite`</ph>, <ph id="5" ctype="x-CODE">`headers`</ph>, <ph id="6" ctype="x-CODE">`env`</ph> et <ph id="7" ctype="x-CODE">`setenvif`</ph>.</target>
</trans-unit>
<trans-unit id="tu9" xml:space="preserve">
<source xml:lang="en-US">Access to your Apache configuration (the <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph> for your site) and the ability to reload Apache.</source>
<target xml:lang="en-XX">Accès à la configuration Apache (le <ph id="1" ctype="x-CODE">`&lt;VirtualHost>`</ph> de votre site) et la possibilité de recharger Apache.</target>
</trans-unit>
<trans-unit id="tu10" xml:space="preserve">
<source xml:lang="en-US">An Edge Optimize API key retrieved from the Adobe Brand Visibility UI. For steps, see <ph id="1" ctype="x-LINK">[</ph>Retrieve your API keys<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>.</source>
<target xml:lang="en-XX">La clé API Edge Optimize récupérée à partir de l’interface d’utilisation d’Adobe Brand Visibility. Pour connaître les étapes, voir <ph id="1" ctype="x-LINK">[</ph>Récupération de vos clés API<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)</ph>.</target>
</trans-unit>
<trans-unit id="tu11" xml:space="preserve">
<source xml:lang="en-US">(Optional) To test staging routing, see <ph id="1" ctype="x-LINK">[</ph>Staging API key<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>.</source>
<target xml:lang="en-XX">(Facultatif) Pour tester le routage de préproduction, consultez <ph id="1" ctype="x-LINK">[</ph>Clé API de préproduction<ph id="2" ctype="x-LINK">](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)</ph>.</target>
</trans-unit>
<trans-unit id="tu12" xml:space="preserve">
<source xml:lang="en-US">Configuration</source>
<target xml:lang="en-XX">Configuration</target>
</trans-unit>
<trans-unit id="tu13" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Download the configuration files<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Télécharger les fichiers de configuration<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu14" xml:space="preserve">
<source xml:lang="en-US">Download the three Edge Optimize include files from the <ph id="1" ctype="x-LINK">&lbrack;</ph>Optimize at Edge code samples repository<ph id="2" ctype="x-LINK">[#$tu15]</ph> and place them in a directory on your Apache server (for example, <ph id="3" ctype="x-CODE">`conf/oae/`</ph>):</source>
<target xml:lang="en-XX">Téléchargez les trois fichiers d’inclusion Edge Optimize à partir du <ph id="1" ctype="x-LINK">&lbrack;</ph>référentiel d’exemples de code Optimize at Edge<ph id="2" ctype="x-LINK">[#$tu15]</ph> et placez-les dans un répertoire de votre serveur Apache (par exemple, <ph id="3" ctype="x-CODE">`conf/oae/`</ph>) :</target>
</trans-unit>
<trans-unit id="tu16" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">File</source>
<target xml:lang="en-XX">Fichier</target>
</trans-unit>
<trans-unit id="tu17" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Purpose</source>
<target xml:lang="en-XX">Objectif</target>
</trans-unit>
<trans-unit id="tu18" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-routing.conf`</ph></target>
</trans-unit>
<trans-unit id="tu19" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Detects AI bots, injects the Edge Optimize headers, routes HTML page requests to the backend, and sets up cache isolation and failover.</source>
<target xml:lang="en-XX">Détecte les robots d’IA, injecte les en-têtes Edge Optimize, achemine les requêtes de page HTML vers le serveur principal et configure l’isolation du cache et le basculement.</target>
</trans-unit>
<trans-unit id="tu20" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`oae-failover.conf`</ph></target>
</trans-unit>
<trans-unit id="tu21" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Replays the original request against your origin if Edge Optimize returns an error.</source>
<target xml:lang="en-XX">Exécute à nouveau la requête d’origine auprès de votre origine si Edge Optimize renvoie une erreur.</target>
</trans-unit>
<trans-unit id="tu22" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`domains.conf`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`domains.conf`</ph></target>
</trans-unit>
<trans-unit id="tu23" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Enables Optimize at Edge per domain and holds your API key.</source>
<target xml:lang="en-XX">Active Optimize at Edge par domaine et contient votre clé API.</target>
</trans-unit>
<trans-unit id="tu24" xml:space="preserve">
<source xml:lang="en-US">You do not need to modify <ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> or <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph> — use them as-is.</source>
<target xml:lang="en-XX">Vous n’avez pas besoin de modifier <ph id="1" ctype="x-CODE">`oae-routing.conf`</ph> ni <ph id="2" ctype="x-CODE">`oae-failover.conf`</ph> ; utilisez ces éléments tels quels.</target>
</trans-unit>
<trans-unit id="tu25" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Enable your domain and set the API key (<ph id="2" ctype="x-CODE">`domains.conf`</ph>)<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Activez votre domaine et définissez la clé API (<ph id="2" ctype="x-CODE">`domains.conf`</ph>)<ph id="3" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu26" xml:space="preserve">
<source xml:lang="en-US">Edit <ph id="1" ctype="x-CODE">`domains.conf`</ph> and add one line per domain you are enabling. Replace the host with your domain and <ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> with the key from the Adobe Brand Visibility UI. Domains not listed route to origin unchanged, so you can enable one domain at a time.</source>
<target xml:lang="en-XX">Modifiez <ph id="1" ctype="x-CODE">`domains.conf`</ph> et ajoutez une ligne pour chaque domaine que vous activez. Remplacez l’hôte par votre domaine et <ph id="2" ctype="x-CODE">`YOUR_API_KEY`</ph> par la clé de l’interface d’utilisation d’Adobe Brand Visibility. Les domaines non répertoriés sont acheminés vers l’origine sans modification. Vous pouvez donc activer les domaines un par un.</target>
</trans-unit>
<trans-unit id="tu27" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Include the files in your virtual host<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Inclure les fichiers dans votre hôte virtuel<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu28" xml:space="preserve">
<source xml:lang="en-US">Add the two <ph id="1" ctype="x-CODE">`Include`</ph> lines to your existing <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph>. The routing file goes <ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>before<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph> your rewrite and <ph id="5" ctype="x-CODE">`ProxyPass`</ph> rules; the failover file goes <ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>after<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph> them. In the example below, lines marked <ph id="8" ctype="x-CODE">`#NEWLINE`</ph> are the only lines you add for Optimize at Edge — everything else (<ph id="9" ctype="x-CODE">`ServerName`</ph>, <ph id="10" ctype="x-CODE">`ProxyPass`</ph>, and the rest) is your existing, unchanged configuration.</source>
<target xml:lang="en-XX">Ajoutez les deux lignes <ph id="1" ctype="x-CODE">`Include`</ph> à votre <ph id="2" ctype="x-CODE">`&lt;VirtualHost *:443>`</ph> existant. Le fichier de routage passe <ph id="3" ctype="x-STRONG_EMPHASIS">**</ph>avant<ph id="4" ctype="x-STRONG_EMPHASIS">**</ph> vos règles de réécriture et de <ph id="5" ctype="x-CODE">`ProxyPass`</ph> ; le fichier de basculement passe <ph id="6" ctype="x-STRONG_EMPHASIS">**</ph>après<ph id="7" ctype="x-STRONG_EMPHASIS">**</ph>. Dans l’exemple ci-dessous, les lignes marquées <ph id="8" ctype="x-CODE">`#NEWLINE`</ph> sont les seules lignes que vous ajoutez pour Optimize at Edge ; tout le reste (<ph id="9" ctype="x-CODE">`ServerName`</ph>, <ph id="10" ctype="x-CODE">`ProxyPass`</ph> et le reste) fait partie de votre configuration, qui reste inchangée.</target>
</trans-unit>
<trans-unit id="tu29" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Reload Apache<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>4. Recharger Apache<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu30" xml:space="preserve">
<source xml:lang="en-US">Validate the configuration and reload Apache to apply the changes.</source>
<target xml:lang="en-XX">Confirmez la configuration et rechargez Apache pour appliquer les modifications.</target>
</trans-unit>
<trans-unit id="tu31" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-regxph" equiv-text="&lbrack;!NOTE">[!NOTE]</ph></target>
</trans-unit>
<trans-unit id="tu32" xml:space="preserve">
<source xml:lang="en-US">Bot-optimized and human responses are kept in separate cache entries automatically (the routing file sets <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph>). If your Apache already uses <ph id="2" ctype="x-CODE">`mod_cache`</ph>, ensure it has <ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> so the cache lookup runs after the Edge Optimize headers are set.</source>
<target xml:lang="en-XX">Les réponses humaines et optimisées par les robots sont automatiquement conservées dans des entrées de cache distinctes (les ensembles de fichiers de routage <ph id="1" ctype="x-CODE">`Vary: x-edgeoptimize-config`</ph>). Si votre Apache utilise déjà <ph id="2" ctype="x-CODE">`mod_cache`</ph>, assurez-vous qu’il a <ph id="3" ctype="x-CODE">`CacheQuickHandler Off`</ph> afin que la recherche dans le cache s’exécute une fois les en-têtes Edge Optimize définis.</target>
</trans-unit>
<trans-unit id="tu33" xml:space="preserve">
<source xml:lang="en-US">Allow Optimize at Edge through firewall rules (optional)</source>
<target xml:lang="en-XX">Autoriser Optimize at Edge via des règles de pare-feu (facultatif)</target>
</trans-unit>
<trans-unit id="tu34" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{waf-allowlist-setup}}</ph></target>
</trans-unit>
<trans-unit id="tu35" xml:space="preserve">
<source xml:lang="en-US">Verify the setup</source>
<target xml:lang="en-XX">Vérifier la configuration</target>
</trans-unit>
<trans-unit id="tu36" xml:space="preserve">
<source xml:lang="en-US">After completing the setup, verify that bot traffic is being routed to Edge Optimize and that human traffic remains unaffected.</source>
<target xml:lang="en-XX">Une fois la configuration terminée, vérifiez que le trafic des robots est acheminé vers Edge Optimize et que le trafic humain n’est pas affecté.</target>
</trans-unit>
<trans-unit id="tu37" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Test bot traffic (should be optimized)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>1. Tester le trafic de robots (doit être optimisé)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu38" xml:space="preserve">
<source xml:lang="en-US">Simulate an AI bot request using an agentic user-agent:</source>
<target xml:lang="en-XX">Simulez une requête de robot d’IA à l’aide d’une chaîne utilisateur-agent :</target>
</trans-unit>
<trans-unit id="tu39" xml:space="preserve">
<source xml:lang="en-US">A successful response includes the <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header, confirming that the request was routed through Edge Optimize:</source>
<target xml:lang="en-XX">Une réponse réussie inclut l’en-tête <ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph>, confirmant que la requête a été acheminée via Edge Optimize :</target>
</trans-unit>
<trans-unit id="tu40" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Test human traffic (should NOT be affected)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>2. Tester le trafic humain (ne devrait PAS être affecté)<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu41" xml:space="preserve">
<source xml:lang="en-US">Simulate a regular human browser request:</source>
<target xml:lang="en-XX">Simulez une requête régulière de navigateur humain :</target>
</trans-unit>
<trans-unit id="tu42" xml:space="preserve">
<source xml:lang="en-US">The response should <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>not<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> contain the <ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph> header. The page content and response time should remain identical to before enabling Optimize at Edge.</source>
<target xml:lang="en-XX">La réponse ne doit <ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>pas<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph> contenir l’en-tête <ph id="3" ctype="x-CODE">`x-edgeoptimize-request-id`</ph>. Le contenu de la page et le temps de réponse doivent rester identiques à avant l’activation de l’option Optimize at Edge.</target>
</trans-unit>
<trans-unit id="tu43" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. How to differentiate between the two scenarios<ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-STRONG_EMPHASIS">**</ph>3. Comment différencier les deux scénarios <ph id="2" ctype="x-STRONG_EMPHASIS">**</ph></target>
</trans-unit>
<trans-unit id="tu44" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Header</source>
<target xml:lang="en-XX">En-tête</target>
</trans-unit>
<trans-unit id="tu45" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Bot traffic (optimized)</source>
<target xml:lang="en-XX">Trafic de robots (optimisé)</target>
</trans-unit>
<trans-unit id="tu46" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Human traffic (unaffected)</source>
<target xml:lang="en-XX">Trafic humain (non affecté)</target>
</trans-unit>
<trans-unit id="tu47" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-request-id`</ph></target>
</trans-unit>
<trans-unit id="tu48" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present — contains a unique request ID</source>
<target xml:lang="en-XX">Présent : contient un ID de requête unique</target>
</trans-unit>
<trans-unit id="tu49" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">Absent</target>
</trans-unit>
<trans-unit id="tu50" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-CODE">`x-edgeoptimize-fo`</ph></target>
</trans-unit>
<trans-unit id="tu51" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Present only if failover occurred (value: <ph id="1" ctype="x-CODE">`1`</ph>)</source>
<target xml:lang="en-XX">Présent uniquement en cas de basculement (valeur : <ph id="1" ctype="x-CODE">`1`</ph>)</target>
</trans-unit>
<trans-unit id="tu52" restype="x-TABLECELL_TEXT" xml:space="preserve">
<source xml:lang="en-US">Absent</source>
<target xml:lang="en-XX">Absent</target>
</trans-unit>
<trans-unit id="tu53" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{verify-routing-status-in-ui}}</ph></target>
</trans-unit>
<trans-unit id="tu54" xml:space="preserve">
<source xml:lang="en-US"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></source>
<target xml:lang="en-XX"><ph id="1" ctype="x-SNIPPET">{{return-to-overview}}</ph></target>
</trans-unit>
</body>
</file>
</xliff>