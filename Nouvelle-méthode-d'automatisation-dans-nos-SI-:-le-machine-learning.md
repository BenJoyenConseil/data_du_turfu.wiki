11 déc. 2017

Ma perception sur le sujet est que tous les métiers de l'informatique vont être conçu avec une part de machine learning. Du coup, il sera important pour les personnes expertes (ops, craft(wo)men, business analyst, architecte, dba, etc...) de connaitre autant la partie "machine learning" que les autres parties de leurs outils pour maîtriser les nouvelles façons de faire (et conseiller correctement).

Mon analyse s'appuie principalement sur les papiers de recherche que google a publié ces dernières années.

* Le dernier en date est de Jeffrey Dean (un des principaux architectes de Google MapReduce, BigTable, Protobuf, TensorFlow), il parle d'indexation dans les bases de données à base de machine learning (Learned index structure). Au lieu d'utiliser une structure classique et polyvalente comme un BTree (très largement utilisé dans les SGBD actuels), Google laisse un algorithme découvrir la structure la plus optimale à utiliser pour stocker la donnée qui lui est fournit. Un modèle détecte plus facilement qu'un humain quelle est la répartition de la donnée (skew ?), inférer l'ordre (potentiellement irrégulier) et donc sait faire le split au bon endroit.

* Pour moi, ça veut dire que les développeurs vont devoir maîtriser ce nouveau type d'indexation et savoir quand il faut l'utiliser, et comment l'utiliser pour maximiser son apport. Ce qui est dingue c'est que les entretiens ultra technique chez Google où les types te demandent avec quelle data structure tu résoudrais un problème, la réponse reviendra à dire => j'utilise de la méthode et un algo pour l'inférer 😜

* Google a aussi publié un papier pour présenter Google Vizier, optimiser une boite noire, un service largement déployé chez eux qui s'adresse plutôt aux analystes, aux PM (programme manager) et aux développeurs, afin d'aider à optimiser des algos "boites noires" à partir d'une métrique métier, et de suivre l'évolution de cette métrique. Google met dans les mains d'experts métier un outil jusqu'alors très technique. Ils ont démontré l'efficacité du service en améliorant une recette de cookies, pour montrer que c'est applicable à n'importe quoi.

* Ce qui veut dire que le machine learning n'est plus seulement dans les mains des datascientistes, mais de n'importe qui et que tout le monde doit savoir l'utiliser, savoir définir ses paramètres, savoir définir une métrique au sens métier, comment calculer son erreur, etc..

* Du machine learning pour de l'opérationnel avec Automatic Database Management System Tuning Through Large-scale Machine Learning (c'est notre sujet de stage avec AGR) et dans un registre similaire l'exemple de Peloton DB, une base de donnée auto gérée qui converge vers un état optimale. Le management des plateformes / stack aussi complexes nous amène beaucoup de technos à faire interagir de façon performante. La combinatoire entre tous les paramètres est trop élevée pour en connaitre le résultat à l'avance, du coup on fait la plupart du temps de l'empirique (test & learn). Une approche datascience accélère énormément cette phase empirique et donne une aide aux Ops et DBAs très pertinente. Avec des systèmes auto-gérés, peut être que ça peut diminuer un peu les astreintes ?

* Les nombreux exemples déjà donnés dans ce thread sur le développement et le fait que le machine learning puisse aider à extraire l'essence d'un comportement dans un système complexe. Je pense qu'on va surement commencer par la génération de code dans tous les sens, puis on reviendra en arrière en se disant que ce n'est pas pour tout. Puis, on commencera grâce à la précédente expérience vers de l'assistanat pour des choses spécifiques (code boiler plate, compilation, DSL, garbage collector => j'ai hâte, optimizer, profiler, etc...)

Google ne fait pas tout par du machine learning, il fait tout avec l'assistance du machine learning. Du coup, c'est beaucoup de nouvelles méthodes à découvrir, et un peu de technique. Par rapport à mon expérience personnelle chez octo en tant que développeur, il m'a fallu faire des missions avec du machine learning et des experts datascientistes pour comprendre la capacité que ça a et ses contraintes, ce n'est qu'après que j'ai commencer à imaginer comment ça pourrait améliorer / impacter mon quotidien de développeur, et comment adapter mes pratiques avec la datascience (le sujet du stage cité plus haut est un bon exemple). Ce n'est qu'un début.

Pour en revenir à Jeffrey Dean, c'est assez impressionnant de voir un développeur aussi polyvalent, mais surtout de voir son évolution depuis 99. Il a commencé par faire chez google beaucoup de développement sur des systèmes opérationnels (le search, les ads) et de l'expertise très technique (mapreduce, bigtable), l'équivalent peut être de ce que nous avons dans les tribus OCTO. A partir de 2010 il travaille de plus en plus avec du machine learning dans les nouvelles architectures chez google jusqu'à csontruire la principale plateforme de datascience chez Google. Il a su se transformer. Il représente le turfu de ce que l'on doit devenir 😉

Un contre exemple chez Google et Amit Singhal qui a quitté il y a deux ans son poste de Head of Search (=poussé dehors ??), parce qu'il n'a pas cru pendant trop longtemps à l'incorporation du machine learning dans la décision des résultats de recherche. C'est quelqu'un qui s'est fait disrupté chez Google. Encore une fois, Google ne fait pas tout par du machine learning, mais il est maintenant le troisième facteur le plus important dans le ranking.

Je pense que ça sera la réalité de nos 10-15 prochaines années, comme le web l'a été ces 15/20 dernières années. Le web nous a poussé à adapter nos pratiques, nos architectures, nos outils.

Refs : 
* https://research.google.com/pubs/jeff.html
* https://www.arxiv-vanity.com/papers/1712.01208v1/
* https://research.google.com/pubs/pub46180.html
* http://www.wired.co.uk/article/google-vizier-black-box-optimisation-machine-learning-cookies
* http://db.cs.cmu.edu/papers/2017/tuning-sigmod2017.pdf
* https://github.com/cmu-db/peloton
* http://bluemoondigital.co/our-blog/the-ai-shift-how-google-is-using-machine-learning-to-influence-search/
