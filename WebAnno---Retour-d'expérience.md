# WebAnno - Retour d'expérience

<p align="center">
  <img src="https://cloud.githubusercontent.com/assets/1422403/6597104/6d7398ec-c7fa-11e4-9dd3-c9263026d086.png" />
</p>

## Introduction

WebAnno est un logiciel d'annotation de textes. De nombreuses fonctionnalités le rendent intéressant, notamment son côté multi-utilisateurs. Les textes peuvent être annotés par plusieurs personnes en même temps, apportant un grand gain de temps sur les annotations et sur la partage de celles-ci. WebAnno se veut moderne et il est entièrement utilisable depuis un navigateur Web, ce qui est un important avantage.

Ce retour d'expérience se base sur une utilisation très limitée de WebAnno par rapport à ce qu'il propose. Certaines choses m'ont très certainement échappées. On se penchera sur l'aspect utilisation du logiciel et son expérience utilisateur.

## Utilisation

Son utilisation n'est pas aisée aux premiers abords et d'une compléxité déconcertante. La création d'un projet, des *layers*, des types d'annotations, des *features* et autres, nécessite un balayage de l'écran à la souris et aux yeux de plusieurs minutes. L'interface est verbeuse et lourde pour rien. Après avoir passé un bon moment à paramétrer son projet, on se demande si celui-ci va réellement correspondre à nos besoins tellement le ressenti utilisateur est faible face à ce logiciel. On se retrouve alors à annoter à des fins de tests pour valider ou non le paramétrage du projet.

Après être certain que le projet est configuré aux petits oignons, on se lance enfin dans le coeur du sujet : **l'annotation** ! Et heureusement sur ce point là, on peut respirer. Une bouchée d'air frais par rapport à la création du projet. Dû moins au niveau utilisation seulement, je serais plus critique sur l'aspect expérience utilisateur. On clique, on clique, on sélectionne, on clique, on valide. L'utilisation est simple, on sait ce qu'on fait et ce qu'on va obtenir. C'est plutôt intuitif. Un clique devrait entraîner une réaction immédiate. Ici ce n'est pas le cas.

## Expérience utilisateur

L'expérience utilisateur se résume en une phrase : c'est lourd. C'est le ressenti immédiat que j'ai eu, et qui s'est étalé jusqu'à la fin. Cet aspect lourd vient tout d'abord de l'interface qui est bien trop chargée. Mais là où ça pose réellement problème est dans la partie centrale de WebAnno, à savoir l'annotation. Bien qu'intuitif, la lourdeur est présente et rend l'annotation longue, fastidieuse et peu réactive.

Sans avoir réellement chercher d'où venait le problème, il ne semble pas venir du *back-end* mais bien du *front-end* dû à une mauvaise gestion du DOM.

## Conclusion

En bref, WebAnno est un jeune projet ambitieux qui ne demande qu'à être améliorer. Même si personnellement je pense qu'il n'est pas fondé sur de bonnes bases. Un coup d'oeil dans son code source et son architecture dévoile son **immense** manque du principe KISS (Keep It Simple, Stupid). Les technologies Web évoluent très vite et sont de plus en plus efficaces. Ici avec WebAnno, on reste dans les années 2010. Dommage.