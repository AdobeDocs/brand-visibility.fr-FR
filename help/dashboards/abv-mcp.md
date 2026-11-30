---
title: ADOBE BRAND VISIBILITY MCP
description: Découvrez comment utiliser le serveur MCP (Model Context Protocol) Adobe Brand Visibility (ABV) pour accéder aux informations ABV des assistants Ask ABV, CX Enterprise Coworker et AI externes.
source-git-commit: 8b191237e7f5be9160457e59c2b612ed98b861f0
workflow-type: tm+mt
source-wordcount: '2226'
ht-degree: 2%
---

# ADOBE BRAND VISIBILITY MCP {#abv-mcp}

Le serveur Adobe Brand Visibility (ABV) Model Context Protocol (MCP) apporte l’intelligence et les fonctionnalités de Adobe Brand Visibility directement dans l’assistant d’IA de votre choix.

En utilisant le langage naturel, vous pouvez :

* Comprendre comment votre marque apparaît dans les réponses générées par l’IA.
* Analysez la performance concurrentielle et identifiez les opportunités de marché.
* Découvrez comment les plateformes d’IA représentent votre marque et quelles sources influencent les réponses générées par l’IA.
* Créez et affinez votre stratégie de surveillance rapide.
* Identifiez les opportunités d’améliorer la visibilité de l’IA et déployez les optimisations prises en charge.
* Découvrez comment les robots et les agents d’IA accèdent à votre site web et comment les plateformes d’IA génèrent du trafic de recommandation.
* Téléchargez des documents, des PDF et des images pour fournir un contexte supplémentaire à vos questions et associer vos propres informations à des informations Adobe Brand Visibility.

Les réponses utilisent des données Adobe Brand Visibility et, le cas échéant, incluent des liens vers des vues pertinentes dans le produit, afin que vous puissiez valider les résultats et poursuivre votre analyse.

>[!NOTE]
>
>Adobe Brand Visibility MCP est disponible uniquement pour les clients ABV payants.

## Accès à Adobe Brand Visibility par le biais d’expériences de conversation {#conversational-experiences}

Vous pouvez interagir avec Adobe Brand Visibility à l’aide du langage naturel dans plusieurs expériences de conversation.

### Demander à ABV {#ask-abv}

Ask ABV est l’expérience de conversation native de Adobe Brand Visibility.

Vous pouvez poser des questions sur la visibilité de votre marque sur l’IA, étudier les tendances de performance, explorer les informations concurrentielles et identifier les opportunités d’améliorer la visibilité de votre marque sur l’IA sans avoir à parcourir les tableaux de bord individuels.

Ask ABV vous permet également de télécharger des documents, des PDF et des images, afin que vous puissiez apporter votre propre contexte commercial dans la conversation et le combiner avec l&#39;intelligence de Adobe Brand Visibility.

**Prise en main**

1. Connectez-vous à Adobe Brand Visibility sur [https://abv.adobe.com](https://abv.adobe.com).
1. Ouvrez **Demander ABV**.
1. Posez une question sur la visibilité de votre marque sur l’IA.
1. Vous pouvez éventuellement télécharger un document, un PDF ou une image pour fournir un contexte supplémentaire à votre question.
1. Posez des questions de suivi pour explorer les informations et affiner votre analyse.

Par exemple :

*Comment la part de voix de ma marque a-t-elle évolué au cours des quatre dernières semaines, et quels concurrents ont gagné en visibilité ?*

![Poser une conversation ABV montrant la part de voix et la visibilité des marques par marque](/help/dashboards/abv-mcp/assets/abv-mcp-ask-abv.png)

#### Utiliser vos propres documents et images {#work-with-your-own-documents-and-images}

Téléchargez des fichiers directement dans une conversation Ask ABV pour fournir un contexte supplémentaire à vos questions.

Par exemple, vous pouvez charger :

* Stratégies marketing et résumés de campagne.
* Priorités commerciales et plans de lancement de produits.
* Directives relatives à la marque et informations sur les produits.
* Rapports sur le rendement et recherche concurrentielle.
* Captures d’écran des réponses générées par l’IA ou d’autres informations pertinentes.

Ask ABV peut utiliser les informations contenues dans vos fichiers chargés avec les données Adobe Brand Visibility pour vous aider à étudier les questions commerciales et à identifier les opportunités pertinentes.

### CX Enterprise Coworker {#cx-enterprise-coworker}

Adobe Brand Visibility s’intègre en mode natif à CX Enterprise Coworker. Vous pouvez ainsi accéder directement aux informations de Adobe Brand Visibility et aux actions prises en charge dans l’expérience de vos collaborateurs.

Vous pouvez également utiliser l’intelligence de Adobe Brand Visibility avec d’autres fonctionnalités de produit Adobe connectées pour prendre en charge les workflows interproduits.

Le serveur Adobe Brand Visibility MCP s’intègre à la passerelle Coworker, et les manifestes Coworker par défaut l’incluent. Si votre organisation est activée et utilise la configuration par défaut, vous n&#39;avez pas besoin d&#39;enregistrer, de connecter ou de configurer manuellement le serveur ABV MCP.

**Prise en main**

1. Ouvrez CX Enterprise Coworker.
1. Démarrer une conversation.
1. Posez une question sur la visibilité de votre marque sur l’IA.

Par exemple :

*À l&#39;aide de Adobe Brand Visibility, donnez-moi un résumé des performances de Présence des marques de ma marque au cours des quatre dernières semaines.*

![Conversation CX Enterprise Coworker présentant un résumé des Présences des marques de Adobe Brand Visibility](/help/dashboards/abv-mcp/assets/abv-mcp-cx-enterprise-coworker.png)

>[!NOTE]
>
>Vos droits de produit et autorisations utilisateur existants régissent l’accès aux fonctionnalités de Adobe Brand Visibility.

### Assistants IA externes {#external-ai-assistants}

Vous pouvez connecter Adobe Brand Visibility à des assistants AI externes compatibles via le serveur MCP Adobe Brand Visibility.

Vous pouvez ainsi accéder aux informations de Adobe Brand Visibility et aux actions prises en charge dans l’assistant d’IA de votre choix et associer l’intelligence Adobe Brand Visibility à d’autres applications et sources de données connectées.

Pour les déploiements d’assistants d’IA dédiés aux entreprises, un administrateur peut avoir besoin de configurer le connecteur de manière centralisée avant que des utilisateurs individuels puissent se connecter à l’aide de leurs comptes Adobe.

#### Assistants d’IA compatibles {#compatible-ai-assistants}

Vous pouvez connecter le serveur Adobe Brand Visibility MCP aux applications suivantes :

* Claude Anthropique
* OpenAI ChatGPT
* Microsoft Copilot Studio
* Copilote Microsoft 365
* GitHub Copilot
* Claude Code
* Curseur
* Codex OpenAI
* Interface de ligne de commande Gemini

D’autres assistants d’IA qui prennent en charge les serveurs MCP distants via le protocole HTTP diffusable avec authentification OAuth peuvent également être compatibles.

Les assistants d’IA externes nécessitent une configuration initiale de connexion et d’authentification. Les fonctionnalités prises en charge peuvent varier en fonction de l’assistant d’IA, de la formule d’abonnement et de la configuration de l’administrateur.

## Choisir une expérience de conversation {#choosing-a-conversational-experience}

| | Demander à ABV | CX Enterprise Coworker | Assistants IA externes |
|---|---|---|---|
| **Emplacement d&#39;accès** | Dans Adobe Brand Visibility | Dans CX Enterprise Coworker | Dans l’assistant d’IA préféré |
| **Avantage du Principal** | Analyse conversationnelle au sein d&#39;ABV | Workflows Adobe interproduits | Intelligence ABV au sein de vos workflows existants |
| **Configuration requise** | Aucun | Aucune pour les organisations activées utilisant les configurations par défaut | Connexion et authentification MCP initiales |
| **Autorisations d’accès** | Autorisations ABV existantes | Autorisations ABV existantes | Autorisations ABV existantes et contrôles spécifiques au client |

## Connecter votre assistant IA {#connect-your-ai-assistant}

Cette section décrit comment connecter des assistants d’IA externes au serveur MCP Adobe Brand Visibility.

Si vous utilisez Ask ABV ou CX Enterprise Coworker avec la configuration par défaut, vous n&#39;avez pas besoin de suivre ces instructions de connexion.

### Avant de commencer {#before-you-begin}

Pour utiliser le serveur Adobe Brand Visibility MCP, vous avez besoin des éléments suivants :

* Accès à Adobe Brand Visibility ([https://abv.adobe.com](https://abv.adobe.com)) via votre compte Adobe.
* Accès à un assistant d’IA compatible.
* Autorisation de configurer des connecteurs personnalisés, le cas échéant.

Le serveur MCP permet uniquement d’accéder aux organisations et aux marques auxquelles vous avez déjà accès dans Adobe Brand Visibility.

Dans les espaces de travail professionnels et d’entreprise, un administrateur peut avoir besoin d’ajouter le connecteur une fois pour l’organisation. Chaque utilisateur se connecte ensuite à l’aide de son propre compte Adobe.

**Détails de la connexion**

| Configuration | Détails |
|---|---|
| URL du serveur | `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility` |
| Nom de connexion | Adobe Brand Visibility |
| Type de connexion | Serveur MCP distant |
| Transfert | HTTP diffusable en continu |
| Authentification | OAuth 2.0 |
| Connexion | Compte Adobe existant |

Adobe héberge le serveur et le rend accessible sur l’internet public. Vous n’avez pas besoin de configurer un pare-feu, un VPN ou une liste autorisée IP.

Le serveur prend en charge l’enregistrement client OAuth automatique. La plupart des assistants AI ne nécessitent pas que vous configuriez un identifiant client, un secret client ou une clé API.

Certains clients, tels que les connecteurs fédérés Copilot Microsoft 365, nécessitent une configuration OAuth supplémentaire.

>[!NOTE]
>
>Les instructions de connexion suivantes reflètent la documentation de chaque fournisseur depuis octobre 2026. Les noms de menu, les conditions d’abonnement et les fonctionnalités prises en charge peuvent changer.

### Claude Anthropique {#anthropic-claude}

Plans pris en charge : Gratuit, Pro, Max, Équipe et Entreprise. Les forfaits gratuits sont limités à un seul connecteur personnalisé.

Une fois que vous avez configuré le connecteur, vous pouvez l&#39;utiliser dans les applications mobiles [claude.ai](http://claude.ai), Claude Desktop, Cowork et Claude. Vous ne pouvez pas ajouter de nouveaux connecteurs à partir d’un appareil mobile.

#### Plans individuels — Free, Pro et Max {#claude-individual-plans}

1. Accédez à **Personnaliser** > **Connecteurs**.
1. Sélectionnez **+ Ajouter**, puis **Ajouter un connecteur personnalisé**.
1. Saisissez `Adobe Brand Visibility` comme nom de connecteur.
1. Saisissez l’URL du serveur Adobe Brand Visibility MCP et sélectionnez **Continuer**.
1. Vérifiez les paramètres d’authentification détectés automatiquement.
1. Sélectionnez **Continuer**, puis **Ajouter**.
1. Sélectionnez **Connexion** en regard de Adobe Brand Visibility.
1. Connectez-vous à l’aide de votre compte Adobe.

#### Plans pour les équipes et les entreprises {#claude-team-and-enterprise-plans}

Un propriétaire ou un administrateur d’organisation autorisé doit d’abord ajouter le connecteur.

**Configuration de l&#39;administrateur**

1. Accédez à **Paramètres d’organisation** > **Connecteurs**.
1. Sélectionnez **Ajouter** > **Personnalisé** > **Web**.
1. Saisissez `Adobe Brand Visibility` comme nom de connecteur.
1. Saisissez l’URL du serveur Adobe Brand Visibility MCP.
1. Vérifiez les paramètres d’authentification détectés.
1. Sous **Authentification**, sélectionnez **Se connecter si nécessaire** (recommandé) ou **Se connecter maintenant**.
1. Laissez **Les en-têtes de requête** vides.
1. Sélectionnez **Ajouter**.

**Configuration d&#39;un utilisateur individuel**

1. Accédez à **Personnaliser** > **Connecteurs**.
1. Localisez Adobe Brand Visibility.
1. Sélectionnez **Connexion**.
1. Connectez-vous à l’aide de votre compte Adobe.

**Utilisation d&#39;ABV dans une conversation**

Sélectionnez le bouton **+** dans l’entrée de conversation, ouvrez **Connecteurs** et activez Adobe Brand Visibility.

### OpenAI ChatGPT {#openai-chatgpt}

Plans pris en charge : Plus, Pro, Business, Enterprise et Edu, selon le guide de configuration d’octobre 2026.

Surface prise en charge : ChatGPT sur le web.

Les actions prises en charge varient selon la formule d’abonnement. Les plans personnels peuvent ne prendre en charge que les opérations de lecture et de récupération, tandis que les plans Entreprise, Entreprise et Edu prennent en charge des actions supplémentaires qui dépendent de la configuration de l’administrateur.

#### Plans personnels — Plus et Pro {#chatgpt-personal-plans}

1. Accédez à **Paramètres** > **Applications** > **Paramètres avancés**.
1. Activez le **mode Développeur**.
1. Revenez à **Paramètres** > **Applications** et sélectionnez **Créer**.
1. Saisissez la configuration suivante :
   * Nom : `Adobe Brand Visibility`
   * Description : `Answers questions about brand visibility in AI-generated answers using Adobe Brand Visibility data.`
   * URL du serveur MCP : `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
   * Authentification : **OAuth**
1. Vérifiez que vous faites confiance à la connexion.
1. Sélectionnez **Créer**.
1. Connectez-vous à l’aide de votre compte Adobe.

#### Espaces de travail professionnels {#chatgpt-business-workspaces}

Un administrateur ou un propriétaire d’espace de travail autorisé doit créer et publier la connexion.

1. Accédez à **Paramètres Workspace** > **Applications** > **Créer**.
1. Activez **le mode Développeur** lorsque vous y êtes invité.
1. Saisissez le nom, la description, l’URL du serveur et l’authentification OAuth du connecteur.
1. Sélectionnez **Outils D&#39;Analyse**.
1. Authentifiez-vous à l’aide de votre compte Adobe.
1. Sélectionnez **Créer**.
1. Testez le brouillon de la connexion dans une nouvelle conversation.
1. Accédez à **Paramètres Workspace** > **Applications** > **Brouillons** et sélectionnez **Publier**.

Les membres de Workspace peuvent ensuite localiser Adobe Brand Visibility dans les paramètres de leurs applications et se connecter à l’aide de leurs comptes Adobe individuels.

#### Espaces de travail d’entreprise et d’édition {#chatgpt-enterprise-and-edu-workspaces}

1. Un administrateur active le **mode Développeur** sous **Paramètres Workspace** > **Autorisations et rôles** > **Données connectées**.
1. Les utilisateurs autorisés activent le **mode Développeur** dans leurs paramètres personnels.
1. Créez la connexion en utilisant la même configuration que les espaces de travail professionnels.
1. Un administrateur publie la connexion à partir des **paramètres Workspace** > **Applications** > **Brouillons**.
1. Configurez les actions autorisées et l’accès utilisateur en fonction des besoins.

>[!NOTE]
>
>Lorsque de nouvelles fonctionnalités Adobe Brand Visibility MCP seront disponibles, les **administrateurs** devront peut-être actualiser la connexion publiée sous **Paramètres Workspace** > **Applications** > **Contrôle d’action** > **Actualiser**. Les actions nouvellement découvertes peuvent nécessiter une activation explicite.

**Utilisation de Adobe Brand Visibility dans une conversation**

Démarrez une nouvelle conversation et sélectionnez Adobe Brand Visibility dans le menu Outils ou mentionnez Adobe Brand Visibility directement dans votre message.

Pour les questions de suivi nécessitant des données ABV supplémentaires, sélectionnez ou mentionnez à nouveau le connecteur si nécessaire.

### Microsoft Copilot Studio {#microsoft-copilot-studio}

Microsoft Copilot Studio vous permet de créer des agents personnalisés qui utilisent des données Adobe Brand Visibility et des actions prises en charge. Vous pouvez publier ces agents sur des canaux tels que Microsoft Teams et Microsoft 365 Copilot.

**Conditions préalables**

* Accès à Microsoft Copilot Studio.
* Autorisation de modifier un agent.
* Politiques de données Power Platform qui autorisent la connexion.

**Installation**

1. Ouvrez votre agent et accédez à **Outils**.
1. Sélectionnez **Ajouter un outil** > **Nouvel outil** > **Modèle de protocole contextuel**.
1. Entrez la commande suivante :
   * Nom du serveur : `Adobe Brand Visibility`
   * Description du serveur : `Provides insights into brand visibility in AI-generated answers, including mentions, citations, sentiment, share of voice, competitors, topics, agentic traffic, referral traffic, and tracked prompts.`
   * URL du serveur : `https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility`
1. Sélectionnez **OAuth 2.0** comme méthode d’authentification.
1. Sélectionnez **Découverte dynamique**.
1. Sélectionnez **Créer**, puis **Suivant**.
1. Sélectionnez **Créer une connexion**.
1. Connectez-vous à l’aide de votre compte Adobe.
1. Sélectionnez **Ajouter à l&#39;agent**.
1. Testez l’agent et publiez-le sur les canaux sélectionnés.

Les administrateurs peuvent désactiver les fonctionnalités qui modifient les données si un agent en lecture seule est requis.

### Copilote Microsoft 365 {#microsoft-365-copilot}

Les administrateurs et administratrices de Microsoft 365 peuvent rendre Adobe Brand Visibility disponible via un connecteur fédéré personnalisé. Les connecteurs fédérés sont conçus pour un accès en lecture seule. Si vous avez besoin d’actions d’écriture, envisagez plutôt Microsoft Copilot Studio .

**Conditions préalables**

* Autorisations d’administrateur global ou d’administrateur d’IA.
* Licences Copilote Microsoft 365.
* Accédez au Portail de développement Teams.
* Détails de la configuration OAuth à partir d’Adobe.

>[!NOTE]
>
>Contactez votre ingénieur du succès client Adobe avant de configurer cette connexion.

**Installation**

1. Ouvrez le Portail de développement Teams.
1. Accédez à **Outils** > **Enregistrement du client OAuth** > **Nouvelle connexion OAuth**.
1. Renseignez la configuration OAuth fournie par Adobe.
1. Enregistrez la configuration et copiez l’ID d’enregistrement client OAuth.
1. Dans le centre d’administration Microsoft 365, accédez à **Copilote** > **Connecteurs** > **Galerie**.
1. Sélectionnez **Créer un connecteur**.
1. Sélectionnez **Se connecter au serveur MCP**.
1. Saisissez `Adobe Brand Visibility` comme nom d&#39;affichage et l&#39;URL du serveur MCP ABV comme URL de base.
1. Saisissez l’ID d’enregistrement OAuth et enregistrez-le.
1. Utilisez **Déploiement échelonné** pour tester la connexion avant de la déployer auprès de tous les utilisateurs.

### Copilote GitHub dans Visual Studio Code {#github-copilot-vscode}

**Conditions préalables :** Version récente de Visual Studio Code avec Copilote GitHub authentifié.

1. Ouvrez la palette de commandes.
1. Exécutez **MCP : Ajouter Un Serveur**.
1. Sélectionnez **HTTP**.
1. Saisissez l&#39;URL du serveur ABV MCP.
1. Saisissez `adobe-brand-visibility` comme nom de serveur.
1. Sélectionnez la configuration **Global** ou **Workspace**.
1. Approuvez et démarrez le serveur lorsque vous y êtes invité.
1. Connectez-vous à l’aide de votre compte Adobe.
1. Ouvrez Copilot Chat en mode Agent et vérifiez que Adobe Brand Visibility apparaît dans la liste des outils.

Vous pouvez également ajouter la configuration suivante au fichier `.vscode/mcp.json` de votre espace de travail :

```json
{
  "servers": {
    "adobe-brand-visibility": {
      "type": "http",
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### Application pilote GitHub {#github-copilot-app}

1. Accédez à **Personnaliser** > **MCP** > **Ajouter un serveur personnalisé**.
1. Sélectionnez **HTTPS**.
1. Saisissez `Adobe Brand Visibility` comme titre.
1. Saisissez l’URL du serveur Adobe Brand Visibility MCP.
1. Sélectionnez **Enregistrer**.
1. Connectez-vous à l’aide de votre compte Adobe lorsque vous y êtes invité.

Pour utiliser le connecteur dans une conversation, saisissez `/` et sélectionnez **Adobe Brand Visibility**.

### Claude Code {#claude-code}

Exécutez la commande suivante dans votre terminal :

```
claude mcp add --transport http adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

Ajoutez `--scope user` pour rendre la connexion disponible pour tous les projets.

Démarrez Claude Code, saisissez `/mcp`, sélectionnez `adobe-brand-visibility` et choisissez **Authentifier** pour vous connecter à l’aide de votre compte Adobe.

### Curseur {#cursor}

Accédez à **Paramètres du curseur** > **MCP** > **Ajouter un nouveau serveur MCP**.

Vous pouvez également ajouter la configuration suivante à `~/.cursor/mcp.json` pour tous les projets ou à `.cursor/mcp.json` pour un projet spécifique :

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "url": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

Sélectionnez **Connexion** ou **Nécessite une connexion** à côté du serveur et une authentification à l’aide de votre compte Adobe.

### Codex OpenAI {#openai-codex}

Exécutez les commandes suivantes :

```
codex mcp add adobe-brand-visibility --url https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
codex mcp login adobe-brand-visibility
```

Sinon, dans l’application de bureau Codex, accédez à **Paramètres** > **Serveurs MCP** > **Ajouter un serveur**, sélectionnez **HTTP en flux continu** et saisissez l’URL du serveur MCP ABV.

### Interface de ligne de commande Gemini {#gemini-cli}

Exécutez la commande suivante :

```
gemini mcp add --transport http --scope user adobe-brand-visibility https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility
```

Démarrez l’interface de ligne de commande Gemini et exécutez :

```
/mcp auth adobe-brand-visibility
```

Authentifiez-vous à l’aide de votre compte Adobe et utilisez `/mcp` pour vérifier la connexion.

Vous pouvez également configurer le serveur dans `~/.gemini/settings.json` :

```json
{
  "mcpServers": {
    "adobe-brand-visibility": {
      "httpUrl": "https://mcp.adobeaemcloud.com/adobe/mcp/adobe-brand-visibility"
    }
  }
}
```

### Autres assistants d’IA compatibles avec MCP {#other-mcp-compatible-ai-assistants}

Pour le connecter :

1. Recherchez l’option permettant d’ajouter un serveur ou un outil MCP de connecteur personnalisé.
1. Saisissez l’URL du serveur Adobe Brand Visibility MCP.
1. Sélectionnez Authentification OAuth ou utilisez les paramètres détectés automatiquement.
1. Connectez-vous à l’aide de votre compte Adobe.

Les assistants d’IA qui ne prennent en charge que les serveurs MCP installés localement ne peuvent pas se connecter directement au serveur MCP Adobe Brand Visibility.

### Vérifier votre connexion {#verify-your-connection}

Après avoir connecté Adobe Brand Visibility à votre assistant d’IA, démarrez une conversation avec le connecteur activé et demandez :

*Avec Adobe Brand Visibility, à quelles organisations et marques ai-je accès ?*

L’assistant doit renvoyer les organisations et les marques auxquelles vous êtes autorisé à accéder.
