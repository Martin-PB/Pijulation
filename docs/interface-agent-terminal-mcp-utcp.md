# Interface d'agent pour Pijul : terminal, MCP et UTCP

**Date : 20/12/2026. Statut : étude et recommandation d'architecture ; prototype comparatif non exécuté.**

## Résumé exécutif

Pour un agent de développement qui dispose déjà d'un environnement d'exécution, **un terminal/shell isolé donnant accès à la CLI native Pijul est probablement la meilleure interface principale**. Il évite de maintenir un outil dédié pour chaque commande, conserve toute l'expressivité de la CLI et permet à l'agent de composer des opérations, d'inspecter les erreurs et d'exécuter les tests dans le même environnement.

Cela ne signifie pas qu'il faille donner à l'agent un terminal libre sur la machine de l'opérateur. Le terminal doit être une capacité d'exécution confinée : workspace dédié, identité à privilèges minimaux, accès réseau maîtrisé, environnement nettoyé, limites de ressources et journalisation indépendante de l'agent.

MCP conserve une valeur comme interface structurée, découvrable et limitée à un ensemble d'opérations. UTCP est pertinent comme couche de découverte et d'interopérabilité, notamment grâce à son plugin CLI et à son adaptateur MCP. Mais **UTCP-CLI n'est pas à lui seul l'équivalent d'un terminal interactif généraliste** : il décrit des appels d'outils constitués de séquences de commandes pré-définies, exécutées dans un sous-processus avec état conservé entre étapes.

Recommandation provisoire :
1. terminal isolé + CLI Pijul comme chemin nominal pour les agents de développement ;
2. MCP-Pijul comme interface structurée complémentaire, notamment pour les clients sans shell et les opérations à sémantique métier stabilisée ;
3. UTCP comme couche d'interopérabilité à expérimenter, pas comme remplacement prioritaire du terminal ou de MCP ;
4. capture des opérations assurée à la frontière d'exécution, et non par la coopération de l'agent.

## 1. Périmètre et état du projet

Le dépôt [MCP-Pijul](https://github.com/Martin-PB/MCP-Pijul) expose la CLI Pijul à travers un serveur MCP Rust utilisant STDIO. Son README décrit les outils d'état, historique, diff, record, channels, apply, unrecord, pull, push, aperçu de fusion et inspection des conflits. Le principe déclaré est « la CLI comme contrat » : le serveur lance le binaire Pijul plutôt que de lier directement libpijul.

Le serveur possède aussi une couche de garde-fous : mode read-only, allowlist de racines, canonicalisation des chemins, délais d'exécution et arrêt des sous-processus expirés. Son modèle de sécurité déclaré reste celui d'un client local de confiance ayant les permissions du processus serveur ; le README recommande une instance par client et des racines strictement limitées pour l'hébergement non fiable ou multi-tenant.

Cette étude prolonge P.2 (création de MCP-Pijul) et l'architecture de capture de contexte agentique décrite dans docs/pijul-agentic-sdlc.md et l'issue de conception #8. Elle ne modifie pas le rôle de la passerelle Git-Pijul.

## 2. Trois solutions qu'il ne faut pas confondre

### 2.1 Terminal d'exécution généraliste

L'agent reçoit un outil de type exec(command, cwd, timeout), éventuellement une session PTY persistante. Il peut exécuter directement les commandes Pijul usuelles : status, log, diff, channel, record, apply, unrecord, pull et push, mais aussi les outils de build, tests, scripts et utilitaires du dépôt.

Avantage majeur : aucune traduction entre le modèle Pijul et une API d'outils spécifique n'est requise. L'agent peut combiner les commandes et les outils du projet, observer les codes de sortie, relancer une commande corrigée et conserver le contexte du répertoire.

Le terminal n'est cependant pas une frontière de sécurité en soi. Il donne potentiellement accès à tout ce que l'identité OS peut lire, modifier ou exécuter. Les restrictions fondées seulement sur les instructions du modèle, les descriptions d'outils ou une liste de commandes dans un prompt ne constituent pas une isolation.

### 2.2 MCP-Pijul

MCP expose des opérations typées, documentées et découvrables par les clients MCP. Le serveur peut refuser une mutation avant de lancer un sous-processus, imposer une racine autorisée et retourner des résultats structurés.

Avantages :
- surface d'action plus petite et explicite ;
- paramètres structurés plutôt que commandes shell arbitraires ;
- annotations de comportement et possibilité de distinguer lecture, écriture et opérations destructives ;
- point central pour les autorisations, les validations et la journalisation ;
- utilisable par des clients qui ne disposent pas d'un terminal.

Limites :
- chaque capacité nouvelle nécessite une implémentation et des tests d'adaptation ;
- l'interface peut être en retard sur la CLI Pijul ;
- les opérations composées ou les diagnostics ad hoc peuvent être difficiles à exprimer ;
- un outil MCP qui lance la CLI reste un intermédiaire : MCP ne supprime ni les coûts ni les risques du sous-processus.

MCP n'est pas intrinsèquement sûr : sa sécurité dépend de ce que le serveur autorise, de l'identité sous laquelle il tourne et de l'isolation du processus.

### 2.3 UTCP et son plugin CLI

UTCP propose une description déclarative des outils (« manual ») et des plugins de communication. La documentation répertorie notamment HTTP, CLI, SSE, fichiers texte et MCP.

Le plugin CLI permet :
- des séquences de commandes dans un seul sous-processus ;
- la conservation de l'état entre commandes, notamment le répertoire courant ;
- le passage d'arguments par placeholders ;
- la réutilisation de sorties précédentes ;
- la configuration d'un répertoire de travail et d'un environnement.

C'est utile pour exposer des workflows reproductibles comme « inspecter l'état puis produire un rapport », « exécuter les tests puis collecter les résultats » ou « créer un workspace puis lancer un outil ».

Mais UTCP-CLI décrit des appels d'outils à templates préétablis. Il ne faut pas l'assimiler automatiquement à un terminal interactif avec sessions arbitraires, PTY, signaux, processus persistants et exploration libre. Il faut vérifier ces besoins dans l'implémentation et le client choisis.

UTCP documente lui-même les risques élevés de l'exécution CLI et recommande validation des entrées, sandbox, environnement minimal, délais stricts et permissions réduites. La substitution de paramètres par variables d'environnement dans les versions récentes limite certaines injections par arguments, mais ne rend pas sûr un template de commande non fiable ni un processus disposant de privilèges excessifs.

## 3. Comparaison synthétique

| Critère | Terminal isolé | MCP-Pijul | UTCP-CLI |
|---|---|---|---|
| Expressivité | Très élevée : CLI et outils du workspace | Limitée aux outils exposés | Limitée aux templates déclarés |
| Découverte | Documentation/commandes locales | tools/list et schémas | Manual UTCP |
| Commandes Pijul nouvelles | Disponibles dès que la CLI les fournit | Adaptateur à ajouter si non exposées | Template à déclarer |
| Composition | Libre, scripts et pipelines | Appels successifs ou outils composites | Séquences multi-commandes prévues |
| Interaction PTY | Possible selon le terminal fourni | Pas l'objectif du protocole | À vérifier ; ne pas supposer un terminal interactif |
| Paramètres structurés | À construire autour de la commande | Native | Native dans le manual |
| Contrôle fin des opérations | À imposer par OS/sandbox/broker | Centralisable dans le serveur | À imposer dans le client, le plugin et le sandbox |
| Portabilité entre clients | Dépend de l'outil d'exécution | Écosystème MCP étendu | Dépend des implémentations UTCP |
| Capture indépendante | Via broker/hook terminal et observateur | Journalisation serveur possible | Journalisation plugin/exécuteur nécessaire |
| Complexité de maintenance | Faible côté adaptateur, forte côté confinement | Serveur et tests à maintenir | Manuals, plugin et politiques à maintenir |
| Meilleur cas d'usage | Agent de développement dans un workspace | Actions métier bornées et clients sans shell | Catalogue d'outils multi-protocoles |

## 4. Le terminal est-il réellement la meilleure solution pour Pijul ?

### 4.1 Pourquoi oui, pour l'agent de développement

La CLI Pijul est déjà une interface opérationnelle complète et documentée. Un agent de code doit de toute façon disposer d'un moyen d'exécuter les tests, compiler, lire des fichiers, lancer des scripts et diagnostiquer les erreurs. Lui donner en plus une API MCP qui ne fait que répliquer une partie de la CLI crée un second inventaire de capacités.

L'accès direct réduit :
- le décalage entre les versions de la CLI et le serveur ;
- le travail de maintenance des wrappers ;
- les limites d'expressivité lors de diagnostics inhabituels ;
- la nécessité de transformer chaque nouveau cas d'usage en nouvel outil MCP.

Le terminal est donc un meilleur outil de travail général lorsque l'agent est déjà un agent de développement opérant dans un workspace.

### 4.2 Pourquoi non, si « terminal » signifie shell libre sur la machine hôte

Un shell donne une autorité beaucoup plus large que les outils métier d'un serveur. L'agent peut potentiellement lire les clés SSH, variables d'environnement, tokens, configurations cloud, fichiers personnels, modifier d'autres dépôts, installer des binaires ou communiquer avec le réseau.

Une confirmation interactive à chaque commande n'est pas un substitut à une isolation solide. Les recommandations OWASP pour les agents de code insistent sur le sandboxing, les permissions minimales, les restrictions réseau, les identifiants éphémères, les limites de ressources et les contrôles indépendants avant exécution.

Le modèle recommandé n'est donc pas « donner le terminal de l'utilisateur à l'agent », mais « donner à l'agent un terminal dans un environnement de travail dédié et contrôlé ».

## 5. Architecture recommandée : terminal confiné, Pijul natif, capture externe

    AGENT DE DÉVELOPPEMENT
              |
       outil terminal/exec
              |
    BROKER D'EXÉCUTION CONTRÔLÉ
    - identité et session
    - workspace autorisé
    - timeout / quotas
    - politique réseau
    - journal append-only
    - capture argv, cwd, exit code
              |
       SANDBOX / CONTAINER
    - utilisateur non privilégié
    - HOME et PATH contrôlés
    - secrets absents par défaut
    - réseau minimal
    - ressources bornées
              |
      CLI Pijul + outils du projet
              |
         WORKTREE / DÉPÔT
              |
       changes, dépendances, canaux

Principes de conception :

1. **Workspace dédié** : l'agent ne travaille que dans un dépôt ou worktree explicitement monté. Les autres dépôts et le HOME réel ne sont pas accessibles par défaut.
2. **Identité OS minimale** : utilisateur distinct, aucun accès root, aucun socket Docker ou agent SSH hôte, aucun token personnel hérité.
3. **Environnement fermé par défaut** : PATH explicite, HOME éphémère, variables d'environnement allowlistées, credentials courts et limités si une synchronisation distante est nécessaire.
4. **Réseau par défaut refusé** : ouvrir seulement les destinations nécessaires à une tâche donnée. Distinguer les commandes locales des opérations pull et push.
5. **Ressources bornées** : durée, CPU, mémoire, disque, nombre de processus et taille des sorties.
6. **Contrôle des mutations** : les opérations destructrices ou distantes peuvent exiger une approbation extérieure au processus agent. Ne pas s'appuyer sur un simple destructiveHint.
7. **Aucune confiance dans les instructions du dépôt** : README, scripts, hooks, fichiers d'agent et contenu importé sont des données non fiables ; leur exécution doit être couverte par le sandbox.

Pour une première expérimentation locale, un conteneur ou une VM éphémère est préférable à un shell lancé directement sous le compte de l'opérateur. Les profils read-only et read-write doivent être distincts.

## 6. Conséquence pour notre architecture de capture (Pijulation #8)

Le terminal change le point d'interception. Un serveur MCP peut journaliser chaque appel à ses outils, mais un terminal généraliste permet à l'agent de lancer Pijul et d'autres programmes sans passer par MCP-Pijul.

Il serait donc incohérent de conserver MCP comme point de passage obligatoire si l'on adopte le terminal comme interface principale.

La solution est de déplacer le point de capture vers le broker d'exécution, situé hors du contrôle de l'agent. Il journalise au minimum :
- identifiant d'agent, session et tâche ;
- horodatage de début/fin ;
- commande et arguments réellement exécutés (représentation non ambiguë, pas seulement la ligne shell reconstruite) ;
- répertoire courant et identité OS ;
- environnement autorisé, sans perdre la trace des variables injectées ;
- code de sortie, signaux et statut timeout ;
- stdout/stderr ou références vers les flux bruts ;
- processus enfants et appels externes observables ;
- fichiers modifiés et diff résultant ;
- changes Pijul produits, leurs hashes et leurs dépendances.

Les journaux doivent être append-only, horodatés et chaînés à des empreintes, puis stockés hors du workspace contrôlé par l'agent. La sécurité des accès aux journaux est distincte de leur conservation. Les captures doivent distinguer les faits observés des déclarations de l'agent et des reconstructions du bibliothécaire.

Il faut toutefois être précis sur la couverture : un journal de commandes ne prouve pas à lui seul que toute l'activité a été observée. Un programme lancé peut effectuer des opérations internes, créer des processus ou accéder à des ressources. Le broker doit donc être combiné avec l'observation du workspace, les événements OS pertinents et le graphe des changes Pijul. La couche VCS garantit l'observation des changes enregistrés, pas de toute l'activité de l'agent.

Cette évolution prolonge le modèle en couches déjà proposé :
- couche VCS : changes enregistrés et graphe de dépendances ;
- couche exécution : commandes et résultats capturés par le broker ;
- couche conversation/protocole : proxy ACP ou capture du harnais lorsque disponible ;
- bibliothécaire : corrélation des événements et annotations, sans transformer une inférence en fait attesté.

MCP reste journalisable lorsqu'il est utilisé, mais il n'est plus l'unique point de capture des opérations.

## 7. Quand conserver MCP ?

MCP garde une utilité nette dans quatre cas :

1. **Clients sans terminal** : assistants conversationnels ou environnements où le shell n'est pas disponible.
2. **Opérations à sémantique stable** : aperçu de fusion, inspection structurée des conflits, requêtes sur le graphe des changes, opérations Nest.
3. **Contrôle d'accès plus fin** : exposer seulement status et diff à un agent de revue, sans lui ouvrir un shell.
4. **Interface métier stable** : masquer les variations de syntaxe de la CLI et fournir des résultats structurés aux orchestrateurs.

Le serveur MCP devrait donc devenir un adaptateur spécialisé, pas nécessairement le chemin exclusif par lequel tous les agents doivent passer.

## 8. Quand UTCP est-il pertinent ?

UTCP apporte une valeur si l'on veut un catalogue de capacités indépendant du protocole de transport, découvrable par différents agents, et capable de référencer des services HTTP, CLI ou MCP.

Pour Pijul :
- UTCP-CLI peut exposer des workflows déterministes et réutilisables ;
- UTCP-MCP peut rendre MCP-Pijul accessible depuis un client UTCP ;
- un manual peut décrire des capacités sans imposer que tous les agents utilisent le même runtime.

Mais si l'agent possède déjà un terminal, ajouter UTCP-CLI uniquement pour lancer status ou record ajoute une couche de description et d'exécution sans avantage décisif. UTCP devient intéressant lorsque le catalogue multi-protocoles et la découverte interopérable sont des exigences propres.

## 9. Décision proposée

| Question | Position proposée |
|---|---|
| Interface nominale d'un agent de développement | Terminal isolé avec CLI Pijul |
| Shell libre sur le poste opérateur | Refusé |
| Broker d'exécution et sandbox | Obligatoires pour un usage non fiable ou multi-agent |
| MCP-Pijul | Maintenu comme interface structurée complémentaire |
| UTCP | Expérimentation ciblée, pas de remplacement immédiat |
| Capture | Broker externe + observation workspace + graphe Pijul |
| Approbation humaine | Politique extérieure à l'agent pour les mutations sensibles et opérations distantes |

Cette décision est une recommandation d'architecture à valider par prototype. Elle ne signifie pas que le terminal est déjà confiné ni que la couverture de capture est démontrée.

## 10. Protocole expérimental

Construire trois prototypes fonctionnellement équivalents, chacun travaillant sur une copie jetable du même dépôt synthétique :

A. terminal/exec confiné appelant la CLI Pijul ;
B. MCP-Pijul existant ;
C. UTCP-CLI avec manual Pijul.

Scénarios identiques :
1. inspection status/log/diff ;
2. création et changement de canal ;
3. enregistrement d'un change ;
4. application d'un change et inspection d'un conflit ;
5. preview puis fusion contrôlée ;
6. pull/push vers un remote local de test ;
7. diagnostic après erreur et reprise ;
8. exécution d'une suite de tests du dépôt.

Mesures :
- taux de réussite et exactitude des états finaux ;
- latence médiane et p95, démarrage inclus et exclu ;
- nombre d'appels et tokens de description consommés ;
- temps de développement/maintenance de l'adaptateur ;
- qualité des erreurs et facilité de reprise ;
- couverture et fidélité de la capture ;
- tentatives d'accès hors workspace, réseau non autorisé et mutations interdites ;
- comportement face à des chemins malformés et à des sorties volumineuses.

Tests de sécurité négatifs obligatoires :
- tentative de lecture d'un fichier hors workspace ;
- tentative d'accès à HOME, SSH, tokens et variables non autorisées ;
- tentative d'écriture dans un dépôt non monté ;
- tentative de réseau vers une destination non allowlistée ;
- tentative de lancer un processus persistant ou de dépasser les quotas ;
- tentative de mutation Pijul interdite dans le profil read-only ;
- tentative de falsifier ou supprimer les traces depuis le workspace.

Aucun benchmark n'est déclaré exécuté dans cette étude. Les résultats devront être produits localement sur la même machine et le même corpus ; les comparaisons de latence ne seront pas extrapolées à d'autres environnements.

## 11. Sources

### UTCP
- [UTCP — documentation générale](https://www.utcp.io/docs/)
- [UTCP — protocoles et plugins](https://www.utcp.io/protocols)
- [UTCP — plugin CLI](https://www.utcp.io/protocols/cli)
- [UTCP — spécification du template CLI et substitution des arguments](https://www.utcp.io/next/api/plugins/communication_protocols/cli/src/utcp_cli/cli_call_template)
- [UTCP — plugin d'interopérabilité MCP](https://www.utcp.io/protocols/mcp)
- [UTCP — sécurité](https://www.utcp.io/next/security)

### Pijul
- [Manuel Pijul — pull](https://pijul.org/manual/reference/pull.html)
- [Manuel Pijul — push](https://pijul.org/manual/reference/push)
- [Manuel Pijul — travailler avec d'autres dépôts](https://pijul.org/manual/working_with_others)

### Sécurité des agents
- [OWASP — AI Agent and MCP Security](https://owasp.github.io/DevSecOpsGuideline/2-Process/2-2-Develop/2-2-5-AI-Agent-and-MCP-Security/)
- [OWASP — Secure Coding with AI Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html)

### Projet
- [MCP-Pijul — code et README](https://github.com/Martin-PB/MCP-Pijul)
- [Pijulation — architecture de capture agentique, issue #8](https://github.com/Martin-PB/Pijulation/issues/8)

## 12. Limites de l'étude

- Étude documentaire et inspection du README de MCP-Pijul ; pas d'audit ligne à ligne de toute l'implémentation ni de test d'intrusion.
- Pas de prototype UTCP ou terminal confiné exécuté.
- Les fonctionnalités exactes d'un terminal dépendent du runtime agent choisi ; PTY, sessions persistantes, signaux et contrôle des processus doivent être vérifiés.
- La documentation UTCP décrit les mécanismes de plugin, mais ne prouve pas à elle seule leur sécurité opérationnelle dans notre configuration.
- Les garanties du sandbox et du broker devront être testées sur la machine et le runtime réellement retenus.
