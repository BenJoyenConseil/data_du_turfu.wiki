mar. 8 jan. 2019

Il y a un petit peu plus d'un an, une bombe arrivait dans l'univers des BDDs, un papier sur les structures d'index inférées par Machine Learning : The Case of Learned Index Structures

Recap : 
[Notes sur les Learned Index](https://github.com/BenJoyenConseil/data_du_turfu/wiki/%5BNotes-de-lecture%5D-Papier-de-recherche-:-The-Case-for-Learned-Index-Structures)
Ca ouvrait la voie à pas mal de perspectives du côté des Base De Données (mais aussi plus largement aux systèmes), car c'était un monde qui se reposait principalement sur des techniques découvertes dans les années 70.
Pendant l'année 2018, @PADE et @LOBO ont travaillé et POCé un système capable d'apprendre et trouver automatiquement la configuration optimale d'une base de donnée, et ensuite d'un cluster Hadoop (la BOF et les slides). Ils s'étaient inspiré du papier Automatic Database Management System Tuning ThroughLarge-scale Machine Learning tout en poussant la réflexion sur des systèmes distribués comme les clusters Big Data.
Les pistes de recherche qu'ils avaient identifiées à la fin de leur stage étaient sur deux aspects : 

* Comment caractériser un workload (le type de traitement qu'execute le système)
* Comment modéliser les corrélations entre paramètres, les regrouper et savoir trouver le compromis

Pendant l'année, les types du lab d'Harvard ont poussé un papier super intéressant : The Data Calculator∗:Data Structure Design and Cost Synthesis from First Principles and Learned Cost Models 
Avec son titre de blockbuster américain, il a apporté une grande dose d'analyse sur les types de structure d'index et la façon de les combiner. En effet, il

1 an après :
Constant l'annonçait en conclusion de la BOF "les vrais sujets de R&D sur le Machine Learning seront les sujets de ML liés à l'IT", et le domaine a bien avancé en 1 an : 

* Une nouvelle conf est apparue, SysML, Google & cie, se concentre sur des papiers et de la recherche "à la croisée entre systèmes et machine learning" 
1. pleins de nouveaux papiers, notamment celui sur SageDB qui résume l'évolution de toute une année de la communauté scientifique


Tim Kraska et Alex Beutel en ont remis une couche, après avoir co-écrit le papier orignal sur le Learned Index, ils ont travaillé cette année sur SageDB. En reprenant le concept du premier (les indexes inférés par ML), ils ont conçu une base de donnée qui utilise les Learned Index, le workload

    image.png


Alex Beutel, un deuxième grand contributeur à suivre, 

Il y a aussi un autre domaine qui va faire  : utiliser le machine learning pour améliorer / mieux comprendre le machine learning lui même !


Mon opinion : en gros, ça ne veut pas dire que c'est le futur, mais plutôt que l'écosystème est en train de changer radicalement (comme le changementmétabolisme dans un environnement extrème)