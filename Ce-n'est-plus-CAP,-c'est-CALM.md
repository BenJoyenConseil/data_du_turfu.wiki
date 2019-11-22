16 janv. 2019 12:13

Petite évolution dans le monde de la data distribuée, avant on comparait les systèmes à l'aide du théorème de CAP (grandement critiqué ces 10 dernières années => BOF BTO).

Hellerstein & Alvaro proposent CALM (Consistency As Logical Monotonicit)  : A
program has a consistent, coordination-free distributed implementa-
tion if and only if it is expressible in monotonic logic.

Le papier est là, c'est tout neuf et pas encore très critiqué, ça va être marrant dans les mois à venir..

En résumé : 
Malgré mon titre aguicheur pour les trolls, CALM ne remplace pas vraiment CAP. 

    CAP est défini à partir des propriétés d'implémentation des systèmes sous jacents (le network en particulier). 
    CALM prend un autre prisme, plus fonctionnel (ou logique), en exprimant si un système est monotonique ou pas.

En gros, le problème c'est qu'on a implémenté des systèmes complexes à l'aide d'algo lourds et lents (coucou Paxos) afin de synchroniser les systèmes, alors que dans beaucoup de cas il est possible d'isoler la partie qui a besoin de synchro (aggregation, count, reduction) du reste qui n'en a pas besoin (map, filter, join), et donc de fonctionner sans algo de synchro dans les cas "monotones" car la logique fonctionnelle est déjà cohérente.

Coordination-freeness is equivalent to availability under partition.

La théorie est valable, maintenant ça veut dire réfléchissez au design de votre application à l'aide des outils que proposent CALM (Distributed Design Patterns : CRDT, ACID 2.0, progfunc, etc..) plutôt que de choisir une solution qui couvre le pire des cas mais qui vous bloque sur les cas plus communs.

Monotonic = Consistent
~Monotonic => ~Conistent => nécessite une synchro/coordination

Exemple avec un panier Amazon (Consistency Analysis in Bloom: a CALM and CollectedApproach) : 

    Mauvais design : un panier modifiable, 3 fois répliqué, chaque changement sera synchro sur les 3 réplicas, la validation du panier nécessite une coordination supplémentaire.
    Bon design : un journal log du panier qui inscrit tous les ajouts, les changements sont propagés de façon "lazy" sur les réplicas, la validation du panier nécessite la seule coordination des réplicas de ce workflow.

On peut aussi prendre l'exemple de Git, et du fonctionnement des branches, des merges comme mécanisme de synchro (avec un remote) : bah on n'en fait le moins possible parce que c'est chiant quand il y a un conflit et on essaye d'avoir des commits autoportantq voir permutables dans l'ensemble.
Pour terminer : 
use of CALM analysis is to identify when to compensate (“apologize” [29]) for inconsistency, ather than prevent it via coordination/

For example, when a retail site allows you to purchase an item, it should decrement the count of items in inventory. This non-monotonic action suggests that coordination is required, e.g., to ensure that the supply is not depleted before an item is allocated to you. In practice, this requires too much integration between systems for inventory, supply chain, and shopping. In the absence of such coordination, your purchase may fail non-deterministically after checkout. To account for this possibility, additional compensation code must be written to detect the
out-of-stock exception, and handle it by—for example—sending you an apologetic email with a loyalty coupon. Note that a coupon is not a clear mathematical inverse of any action in the original program; domain-aware compensation often goes beyond typical type system logic.

In short, we do not advocate pure monotonic programming as the only way to build efficient distributed systems. Monotonicity also has utility as an analysis framework for identifying non-determinism so that programmers can address it creatively.