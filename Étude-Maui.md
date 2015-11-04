## 1. Introduction

[Maui](https://github.com/zelandiya/maui) est une lib à l'abandon par son maintainer et dont la qualité du code et de l'API laisse à désirer (cf. section 2 pour plus de détails). Mais sinon, Maui permet d'identifier les topics dans un texte (keywords, keyphrases, vocabulary terms, descriptors...).

Une démo peut être trouvée [ici](http://maui-indexer.appspot.com/). Ah une `404` ? Ne vous en faites pas, le maintainer est sur le coup... ou [pas](https://github.com/zelandiya/maui/issues/2). Pourtant, cliquer sur "Demo" dans le README est le premier réflexe qu'on fait. Dommage.

Dans cette étude, on va rapporter le fonctionnement global de Maui. L'idée est de cerner le tout pour pouvoir plus tard l'interfacer en tant que composant UIMA.

## 2. Fiabilité de Maui

**TL;DR: Do not use Maui**

Le coup de la démo dans le README qui pointe sur une `404` et la réponse du maintainer à ce sujet dans une [issue](https://github.com/zelandiya/maui/issues/2) donne déjà un bon aperçu de la fiabilité de cette lib. Ensuite, un projet qui est maintenu ET utilisé devrait avoir beaucoup plus d'activités. Ici ce n'est pas le cas quand on regarde les commits. Le dernier commit touchant vraiment au code date du 7 septembre 2014. Le reste c'est du `pom.xml`.

La lib n'est plus maintenue c'est clair.

Une vraie documentation est inexistante aussi, forcément ça aide pas. Pour savoir comment l'utiliser, il faut regarder les tests. Et là on a un aperçu de l'API.

Puis on tombe sur ça par exemple: 
```java
MauiModelBuilder modelBuilder = new MauiModelBuilder();

// Settings for the model builder
modelBuilder.inputDirectoryName = trainDir;
modelBuilder.modelName = modelName;
modelBuilder.vocabularyFormat = format;
modelBuilder.vocabularyName = vocabulary;
```

Ça c'est du beau builder. Ok la fonction du builder est respectée. Mais son API est... inexistante. Un builder sans chaining c'est moche.  
Et pour en finir avec ce builder: un `MauiModelBuilder` construit un... `MauiFilter`.

![facepalm](http://i.imgur.com/iWKad22.jpg?fb) 

Puis ensuite ça continue et on trouve le `MauiTopicExtractor`: 

```java
// Run model builder
List<MauiDocument> trainingDocs = DataLoader.loadTestDocuments(trainDir);
MauiFilter mauiFilter = modelBuilder.buildModel(trainingDocs);
modelBuilder.saveModel(mauiFilter);

// Settings for topic extractor
MauiTopicExtractor topicExtractor = new MauiTopicExtractor();

topicExtractor.inputDirectoryName = testDir;
topicExtractor.modelName = modelName;
topicExtractor.vocabularyName = vocabulary;
topicExtractor.vocabularyFormat = format;
topicExtractor.setTopicProbability(0.0);

// Run topic extractor
topicExtractor.loadModel();
List<MauiDocument> testDocs = DataLoader.loadTestDocuments(testDir);
List<MauiTopics> allDocumentsTopics = topicExtractor.extractTopics(testDocs);
topicExtractor.printTopics(allDocumentsTopics);
```

Encore une fois, l'API donne envie. Il faut gérer à la main tout ses attributs.
Ensuite, il ne faut surtout pas oublier de faire `loadModel()` ! Sinon en faisant `extractTopics(...)`, bonjour le `NullPointerException`.

![facepalm](http://i.imgur.com/iWKad22.jpg?fb) 

Très clairement, le constructeur de `MauiTopicExtractor` devrait s'occuper de `loadModel()`. Mais pour ça il faudrait avoir un constructeur autre que celui par défaut des objets en Java. Et vu le nombre d'attributs de la classe, il faudrait une factory ou un vrai builder pour faciliter son utilisation.

En gros ça pourrait donner ça: 

```java 
TopicExtractorBuilder builder = new TopicExtractorBuilder();
builder
  .setInputDirectoryName(testDir)
  .setModelName(modelName)
  .setVocabularyName(vocabulary)
  .setVocabularyFormat(format)
  .setTopicProbability(0.0);

// Build a MauiTopicExtractor, its constructor take care of loading the model
MauiTopicExtractor topicExtractor = builder.build();
topicExtractor.extractTopics(testDocs);
```

On respirerait déjà mieux.

Bref. Cette lib n'a pas du tout été pensé pour être utilisée et améliorée. Mais d'un côté c'est compréhensible, personne ne l'utilise et elle n'est plus maintenue. CQFD.

## 3. Cas d'utilisation et mini-transposage UIMA

Evil copy/paste :smiling_imp: 

**Automatic tagging and keyphrase extraction - when topics are extracted from document text itself**
```
MauiModelBuilder -l data/automatic_tagging/train/ -m tagging_model  
MauiTopicExtractor -l data/automatic_tagging/test/ -m tagging_model  
```  
**Term assignment - when topics are taken from a controlled vocabulary in SKOS format**
```
MauiModelBuilder -l data/term_assignment/train/ -m assignment_model -v agrovoc -f skos  
MauiTopicExtractor -l data/term_assignment/test/ -m assignment_model -v agrovoc -f skos  
```
**Topic indexing with Wikipedia - when topics are Wikipedia article titles.** Note in this case WikipediaMiner needs to be installed and running first
```
MauiModelBuilder -l data/wikipedia_indexing/train/ -m indexing_model -v wikipedia -w enwiki@localhost  
MauiTopicExtractor -l data/wikipedia_indexing/test/ -m indexing_model -v wikipedia -w enwiki@localhost  
```

Ça c'est l'usage au terminal. Et c'est tout ce qu'on trouvera dans le wiki de Maui. Ça nous sera pas du tout utile pour l'intégration avec UIMA. Manquerait plus qu'à faire des appels systèmes. On va utiliser directement la lib. Mais pour ça, on est obliger de regarder le code.  

Assez rapidement on remarque que les résultats sont tous du format `MauiTopics`, avec comme attributs: 
```java 
private List<Topic> topics;
private String filePath;
private int possibleCorrect;
```

Les `MauiTopics` représentent les topics pour un document. D'où la liste de `Topic`.  
Cesire sur le gâteau, ces deux classes sont dans le package `util`. Ouais... bon passons.

Avec UIMA, il faudrait créer un Type System avec `DocumentTopics`, qui sera la réprésentation de `MauiTopics`, mais avec un nom plus intelligent. Et aussi `Topics` bien sûr.

Et en AnalysisEngine on aurait un `TopicExtractorAnalysisEngine` qui fera tout le nécessaire avec le MauiModelBuilder et le MauiTopicExtractor.

Niveau ressources, on aura les différents formats d'entrées possibles. Du texte simple, du vocabulaire au format SKOS et une dernière avec les données Wikipédia.

## 4. Conclusion

Je reste très dubitatif face au choix d'intégrer Maui dans UIMA. C'est possible et même facile, mais la lib ne donne pas envie. Du tout.

