# Matrice comparative des systèmes de gestion de versions

**État de la recherche : 13 décembre 2026**  
**Périmètre :** systèmes de contrôle de versions (VCS), architectures de dépôt à grande échelle, monorepos et développement parallèle par agents IA.  
**Objet :** établir une base de comparaison fonctionnelle et quantitative pour orienter le développement de l'écosystème Pijul.  
**Statut des données :** les performances publiées ne sont pas toutes comparables. Chaque chiffre est accompagné de son contexte et de son niveau de confiance.

> **Conclusion exécutive.** Pijul dispose d'un différenciateur algorithmique réel — la commutation des patches et la gestion explicite des dépendances/conflits — ainsi que de clones partiels. En revanche, les sources publiques ne démontrent pas que son implémentation actuelle atteint les performances opérationnelles de Scion, Sapling/Mononoke ou Piper sur des monorepos industriels. Le principal écart n'est pas nécessairement dans la théorie des changements : il se situe dans l'architecture de service, la matérialisation des workspaces, les index, le cache, l'observabilité et les mesures reproductibles. Il faut donc préserver le modèle natif de Pijul et mesurer avant de réécrire.

## 1. Méthode et légende

Cette matrice distingue quatre types d'information :

- **Oui** : capacité documentée et disponible dans le produit considéré.
- **Partiel** : capacité existante, mais limitée, indirecte, ou qui dépend d'une configuration/architecture complémentaire.
- **Non / N.A.** : capacité absente par conception ou non revendiquée.
- **ND** : information publique insuffisante ; ne pas transformer une absence de documentation en preuve d'absence.

Les systèmes comparés ne sont pas tous de même nature :
- **VCS** : Git, Mercurial, Pijul, Darcs, Jujutsu, Fossil, Perforce Helix Core, Unity Version Control (ex-Plastic SCM), Scion.
- **Écosystèmes/architectures** : Sapling + Mononoke + EdenFS, Google Piper. Ils doivent être évalués comme une pile cohérente, pas comme un simple exécutable CLI.

La comparaison est fonctionnelle et architecturale. Elle ne constitue pas un classement universel : le meilleur choix dépend de la taille du dépôt, de la fréquence des écritures, du niveau de parallélisme, de la connectivité, des fichiers binaires, des exigences d'audit et du coût d'exploitation.

## 2. Matrice fonctionnelle

| Capacité | Git | Pijul | Scion (Anthropic) | Sapling + Mononoke + EdenFS | Google Piper | Mercurial seul | Jujutsu | Darcs | Perforce Helix Core | Unity Version Control |
|---|---|---|---|---|---|---|---|---|---|---|
| Modèle natif | DAG de commits/arbres | Patches + dépendances causales | Changesets + blobs/arbres dérivés | Commits/changelog Sapling, serveur Mononoke | VCS centralisé interne | DAG de changesets | Opérations/commits sur modèle de changements, souvent backend Git | Patches commutables (théorie Darcs) | Changesets centralisés | Changesets centralisés/distribués |
| Décentralisé / travail hors ligne | Oui | Oui | Non, clients conçus online | Partiel : client historiquement distribué, architecture à l'échelle client-serveur | Non, centralisé | Oui | Oui en local, selon backend | Oui | Client-serveur | Hybride |
| Identité des changements conservée lors d'une intégration | Partiel : cherry-pick/rebase créent des commits | Oui, identité du patch préservée | Changeset immuable | Identité de commit | Modèle interne | Identité des changesets | Opérations de réécriture possibles, mais modèle plus flexible | Oui | Changesets | Changesets |
| Commutation mathématique des changements indépendants | Non garantie par le modèle Git | Oui, propriété centrale | Pas le mécanisme central documenté | Non revendiquée comme propriété centrale | ND | Non revendiquée | Non revendiquée | Oui, mais complexité historique corrigée partiellement dans Darcs 2 | Non revendiquée | Non revendiquée |
| Dépendances explicites entre changements | Parents du DAG | Oui, graphe de dépendances de patches | Parents de changesets | DAG/changelog | Historique central | DAG | Graphe de commits/opérations | Oui | Historique de changesets | Historique de changesets |
| Conflits conservés comme état de l'historique | Partiel : conflits de merge matérialisés dans le working tree/index, puis commit de merge | Oui, conflits représentés dans le graphe et résolus par patch | Gestion des merges, détails d'implémentation propriétaires | Merge/conflict workflow | Outils internes | Résolution de merge | Oui, conflits peuvent rester dans l'état de travail | Oui | Merge + verrouillage selon cas | Merge + verrouillage selon cas |
| Fusion répétable sans réécrire l'identité des changements | Partiel | Oui, propriété mise en avant | ND | Partiel | ND | Partiel | Partiel | Oui | ND | ND |
| Clone / récupération partielle | Oui (shallow, partial, sparse) | Oui (sous-ensemble de patches et dépendances ; clone par chemin) | Oui, sparse et à la demande | Oui (selective pull, remotefilelog, lazy trees/commits) | Oui, accès par vues/client interne | Extensions et shallow/streaming selon serveur | Oui via backend Git et working copy partielle selon cas | Workspace/views | Streams/workspaces | Workspaces |
| Matérialisation des fichiers à la demande | Via sparse checkout/FS externes, pas cœur Git | Pas de virtual checkout complet documenté | Oui, virtualized checkout | Oui, EdenFS | Intégré à l'écosystème interne | Extensions | Pas un service VFS natif général | Workspace client, mécanismes spécifiques | Workspace local |
| API serveur pour diff, historique, blame, merge, contenu | Partiel : Git protocol + APIs d'hébergeurs | CLI/remotes ; API serveur générale à développer | Oui, principe central | Oui, services Mononoke | Oui, interne | Serveur de base + extensions | Principalement CLI/lib, serveur non central | Réseau Darcs | Oui | Oui |
| Stockage adressé par contenu | Oui, objets Git | Oui, hashes des patches/objets | Oui, blobs/trees adressés par contenu | Oui, objets/chunks | ND | Oui, objets Mercurial | Hérite du backend ou stockage natif jj | Oui, patches | Modèle serveur propriétaire | Modèle serveur propriétaire |
| Cache multi-niveaux et mutualisation entre jobs | Externe / miroir / cache CI | Pas de pile publique équivalente documentée | Oui, daemon local + caches régionaux + serveurs | Oui, architecture de cache et services | Oui, infrastructure interne | Externe/extension | Dépend du backend | Cache local | Proxy/edge selon déploiement | Cloud/on-prem selon offre |
| Index dérivés calculés indépendamment | Partiel (commit-graph, multi-pack-index, etc.) | À étudier/étendre | Oui, derived data calculées eager/on-demand | Oui, index et derived data serveur | Oui, interne | Oui, revlogs/index | Oui, index de working copy/backend | ND | Oui, serveur | Oui, serveur |
| Écritures incrémentales sans verrou global | Pas garanti à l'échelle du serveur | Écritures distribuées ; service agent-scale à construire | Oui, objectif central (changeset puis ref CAS) | Oui, serveur optimisé | Oui, service distribué | Oui côté DVCS, limites serveur | Oui en local | Oui | Transactions/coordination serveur | Transactions/coordination serveur |
| Monorepos de dizaines de millions de fichiers | Possible avec architecture/optimisations, mais pas la cible native universelle | Partiel : mécanismes prometteurs, capacité industrielle à démontrer | Oui, conçu pour ce cas | Oui, documenté | Oui, éprouvé à très grande échelle | Partiel seul | Partiel, backend Git et outils complémentaires | Non recommandé pour cette échelle | Oui, conçu pour grands dépôts | Oui, orienté grands fichiers/projets |
| Gros fichiers et binaires | LFS/externe | Diff binaire rsync-like, limites documentées ; locking à considérer | Blob storage ; détails propriétaires | Stockage/FS optimisés | Interne | LFS/extensions | Backend Git/LFS | Limité | Très bon, locking | Très bon, locking |
| Verrouillage de fichiers | Non natif (LFS lock) | Pas natif généralisé | Non central | Workflows complémentaires | ND | Non natif | Non natif | Non natif | Oui | Oui |
| Permissions fines par répertoire | Hors VCS, via hébergeur/FS | À construire dans service/hosting | Oui, IAM par dépôt/répertoire annoncé | À traiter dans la pile de service | Oui, ACL internes | Hors VCS | Hors VCS | Hors VCS | Oui | Oui |
| Audit / provenance des changements | Oui, mais historique réécrivable | Forte identité de patch et signatures ; enrichissement provenance à construire | Changesets immuables + IAM/review séparés | Commits durables et commit cloud | Historique interne | Oui | Évolutif, opérations amendables | Oui | Historique central | Historique central |
| Maturité et écosystème | Très élevé | Plus faible, 1.0 beta documentée | Interne, non distribuée au public | Élevée chez Meta, OSS partiel | Interne à Google | Élevé | Croissant | Faible/niche | Élevé entreprise | Élevé jeu/industrie |
| Open source | Oui (GPL-2.0-or-later) | Oui (GPL-2.0-or-later) | Non publié par Anthropic | Oui, mais export incomplet de certaines briques | Non | Oui (GPL-2.0-or-later) | Oui (Apache-2.0) | Non | Client/outillage selon composants ; service commercial | Non, produit commercial |

### Complément : Fossil, Subversion et Git LFS

Ces outils ne sont pas tous des concurrents directs de Pijul, mais ils couvrent des besoins importants de gestion de versions.

| Capacité | Fossil SCM | Apache Subversion (SVN) | Git LFS |
|---|---|---|---|
| Modèle | DVCS intégré : dépôts SQLite, historique, tickets, wiki et interface web | VCS centralisé à révisions globales | Extension de Git pour externaliser les gros objets |
| Travail hors connexion | Oui, clone local | Limité : travail sur working copy, opérations serveur pour l'historique et commit | Oui pour les opérations locales, objets LFS distants selon disponibilité |
| Branches / merges | Branches et merges | Branches par copie de chemins, merges suivis | Hérite de Git |
| Gros binaires | Stockage versionné intégré, sans verrouillage spécialisé comparable à Perforce | Binaire versionné, locking possible via mécanismes SVN | Objet lourd stocké dans un serveur LFS, pointeur dans Git |
| Checkout partiel / virtuel | Pas d'équivalent à EdenFS documenté | Sparse checkout via depth/paths, pas VFS à la demande natif | Dépend de Git ; téléchargement LFS différé possible |
| Serveur / API | Serveur intégré et interface web | Serveur central mature | Serveur LFS séparé ou intégré à l'hébergeur |
| Monorepo agent-scale | Pas de preuve publique d'échelle équivalente à Scion/Piper | Pas la cible d'architecture agent-scale | Ne résout pas à lui seul les coûts de l'historique Git |
| Licence | Domaine public (SQLite) / BSD-like selon composants et version ; vérifier la distribution retenue | Apache-2.0 | MIT pour Git LFS |

SVN reste pertinent pour les organisations qui veulent un serveur central, des permissions par chemin et un workflow simple, mais son modèle de révisions globales ne fournit pas la même autonomie distribuée que Pijul. Fossil propose une suite intégrée remarquable pour les petits et moyens projets, mais aucune preuve publique ne le place dans la catégorie de Scion, Mononoke ou Piper pour les monorepos massifs. Git LFS est une extension de stockage, pas un VCS indépendant ni une solution complète de monorepo.

### Lecture de la matrice

1. **Pijul est le seul de cette sélection dont le modèle revendique explicitement la commutation mathématique des changements.** C'est un différenciateur de sémantique et de collaboration, pas une preuve de débit supérieur.
2. **Scion, Sapling/Mononoke et Piper sont les références d'architecture à grande échelle.** Leur avance documentée porte surtout sur le serveur, les données partielles, le cache, les index et la virtualisation.
3. **Git reste le socle le plus universel** et dispose déjà de sparse/partial clone, commit-graph, multi-pack-index et d'un écosystème massif. Il ne faut donc pas comparer Pijul à un Git sans optimisations.
4. **Jujutsu et GitButler améliorent l'ergonomie des changements et du travail agentique**, mais ne sont pas des architectures de monorepo serveur équivalentes à Scion.
5. **Perforce et Unity Version Control sont importants pour les gros binaires et le verrouillage**, domaines où Pijul ne doit pas prétendre être déjà équivalent.

## 3. Architecture : ce que les systèmes à grande échelle ont réellement en commun

| Fonction architecturale | Scion | Sapling / Mononoke / EdenFS | Piper | État Pijul | Écart prioritaire |
|---|---|---|---|---|---|
| Source de vérité immuable | Changesets + blobs | Commits/objets et Bonsai côté Mononoke | Historique central | Patches signés/identifiés | Préserver le patch comme vérité |
| Données distribuées | Spanner + blob/cloud storage | Backends SQL, fichiers, S3 dans OSS ; infrastructure interne plus riche | Stockage Google interne | Nest : DB répliquée et réplication de dépôts documentées historiquement | Cartographier précisément l'état actuel du Nest et libpijul |
| Objets adressés par contenu | Oui | Oui | ND | Oui | Vérifier les garanties exactes, formats et coûts |
| Caches hiérarchisés | daemon local → cache régional → serveurs | Caches/services de données et VFS | Infrastructure interne | Pas de démonstration publique équivalente | Prototype cache local/partagé |
| Calcul incrémental | Changesets incrémentaux | Index et derived data | Index internes | Dépend des algorithmes actuels | Profilage des chemins chauds |
| Historique/blame sans checkout | API serveur | Services serveur | Services internes | CLI/repo local principalement | API read-only native |
| Checkout virtuel | Oui | Oui, EdenFS | Clients/outils internes | Pas d'équivalent complet démontré | Workspace virtuel |
| Contrôle d'accès | IAM riche, répertoire | Pile serveur | ACL internes | Nest/hosting à auditer | Permissions par opération et chemin |
| Résilience opérationnelle | Simulation hermétique, fuzzing, rate limits, télémétrie | Système de production mature | Infrastructure interne | Tests de base existants, chantier à poursuivre | Bench + fault injection + observabilité |

**Précaution sur Mononoke :** le dépôt open source de Meta indique explicitement que l'export public omet des fonctions présentes dans l'infrastructure interne (notamment support Thrift, bascule MySQL et intégration CacheLib). Il ne faut pas assimiler le dépôt public à la pile de production de Meta.

**Précaution sur Piper :** les chiffres publics décrivent une infrastructure interne à Google, pas un logiciel téléchargeable ni une architecture reproductible à l'identique.

## 4. Données de performance publiées

### 4.1. Scion d'Anthropic — chiffres industriels annoncés

Anthropic publie les ordres de grandeur suivants dans son article du 13 octobre 2026, mis à jour le 15 octobre :

| Mesure | Résultat annoncé | Nature de la mesure | Fiabilité / limite |
|---|---:|---|---|
| Historique de la branche principale | Presque 100 GB | Taille du dépôt | Déclaration de l'opérateur |
| Working copy compressée | Plus de 25 GB | Taille | Déclaration de l'opérateur |
| Checkouts CI | Environ 25 millions/jour | Volume | Déclaration de l'opérateur |
| Changements intégrés | ~2 500/j en mai ; >30 000/j annoncé en septembre | Débit de production | Série interne ; le graphique montre notamment un pic de 30 401 le 9 septembre, pas une moyenne journalière constante |
| Hit rate des caches | >99 % à chaque étage | Cache | Mesure interne, distribution détaillée non publiée |
| Empreinte infrastructure Scion | 200 fois plus petite que l'ancienne infrastructure de miroirs Git (CPU + mémoire) | Comparaison interne | Périmètre et méthode de normalisation non détaillés |
| Temps de checkout CI/recherche | Environ 100 fois plus rapide, secondes au lieu de minutes | Comparaison interne | Workload et percentiles non publiés |
| Capacité CPU CI | Gain de 25 % | Impact de capacité | Attribution interne |
| Équipe / migration | 7 personnes ; migration complète en 5 mois | Délai de réalisation | Retour d'expérience, pas benchmark |

**Interprétation :** ce sont des résultats industriels très significatifs, mais non des benchmarks indépendants. Anthropic ne publie pas les distributions p50/p95/p99, la configuration exacte de l'ancien Git, le coût cloud total, ni un protocole permettant de reproduire ces chiffres. Ils prouvent que l'architecture fonctionne à cette échelle chez Anthropic ; ils ne prouvent pas qu'un autre VCS obtiendrait automatiquement les mêmes ratios.

### 4.2. Pijul — benchmarks publiés par le mainteneur

La publication « Announcing Pijul 1.0 beta » (janvier 2022) décrit des mesures réalisées sur un Intel Xeon E3 v5, 4 cœurs physiques (8 avec Hyper-Threading), 2,80–3,70 GHz, RAM non limitante, avec Zstandard 1.4.9.

| Dépôt / test | Volume documenté | Résultat / observation | Ce que cela permet de conclure |
|---|---:|---|---|
| Vim : import Git vers Pijul | 15 138 commits | La quasi-totalité des opérations record/apply est présentée en histogrammes ; un commit exceptionnel a pris 5 min 16 s à importer à cause d'un énorme fichier de dictionnaire | Mesure utile de l'import historique, pas du checkout ni d'un merge natif |
| Ruby : import Git vers Pijul | 70 859 commits | Trois commits atypiques : record ~25 s / apply ~408 s ; record ~190 s / apply ~36,5 s ; record >100 s / apply ~8 s, associés à de très gros diffs | Les très gros changements peuvent coûter cher ; moyenne seule trompeuse |
| CPython : import Git vers Pijul | 52 664 commits, import arrêté à ce stade | 913 opérations record >5 s (1,7 %). Un cas à 48,7 s a recalculé le diff de 3 706 fichiers alors que le commit ne changeait apparemment aucun fichier | Les changements de channel et le recalcul du working tree sont un hotspot identifié |
| Sanakirja : opérations clé-valeur | 1 à 10 millions de couples (u64,u64) | Le mainteneur annonce 20–50 % plus rapide que LMDB sur son workload de graphe | Benchmark de la base embarquée, pas du VCS complet |

Limites :
- résultats publiés en 2022, à revalider sur les versions actuelles ;
- import Git historique, qui parcourt le DAG et crée des patches, et non comparaison équivalente de commandes utilisateur ;
- matériel ancien et méthode de compilation spécifique ;
- pas de comparaison contrôlée Git/Pijul sur le même workload ;
- pas de benchmark public identifié sur checkout partiel, clone froid/chaud, merge de centaines d'agents, mémoire d'un monorepo géant ou latence serveur ;
- le mainteneur lui-même conclut que les grands monorepos d'entreprise restent une autre question et que les clones partiels, la commutation et les dépôts multi-racines sont des pistes à explorer.

### 4.3. Sapling / Mononoke / EdenFS et Google Piper

| Système | Données publiques | Nature | Limite |
|---|---|---|---|
| Sapling | Prise en charge annoncée de monorepos de dizaines de millions de fichiers et commits et de dizaines de milliers de contributeurs | Capacité industrielle documentée | Pas de benchmark de latence directement comparable à Pijul |
| Mononoke | Conçu pour des milliers de commits/heure sur des millions de fichiers | Cible architecturale du projet | Le dépôt OSS est incomplet par rapport à la production Meta |
| Piper | Plus de 80 TB de contenu/métadonnées ; environ 50 000 ingénieurs ; 60 000–70 000 commits par journée de travail | Échelle de production Google, documentée dans *Software Engineering at Google* | Infrastructure interne, pas un benchmark reproductible |

### 4.4. Benchmark de Scion indépendant / implémentations tierces : ne pas confondre

Il existe des projets publics nommés Scion ou inspirés de l'article d'Anthropic. Ils ne sont **pas** le code source du Scion d'Anthropic.

Une implémentation indépendante publiée par OpenCSG présente par exemple des microbenchmarks sur Apple M5 : 99,5 % de cache hits dans un scénario de 200 clients et 20 000 objets, 1,53 million d'objets/s en lots de 64 sur un nœud, 164 000 requêtes/s pour une requête par objet, et un checkout de 100 000 fichiers en 5,3 s avec daemon chaud. Ces chiffres sont intéressants pour comprendre le potentiel de l'architecture, mais ils ne mesurent ni le produit Anthropic ni Pijul. Les objets étaient en mémoire et client/cache/serveur partageaient la même machine.

**Règle de citation :** toujours préciser le dépôt, le commit, le matériel, le workload et si le benchmark est celui d'Anthropic ou d'une réimplémentation indépendante.

### 4.5. Benchmark d'outillage pour agents : Git / Jujutsu / GitButler

Le benchmark public VC-Bench (20 juillet 2026) exécute deux agents (Codex et Claude Code) sur six opérations de gestion de versions, dix répétitions par scénario et par agent. Il mesure le temps agent, le nombre de commandes VCS et la réussite du résultat.

| Agent | Outil | Réussite | Temps moyen des 6 scénarios | Commandes VCS moyennes |
|---|---|---:|---:|---:|
| Codex | Git | 60/60 | 92,2 s | 20,4 |
| Codex | Jujutsu | 60/60 | 110 s | 21,0 |
| Codex | GitButler | 60/60 | 34,0 s | 4,5 |
| Claude Code | Git | 60/60 | 98,4 s | 21,6 |
| Claude Code | Jujutsu | 59/60 | 145,7 s | 15,0 |
| Claude Code | GitButler | 60/60 | 32,2 s | 4,6 |

Ce benchmark est intéressant pour l'**efficacité d'interaction d'un agent** (commandes, temps, conservation de l'état), pas pour les performances du moteur de stockage ou la scalabilité de monorepo. Il est maintenu par GitButler, l'un des outils mesurés : les tâches, le harnais et les résultats sont publics, mais il faut garder ce biais de provenance à l'esprit. Il ne compare ni Pijul ni Scion.

## 5. Tableau de synthèse des preuves de performance

| Système | Benchmarks VCS publics ? | Données quantitatives disponibles | Comparabilité avec Pijul | Niveau de preuve |
|---|---|---|---|---|
| Pijul | Oui, anciens benchmarks d'import et de Sanakirja | Vim 15k commits, Ruby 70k, CPython 52k ; DB 1–10 M entrées | Partielle ; pas de benchmark VCS de bout en bout face à Git | Moyen pour les cas publiés, faible pour l'état actuel |
| Scion Anthropic | Non, pas de protocole public complet identifié | Ratios internes 200x CPU/mémoire, ~100x checkout, >99 % cache hits, +25 % capacité CPU CI | Faible : workloads internes et périmètre non publiés | Fort comme retour industriel, faible comme comparaison reproductible |
| Sapling | Documentation d'échelle ; benchmarks ponctuels à chercher par sous-système | dizaines de millions de fichiers/commits, dizaines de milliers de contributeurs | Faible | Fort pour l'échelle déclarée, moyen/faible pour le débit comparatif |
| Mononoke | Tests et benchmarks dans le code ; résultats de production incomplets publiquement | cible milliers commits/heure, millions de fichiers | Faible | Moyen |
| Piper | Pas de benchmark public reproductible identifié | 80 TB, 50k ingénieurs, 60–70k commits/jour ouvré | Très faible | Fort comme échelle industrielle publiée |
| Git / Git partial clone | Oui, beaucoup de benchmarks hétérogènes | Dépend fortement des versions, packs, filesystem, index et serveur | Potentiellement forte si protocole commun | Variable |
| Jujutsu | Benchmarks indépendants et benchmarks agents | Certains benchmarks CLI ; VC-Bench | Moyenne pour les opérations agents seulement | Faible à moyen |
| Darcs | Peu de benchmarks comparables actuels | Documentation du problème de merges exponentiels historiques | Faible | Faible |
| Perforce / Unity VCS | Benchmarks commerciaux et retours utilisateurs hétérogènes | Peu de chiffres indépendants comparables repérés | Faible | Faible à moyen |

## 6. Ce que l'on peut raisonnablement affirmer sur Pijul aujourd'hui

### Atouts établis
- La commutation est une propriété du modèle, pas une heuristique de merge à trois voies.
- Les dépendances de patches permettent de récupérer un sous-ensemble cohérent d'un dépôt.
- La documentation officielle revendique un coût logarithmique en taille d'historique pour les patches non conflictuels (et presque tous les cas conflictuels), avec un cas dégénéré linéaire.
- Le stockage Sanakirja a fait l'objet d'un travail de performance spécifique.
- Le Nest a historiquement mis en œuvre la réplication de dépôts exploitant la nature CRDT de Pijul.

### Limites / inconnues qui empêchent un verdict de supériorité
- Pas de benchmark public récent et reproductible comparant les opérations natives Pijul et Git sur les mêmes dépôts.
- Pas de preuve publique de performance sur un monorepo de plusieurs millions de fichiers.
- Pas de serveur de contrôle de versions offrant une API complète de diff, blame, historique, merge et contenu sans clone local.
- Pas d'équivalent démontré à la chaîne cache local / cache régional / stockage autoritatif de Scion.
- Pas de checkout virtuel à la demande équivalent à EdenFS.
- Les benchmarks 2022 ont identifié des coûts élevés lors des changements de channel et du recalcul de fichiers inchangés.
- Les gros fichiers binaires et le verrouillage restent des domaines à comparer séparément.
- La maturité, le support, la documentation et l'écosystème sont très en retrait par rapport à Git et aux solutions commerciales.

**Conclusion prudente :** Pijul peut avoir un meilleur modèle de collaboration et de conservation de l'identité des changements, mais il n'est pas démontré qu'il soit aujourd'hui plus rapide ou plus scalable que Scion/Sapling dans leurs workloads industriels. La bonne stratégie est de faire porter à Pijul les propriétés qu'il possède déjà, puis de lui ajouter une architecture d'accès et de stockage agent-scale.

## 7. Architecture cible à explorer pour Pijul

Ne pas remplacer le graphe de patches par un journal de changesets de type Scion, ni adopter Bonsai comme seconde source de vérité. Les architectures de Scion et Mononoke fournissent des idées de services, pas un modèle canonique à importer.

| Couche cible | Fonction | Principe à préserver | Inspirations |
|---|---|---|---|
| Pijul Core | Source de vérité : patches, dépendances, graphe, conflits | Modèle natif et identités de patches | Pijul |
| Object store | Stockage adressé par contenu, déduplication, réplication | Les objets fondamentaux doivent rester reconstruisibles/vérifiables | Scion, Git, Mononoke |
| Source Control API | Diff, historique, blame, dépendances, preview/apply, contenu | Les opérations interrogent le graphe Pijul, sans convertir en commits synthétiques | Scion, Mononoke |
| Derived data | Index de chemins, historique par fichier, blame, recherche, graphes accélérés | Données dérivées, versionnées par digest et recalculables | Scion, Mononoke |
| Cache tiers | Cache local de nœud, cache régional, stockage autoritatif | Objets immuables, cache sans coordination globale | Scion |
| Workspace sparse/virtual | Récupération de chemins, matérialisation à la demande, réutilisation locale | Les workspaces sont des vues, pas la source de vérité | Scion, EdenFS |
| Coordination agentique | Dépendances entre tâches, détection de commutation, preview, intégration et résolution | Ne pas confondre commutation syntaxique et correction métier | Pijul + MCP-Pijul |
| Sécurité et gouvernance | IAM par dépôt/chemin/opération, provenance, approbation, audit | Les permissions doivent être imposées côté serveur, pas seulement annoncées au client | Scion, systèmes d'entreprise |

### Principes de conception non négociables
1. Le patch Pijul demeure l'unité native et la source de vérité.
2. Les index et caches sont des données dérivées, jamais une seconde vérité.
3. Les objets immuables sont adressés par contenu et vérifiés.
4. Les opérations de lecture ne doivent pas exiger de checkout complet.
5. Un agent doit pouvoir travailler sur un workspace isolé et limité à son périmètre.
6. La commutation des patches ne doit jamais être présentée comme preuve de correction fonctionnelle ou de sûreté métier.
7. Le mode distribué/hors connexion de Pijul doit rester possible ; le mode serveur agent-scale est une couche supplémentaire.
8. Les permissions, quotas, révocations et approbations sont des contrôles effectifs côté serveur.
9. La résilience doit être démontrée par tests hermétiques, fuzzing, crash/reprise, réplication et fault injection.

## 8. Plan de benchmark reproductible pour l'écosystème Pijul

### 8.1. Systèmes à comparer

- Git récent, avec et sans les optimisations pertinentes (commit-graph, multi-pack-index, sparse checkout, partial clone, filesystem monitor si applicable).
- Pijul stable actuel.
- Pijul avec optimisations locales identifiées.
- Une implémentation serveur Pijul expérimentale, quand elle existera.
- Sapling si son environnement public permet un protocole équitable.
- Jujutsu pour les workflows agents et les opérations locales.
- Scion : uniquement si une implémentation disponible et clairement identifiée est testable ; ne pas prétendre benchmarker le Scion propriétaire d'Anthropic.

### 8.2. Corpus

| Corpus | Objectif | Caractéristiques |
|---|---|---|
| Synthétique petit | Vérifier la justesse du harnais | 1k fichiers, 10k changements |
| Synthétique monorepo | Mesurer la complexité en taille | 100k / 1M / 10M fichiers, arbres profonds et larges |
| Historique linéaire | Mesurer historique et checkout | 10k / 100k / 1M changements |
| Historique très ramifié | Mesurer graphe et merges | branches parallèles, merges fréquents, changements disjoints |
| Travail agentique | Mesurer commutation et conflits | 10 / 100 / 1 000 agents simulés, fichiers disjoints puis chevauchants |
| Binaires | Mesurer stockage et transfert | objets volumineux, versions répétées, lock/unlock |
| Réseau dégradé | Mesurer résilience | latence, pertes, coupure, reprise et cache froid/chaud |

Les corpus synthétiques doivent être générés avec une graine déterministe et publiés. Les dépôts réels doivent être référencés par URL, commit précis, licence et date de snapshot.

### 8.3. Opérations et métriques

| Opération | Mesures |
|---|---|
| Clone complet / partiel | temps, octets réseau, stockage local, CPU, RSS |
| Checkout / switch de channel | temps froid/chaud, fichiers matérialisés, octets lus/écrits |
| Status / diff | p50/p95/p99, CPU, nombre de fichiers inspectés |
| Record / apply / pull / push | débit, latence, octets transférés, contention |
| Merge de N changements | temps, conflits, mémoire, stabilité du résultat |
| Historique / blame | latence par profondeur et par nombre de fichiers |
| API sans checkout | latence, CPU serveur, cache hit rate |
| 100–1 000 workspaces | coût marginal, déduplication, I/O |
| Crash / reprise | perte de données, durée de récupération, cohérence |
| Réplication | retard, convergence, comportement pendant partition réseau |

Toujours publier :
- versions exactes, commit SHA, compilation et dépendances ;
- matériel, OS, filesystem, mémoire, paramètres de stockage ;
- cache froid/chaud et nombre de répétitions ;
- médiane, p95, p99, minimum/maximum et dispersion ;
- résultats bruts et scripts ;
- réussite fonctionnelle et intégrité des arbres, pas seulement la vitesse ;
- mesures séparées client, serveur, réseau, stockage ;
- consommation énergétique si possible.

### 8.4. Scénarios de parallélisme

Il faut distinguer trois classes de tâches :
1. **Indépendantes au niveau des patches et du périmètre** : les patches doivent commuter ; on mesure le coût de l'intégration sans conflit.
2. **Conflits textuels ou structurels** : on mesure la détection, la conservation de l'état conflictuel et le coût de résolution.
3. **Conflits sémantiques** : les patches peuvent commuter syntaxiquement tout en violant un invariant métier. On exécute tests et vérifications sémantiques séparément.

Un benchmark agentique doit mesurer le coût complet de la tâche : commandes, temps agent, nombre d'appels outils, erreurs, reprises, qualité de l'état final et interventions humaines. Ne pas confondre le temps d'un agent LLM avec le temps CPU du VCS.

### 8.5. Critères de réussite

- Aucune perte de données ni altération silencieuse.
- Même résultat fonctionnel pour les scénarios équivalents.
- Les coûts des opérations partielles doivent dépendre principalement du périmètre demandé, pas de la taille totale du monorepo.
- Les opérations non conflictuelles ne doivent pas être ralenties par une coordination globale.
- Les résultats restent reproductibles sur au moins deux environnements.
- Les gains annoncés doivent être accompagnés des cas où Pijul est moins bon.

## 9. Priorités proposées

| Priorité | Chantier | Livrable vérifiable | Dépendance |
|---|---|---|---|
| P0 | Audit de libpijul et du format de dépôt | Cartographie des chemins chauds, structures, complexités, invariants et hotspots | Code upstream à épingler |
| P0 | Harnas de benchmark commun Git/Pijul | Corpus déterministe, scripts, métriques, rapport brut | Aucun |
| P0 | Reproduction des anciens benchmarks Pijul | Réexécution sur version actuelle, comparaison avec résultats 2022 | Pijul stable/build |
| P1 | Profilage du recalcul lors des changements de channel | Profil CPU/I/O et proposition de correction | P0 audit |
| P1 | Benchmark des clones partiels | Mesure coût de dépendances, volume réseau et temps | P0 harnas |
| P1 | Étude de l'API read-only native | Protocole et preuve de concept sans checkout complet | Audit libpijul |
| P1 | Index dérivés recalculables | Prototype d'index de chemins/historique/blame | API et invariants |
| P2 | Cache objet partagé | Prototype local puis régional | Object store |
| P2 | Workspace virtuel | POC FUSE/virtiofs ou équivalent, décision après benchmark | API/cache |
| P2 | Coordination multi-agents | Simulateur 10–1 000 agents, commutation vs conflits | MCP-Pijul |
| P3 | IAM et audit serveur | Modèle de permission et attestations | API serveur |

### Ordre recommandé

1. **Mesurer Pijul actuel avant de concevoir des remplacements.**
2. Corriger les hotspots démontrés par les mesures.
3. Construire un service read-only et ses index avant les chemins d'écriture.
4. Ajouter cache et virtualisation après avoir caractérisé les patterns d'accès.
5. Ajouter la coordination agentique sur des primitives déjà mesurées.
6. Ne prendre aucune décision de réarchitecture sur la seule base des ratios marketing ou internes d'un concurrent.

## 10. Sources et bibliographie

### Pijul
- Pijul, *Why Pijul?* — modèle mathématique, commutation et clones partiels : https://pijul.org/manual/why_pijul
- Pijul, FAQ — monorepos, complexité de commutation, fichiers binaires, licence : https://pijul.org/faq
- Pierre-Étienne Meunier, *Announcing Pijul 1.0 beta* (18 janvier 2022) — benchmarks Vim/Ruby/CPython, Sanakirja, limites et pistes monorepo : https://pijul.org/posts/2022-01-08-beta
- Pierre-Étienne Meunier, *Rethinking Sanakirja* (5 février 2021) — benchmarks de base clé-valeur : https://pijul.org/posts/2021-02-06-rethinking-sanakirja
- Pijul, *Partial clones* (19 décembre 2020) : https://pijul.org/posts/2020-12-19-partials
- Pijul, *Merging unrelated repositories* : https://pijul.org/posts/2022-01-07-monorepos
- Pierre-Étienne Meunier, conférence LAMA (16 mai 2024), *Projet Pijul, un système de contrôle de versions* : https://lama.univ-savoie.fr/talks/1635/

### Scion / architectures agent-scale
- Anthropic Engineering, *Redesigning source control at Anthropic* (13 octobre 2026, mise à jour 15 octobre) : https://www.anthropic.com/research/redesigning-source-control
- InfoQ, *How Anthropic Redesigned Source Control for AI-Driven Development* (27 octobre 2026) : https://www.infoq.com/news/2026/10/anthropic-source-control/
- OpenCSG Scion, benchmarks d'une implémentation indépendante (à ne pas attribuer à Anthropic) : https://scion.opencsg.com/docs/performance/
- OpenCSG Scion, code source : https://github.com/OpenCSGs/scion

### Sapling / Mononoke / EdenFS
- Sapling, *Working at scale — Overview* : https://sapling-scm.com/docs/scale/overview/
- Sapling, introduction : https://sapling-scm.com/docs/introduction/
- Meta, Mononoke README et limites de l'export OSS : https://github.com/facebook/sapling/blob/main/eden/mononoke/README.md
- Meta, documentation Mononoke : https://github.com/facebook/sapling/tree/main/eden/mononoke/docs

### Google Piper
- *Software Engineering at Google*, chapitre 16, *Version Control at Google* : https://abseil.io/resources/swe-book/html/ch16

### Autres VCS et benchmarks agentiques
- Git, documentation : https://git-scm.com/docs
- Jujutsu, documentation : https://docs.jj-vcs.dev/
- Darcs, FAQ Performance : https://darcs.net/FAQ/Performance
- Perforce Helix Core : https://www.perforce.com/products/helix-core
- Unity Version Control : https://unity.com/features/version-control
- VC-Bench, résultats et méthodologie : https://vcbench.dev/
- VC-Bench, code et résultats : https://github.com/gitbutlerapp/version-control-bench

---

## Annexe — distinctions terminologiques

- **Patch (Pijul)** : changement identifié, avec ses dépendances et sa sémantique de commutation.
- **Commit (Git/Mercurial)** : objet représentant un état/diff et ses parents dans un DAG.
- **Changeset (Scion)** : entrée immuable du journal d'écriture, décrivant les fichiers modifiés relativement au premier parent et référençant les contenus.
- **Derived data (Scion/Mononoke)** : index et structures calculés à partir des objets fondamentaux ; ils peuvent être recalculés et optimisés indépendamment.
- **Sparse checkout** : seuls certains chemins sont présents localement.
- **Partial clone** : certains objets historiques sont récupérés à la demande.
- **Virtual checkout / VFS** : les fichiers sont matérialisés à la demande, parfois sans stockage local complet.
- **Cache hit rate** : proportion des requêtes servies par le cache considéré ; toujours préciser le niveau de cache.
- **Throughput** : opérations/objets/octets par unité de temps ; préciser la taille des objets et la concurrence.
- **Agent throughput** : quantité de tâches utiles achevées par unité de temps, à distinguer du débit brut du VCS.

