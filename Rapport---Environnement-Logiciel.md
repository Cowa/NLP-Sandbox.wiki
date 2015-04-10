## Rapport - Environnement Logiciel

par Brice Thomas

### WebAnno

WebAnno	est un logiciel	d'annotation de textes.	De nombreuses fonctionnalités le rendent intéressant, notamment son côté multi-utilisateurs. Les textes peuvent être annotés par plusieurs personnes en même temps, apportant un grand gain de temps sur les annotations et sur le partage de celles-ci. WebAnno se veut moderne et il est entièrement utilisable depuis un navigateur Web, ce qui est un important avantage.

#### Annotation

Rien de plus par rapport à la dernière fois... on clique, on clique, on sélectionne, on clique et on valide. C'est simple mais un peu long. La souris et donc le poignet sont très sollicités. L'interface homme-machine pourrait être revue pour une meilleure expérience utilisateur #ux.

#### Curation

![curation2](https://cloud.githubusercontent.com/assets/1422403/7066548/2b02cb5a-dec4-11e4-8be1-4f22c915d3a7.jpg)

La partie curation est un peu plus ludique que l'annotation. On compare les annotations de mêmes documents par des personnes différentes. L'interface propose un visuel assez clair pour admirer la bonne fusion des annotations ou bien leur conflit.

#### Correction

![correction2](https://cloud.githubusercontent.com/assets/1422403/7066637/da9cc6b0-dec4-11e4-9f54-6006e1fd00fb.jpg)

Un poil moins divertissante que la curation, la correction permet de valider ou non les propositions d'annotations provenant d'autres utilisateurs. Pas forcément simple de cerner son utilisation les premières minutes, un passage obligatoire par le guide d'utilisateur est conseillé pour être sûr de ce que l'on fait... plus ou moins. Mais bon, une fois fait, c'est aisé. Et on est presque fier de soit.

### Python NLTK

La bibliothèque NLTK offre une grande palette de fonctionnalités pour des tâches liées au TALN. Son API est très simple d'utilisation et bien documenté. De plus, de nombreux tutoriaux se trouvent sur le Web de l'Internet des médias. Comparé à CoreNLP ou OpenNLP provenant du monde Java, il est bien plus utilisé et populaire. On retrouve donc plus de ressources à son sujet. Mais point faible face à CoreNLP et OpenNLP, de part le langage Python, il ne bénéficie pas de l'écosystème de la JVM et de la *type-safety*. Rendant Python NLTK moins *production-ready* par défaut.

### Bash

Retour à la pré-histoire. L'utilisation du bash reste tout de même très utile et pertinente. Il faut juste savoir quand l'utiliser et quand il ne le faut pas. Le bash doit apparaître dans des petits scripts jetables. Il ne doit pas être réutilisable. Ou alors c'est du bash de qualité.

### Définition du schéma d'annotation

La définition du schéma d'annotation est une tâche primordiale avant de se lancer dans l'annotation en elle-même. Il faut être capable de créer un schéma pertinent par rapport à notre demande. Car s'il ne l'est pas, l'annotation ne sera pas exploitable et servira donc à rien. C'est qui est... embêtant. Sauf si on aime annoter par simple plaisir.

Définir à plusieurs un schéma est important. Encore faut-il que tout le monde connaisse réellement la problématique pour pouvoir proposer et/ou critiquer des propositions. Le dialogue est donc important et la remise en question est de vigueur.

Une fois la schéma d'annotation prêt, il est temps d'annoter! **Annotons!**

Hey! Non! Surtout pas!

Avoir définit un schéma à plusieurs ne signifie pas qu'on a tous en tête la même façon d'aborder l'annotation. En effet, pour un tel le message X serait de la classe A, alors que pour un autre ce même message serait plutôt de la classe B. Pour régler (plus ou moins...) ces problèmes, il faut définir un guide d'annotation. Et marquer explicitement toutes les règles pour obtenir une annotation la plus hétérogène possible inter-annotateurs.