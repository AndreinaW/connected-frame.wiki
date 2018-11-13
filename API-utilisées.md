# API utilisées :

## Détection, reconnaissance et émotion faciale

Nous utiliserons l'API qui se nomme [Face API](https://azure.microsoft.com/en-us/services/cognitive-services/face/) proposé par le service Cloud [Microsoft Azure](https://azure.microsoft.com/en-us/). Il y a plusieurs API proposées au sein même de ce service notamment les API : [Detect](https://westcentralus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f30395236), [Find Similar](https://westcentralus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f30395237), [Group](https://westcentralus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f30395238), [Identify](https://westcentralus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f30395239), [Verify](https://westcentralus.dev.cognitive.microsoft.com/docs/services/563879b61984550e40cbbe8d/operations/563879b61984550f3039523a).
Acutellement, un compte Microsoft Azure en contrat gratuit permet de profiter du service **Face API** avec **20** requêtes par minutes maximum ainsi qu'une limite de **30'000** requêtes par mois sur ce service, et cela indéfiniement.

## Text To Speech et Speech To Text

Pour cette partie de reconnaissance vocale nous allons utiliser [Kalliope](https://kalliope-project.github.io/) qui est un assistant vocal personnel. Il permettra en fait d'agir comme passerelle vers des services consommés de _Text-To-Speech_ ainsi que _Speech-To-Text_. Kalliope permet de définir quel est le fournisseur de ces services que nous souhaitons consommés, offrant ainsi plus de flexibilité si jamais un des services consommé venait à ne plus être accessible, nous pourrions ainsi aisément en changer.

# API proposées :

+ Changement du comportement de l'objet
+ Récupération des données collectées

Les API proposées offriront différents services sur l'objet. Bien que la première n'aura besoin d'aucune autre API, la seconde sera le résultat de traitement entre une multitude d'API. En effet, le but étant d'offrir des statistiques et des services divers relatifs a l'environnement du cadre augmenté, il est nécessaire de traiter les données acquises par nos capteurs. Pour pouvoir mettre en place la possibilité de changement de comportement de l'objet on va créer les variables, qui vont représentés chacune une de capteur dont notre objet. Elle vont prendre une de deux valeurs possibles: ACTIVE/INACTIVE pour pouvoir caractérisé l'état de capteur afin de définir si on va s'en servir ou pas.

Les données brutes captées seront pré-traitées par l'objet avant d’être envoyées sur une API de traitement correspondant a leur nature. Une fois les analyses effectuées, le raspberry sera en mesure d'exposer ces éléments pour qu'ils soient récupérés par le propriétaire du cadre.

On va pouvoir également rajouter les données dans notre objet. Les données vont être représentées en tant que les fichiers contenant le liens vers les sites web où se trouve les fichiers audios. Dans le cas où nous allons utiliser notre objet pour transformer les informations via les haut-parleurs (par example les publicités, une description des peintures) on va se servir de ces fichiers audios.


Nous utiliserons des API de type REST car elles garantissent simplicité et clarté. Les réponses du serveur pour les API REST vont être délivrées dans le format JSON. Pour définir les requêtes que le client peut effectuer on va utiliser les méthodes suivantes :

+ API de changement du comportement de l'objet :
    + Changement des valeurs d'état des capteurs :

    | Chemins                  | Action                                              |
    |:-------------------------|:----------------------------------------------------|
    | /PATCH/state/camera      | Change la valeur de l'état de la camera             |
    | /PATCH/state/microphone  | Change la valeur de l'état du microphone            |
    | /PATCH/state/speakers    | Change la valeur de l'état des hautes-parleurs      |
    | /PATCH/state/lightsensor | Change la valeur de l'état du capteur de luminosité |
    + Récupération des valeurs d'état des capteurs :

    | Chemins                | Action                                                |
    |:-----------------------|:------------------------------------------------------|
    | /GET/state/camera      | Récupère la valeur de l'état de la camera             |
    | /GET/state/microphone  | Récupère la valeur de l'état du microphone            |
    | /GET/state/speakers    | Récupère la valeur de l'état des hautes-parleurs      |
    | /GET/state/lightsensor | Récupère la valeur de l'état du capteur de luminosité |

  + Création des valeurs d'état des capteurs :

    | Chemins                | Action                                                |
    |:-----------------------|:------------------------------------------------------|
    | /POST/state/camera     | Crée la valeur de l'état de la camera             |
    | /POST/state/microphone | Crée la valeur de l'état du microphone            |
    | /POST/state/speakers   | Crée la valeur de l'état des hautes-parleurs      |
    | /POST/state/lightsensor| Crée la valeur de l'état du capteur de luminosité |

+  API de récupération des données collectées par les capteurs :

| Chemins          | Action                                                             |
|:-----------------|:-------------------------------------------------------------------|
| /GET/data        | Récupére les données collectées (statistiques "_en vrac_")         |
| /POST/audiofiles | Transmet les fichiers contenant les liens vers les fichiers audios |


