mer. 13 déc. 2017


L'article est plutôt long pour un papier tech (~ 25 pages), mais la totalité du contenu n'est pas superflu du tout. Attention, j'ai fait des raccourcis dans mes notes (c'est normal c'est des notes), et surement des approximations, mais j'estime à l'heure actuelle avoir suffisamment compris le sujet pour m'arrêter là et le partager.

Résumé
======
Nouveauté dans le monde des SGDB sur la façon d'indexer la donnée. Ça stagnait pas mal depuis des années 70 puisque les indexes proposés dans les MySQL, Postgres, CouchBase, Cassandra, <Ajouter le nom du DB ici> reposent tous principalement sur les BTree, HashIndex et Bitmap Index à quelques variantes près (B-+Tree, HB+Tree, etc...)

Bref, les gens de chez google (avec l'aide d'autres personnes) nous sortent le Learned Index, un index construit en inférant la distribution de la donnée pour en sortir une structure sur mesure ! C'est un index rivalisant largement avec les précédents (40% plus rapide en READ), beaucoup plus compacte (un facteur 10 !!!) et plus précis pour autant. Ça amène énormément de possibilité notamment pour construire des index multi dimensionnels (assez mal gérés par les techniques actuelles). C'est assez limité pour l'instant du fait que le re-train est encore coûteux, mais les pistes d'amlioration suggérées à la fin du papier sont très intéressantes.

Les trois type d'index retravaillés avec du Machine Learning dans ce papier :

    Range Index => Btree remplacé par un RMI (voir les détails plus bas)
    Hash Index => Une implémentation de fonction de hashage "inférée" de la distribution, qui gère bien mieux les collisions en ayant des mêmes propriétés de remplissage proches d'une hashmap implémentée avec de l'open adressing
    Bitmap Index => un modèle de classification binaire pour faire du bloom filtering, à la place d'une fonction de hash et d'un tableau de booléens.


Disclaimer : ce n'est pas un index qui va supplanter les autres, mais un nouveau type d'indexation qui ouvre beaucoup de possibilités et qui se combine très bien avec les autres

Mes notes
======
l'intro ça parle de loi de moore, GPU/TPU le turfu, et une intro au BTree, etc...

Range Index (trier la donnée pour mieux la retrouver)

    Les structures d'indexation actuelles sont déjà des modèles en eux-même, ils prédisent pour une clé en entrée la position de la donnée associée. Par exemple un BTree retourne une correspondance entre une clé a rechercher et la position dans un tableau trié avec la garantie que la position donnée par le BTree est égale ou inférieur à la position réel de l'enregistrement (la ligne). Il est souvent utiliser comme technique de ne prendre dans l'index que le n-ième enregistrement (celui en début de page disque) afin de réduire considérablement le nombre de clé dans l'index sans pénalité de performance.
    "Thus, the B-Tree is a model, in ML terminology a regression tree: it maps a key to a position with a min- and max-error (a min-error of 0 and a max-error of the page-size) and the guarantee that the key can be found in that region if it exists. Consequently, we can replace the index with other types of machine learning models, including deep learning models, as long as they are also able to provide similar strong guarantees about the min- and max-error."

    un Btree est un arbre qui reflète la distribution de la donnée en organisant celle-ci de façon ordonnée, à l'aide de la clé (un index ne stocke que les clés, pas les valeurs)
    -> a tendance à sur-apprendre en subdivisant l'espace de clés en pleins de petits sous espaces récursifs jusqu'à arriver à la position exacte de la clé (ex : pour rechercher une clé parmis 100M de lignes, il faut une 50aine d'opérations - des conditions if/else - pour arriver à trouver la bonne position)
    -> n'est pas toujours la meilleure façon de modéliser la distribution de la donnée car certaines feuilles ou noeud ne posséderont pas suffisamment de clés à gérer. On le voit souvent, la taille des segments, le nombre de clés affiliées à un nœud, impacte beaucoup les performances d'accès en lecture et écriture.
    Un modèle qui prédit la position physique d'une clé donnée dans un tableau trié revient à approximer une fonction décrivant la distribution : la CDF (Cumulative Distribution Function)
    -> Indexer requiert d'apprendre la distribution des données qu'on index (c'est ce que fait un BTree au final avec sa fonction de rééquilibrage automatique des clés afin de garder des perfs en insertion en O(logN)
    -> Une régression linéaire pourrait / est capable d'apprendre la distribution en minimisant l'erreur au carré d'une fonction linéaire comme la CDF
    A noter que les BTree ont de gros avantages (c'est pour ça que, inventés dans les années 70, ils sont toujours utilisés massivement) :
     - >B-Tree ont une complexité en terme d'insertion très intéressante, O(logN) et les lookups sont très corrects. Ils savent tirer parti du cache, et savent aussi mapper des clés à des pages non contiguës, et c'est une structure auto portante, qui n'a pas besoin de metadata en plus.
     -> Un modèle lui peut donner une position en dehors du tableau si jamais la clé n'existe pas, si le modèle n'est pas ré-entrainé de façon "monotonically"

Première implem naîve :
Pour comprendre quelles seraient les implications pour remplacer un index BTree indexant 200M lignes de log serveur par un réseau de neurones.
ils ont pris le use case suivant :
Construire un secondary index sur les timestamps =>
server log records with the goal of building a secondary index over the timestamps using "We trained a two-layer fully-connected neural network with 32 neurons per layer (i.e., 32 width) using ReLU activation  functions (😵); the timestamps are the input features and the positions are the labels."
-> les tests en lecture random access ne sont pas top => environ 80k nano secondes / query alors qu'un BTree c'est plutôt 300 ns
-> mais ils apportent beaucoup d'enseignements:

    TensorFlow n'est pas le bon outil pour des petits modèles et ajoute un gros overhead à chaque requête
    ​Le ​
    BTree​,​
    et en général les arbres de décisions​,​
    sont très bons car ils overfit beaucoup en divisant l'espace de clés avec seulement quelques opérations récursives
    -> les autres types de modèles (genre Neural ​Net​
    ​, les modèles de regression polynomial​
    ) seront bons pour détecter une tendance générale de la CDF, mais ils ont des problèmes quand il faut être précis (​et  ​
    consomment trop de ressource pour​ donner​
    un résultat​ correct​
    )
    -> Une distribution d'un point de vue macro peut être régulière, mais​ devenir très irrégulière​
    lorsqu'on zoom​,​
    et ce caractère aléatoire ​impacte​
    négativement au niveau des performances (une mauvaise prédiction revient à faire un full scan => tu as perdu)
    ​Images intégrées 3

    ​

    ​​
* Take away => les NN et modèles de regression polynomial seront intéressants (le ratio utilisation CPU/qualité de prediction) pour prédire la région dans laquelle se trouve la clé, mais ne le seront pas pour prédire "le dernier kilomètre" (trouver la​ position)
    ​Les problèmes d'optimisation en ML ont pour but de minimiser l'erreur moyenne alors que les problèmes d'indexation ont plutôt intérêt à s'attarder sur l'erreur min et max (pas seulement une suggestion)
* Les BTree​ sont des structures de donnée pensées pour maximiser l'utilisation du cache CPU (cache hit). Les nœuds les plus souvent accédés (racine, noeuds parents, ceux qui font le split) sont dans des pages mémoire contiguës, peu nombreuses, et donc très souvent qui résident de façon permanentes dans le cache CPU (très proche du calcul donc). Le lookup est extrêmement rapide​
    ​. Les NN ne sont pas comme ça -> il faut réfléchir à une nouvelle structure qui avantage ces modèles (les RMI => Recursive Model​
    ​ Index​
    ​)

Les index RM (Recursive Model) :
-> composition de sous modèles qui ont chacun la responsabilité de "connaître" une sous partie de la distribution et de prédire le modèle suivant qui sera le plus pertinent pour un subset encore plus petit (donc une distribution moins complexe)
C'est comme si à chaque étape, le modèle ne cherchait pas l'endroit de la clé, mais plutôt quel serait l'expert le mieux placé pour répondre à cette question. L'étape finale consiste à prédire la position, et ça peut être implémenter par un BTree ou un arbre de décision

Images intégrées 4

Avantages :
 - C'est mieux pour apprendre le comportement général de la CDF, car les modèles du haut ne se limitent pas à un espace tronqué comme les BTree (une page mémoire est limitée en nb de bytes disponibles), et le "dernier kilomètre" est aussi fait de façon performante avec des types modèle plus précis.
 - Il n'y a plus de scan à faire sur chacune des pages intermédiraires remontées récursivement (dans le cas d'un BTree souvent implémenté par un algo Binary Search ce qui donne du O(logN))
 - Gains en terme d'espace => une page d'un BTree prend la taille mémoire totale, même si elle est presque vide (une clé), ce qui prend parfois énormément de place => amène à des anomalies du genre un index qui prend 5 fois plus de place que la donnée réelle. Un modèle ne stocke pas de donnée, il ne possède que les poids => ++ light
 - La sortie d'une prédiction est un offset dans un tableau, du coup on peut le représenter sous forme de matrice sparse => les GPU / TPU approuvent ! ça va faire plaiz à TVI 😉 => ça se parallélise super bien sur des architectures SIMD, et donc ça peut scaller très rapidement (bientôt un retour en force vers de la scallabilité verticale ??)

Take away => on a un type d'index qui maximise l'utilisation des NN et qui se parallélise très bien sur les nouveaux hardwares, alors qu'un BTree a du mal à se distribuer (c'est très compliqué car c'est une succession de if/else à faire séquentiellement), donc ça peut peut être plus facilement passer à l’échelle qu'un index classique => à voir

Le workflow d'indexation :
Partant du dataset en entier
-> fit du modèle (noeud) racine -> à partir de la prédiction du noeud parent, on choisi le prochain modèle et restreint la recherche au range de clés compris entre l'erreur min et max -> les feuilles de la structure récursive ne sont plus des modèles type NN, remplacés par des BTree.

Pour retrouver une clé, la recherche passe par les modèles successifs (expliqué précédemment) -> une fois arrivé à la feuille => ils ont implémentés des algos hérités du binary search :
-> exemple : Model Binary Search : au lieu de prendre le milieu de la page comme découpage au démarrage de l'algo, il utilise la prédiction du modèle et itère
(il y a comme autre imple le Biased Search et le Biased Quaternary Search que je n'ai pas trop cherché à comprendre...🤔)

Il a y a un paragraphe sur l'indexation des string et ce que ça implique en terme de modélisation pour les NN. Visiblement il faut que les chaines soient de la même taille (truncate), tokeniser et réduit à une représentation simple comme un numéro dans la table ascii, etc...

Benchs :
Images intégrées 6

Futurs challenges => Learned Index est un type d'index statique => c'est intéressant pour des données en lecture seule, typiquement le cas d'un Datawarehouse dans lequel les tables sont chargées qu'une fois par jour. Ca ne gère pas encore les inserts et les updates atomiques car le retrain est encore coûteux.
Ils envisagent de faire comme pour les BTree qui font une pré-allocation des pages à l'avance, par batch, pour lisser la charge et que ça ne devienne plus impactant sur la durée.
Note à moi-même : peut être qu'il pourrait être intéressant de regarder des modèles d'online learning type vowpal wabbit ?? Est ce que ça serait suffisamment généraliste ?

Hash Index (pointer l'endroit où se trouve la donnée)
Pour plus tard

BitMap Index (savoir si la donnée existe ou non)
Pour plus tard​

​Conclusion

* Une ouverture intéressante sur le fait d'adapter ce type d'indexation pour créer des index multi dimension​nels 
    => c'est très pertinent car actuellement :
     - on se limite souvent à 2-3 colonnes max
     - il faut connaître le pattern de requête à l'avance pour construire le sens (avec Cassandra et HBase la modélisation du multi index est très impactant pour la suite)
* Les modèles et particulièrement les NN sont forts pour capturer des relations complexes dans les dimensions
* Ca ouvre la possibilité d'utiliser cette propriété qu'ont les NN pour accélérer grandement les opérations de jointures et de tri :
    -> utiliser une modélisation de CDF déjà fit pour insérer des clés à peut près dans l'ordre, puis repasser sur les données pré-triées avec un tri par insertion => 🍾
* La maximisation des opérations en parallèles grâce au hardware GPU / TPU
* à l'heure actuelle, le PB => grosse latence pour monter dans les cartes GPU la donnée depuis la RAM. Mais le travail de recherche avance aussi dans ce sens avec l'implémentation de KVStore sur des cartes reprogrammable FPGA avec des résultats très impressionnants.


​Ça dépote non ?!​