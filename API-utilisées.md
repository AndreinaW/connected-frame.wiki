# API utilisées :

### Reconnaissance facial et d'expression
Sachant la complexité qu'implique la détection faciale une API sera utilisée pour pouvoir générer les statistiques nécessaires. Nous avons trouvé l'API [Face++](https://www.faceplusplus.com/) qui est capable de détecter les visages, les émotions et de faire des analyses pour obtenir des données comme l'age, le sexe et l'ethnicité de la personne. Dans sa version gratuite il offre la possibilité d'utiliser toutes les fonctionnalités, mais avec une limite d'une requête par seconde ce qui ne sera pas un problème pour la création de notre prototype.

### Reconnaissance vocale
Pour effectuer la reconnaissance vocale nous allons utiliser [Kalliope](https://kalliope-project.github.io/) qui est un assistant vocal personnel. Il est en attente des questions d'un utilisateur pour ensuite les analyser puis donner une réponse. Éventuellement nous pourrions utiliser [Gladys](https://raspbian-france.fr/gladys-3-raspberry-pi/) qui est aussi un assistant vocal.

# API proposées :

+ Changement du comportement de l'objet
+ Récupération des données collectées

Les API proposées offriront différents services sur l'objet. Bien que la première n'aura besoin d'aucune autre API, la seconde sera le résultat de traitement entre une multitude d'API. En effet, le but étant d'offrir des statistiques et des services divers relatifs a l'environnement du cadre augmenté, il est nécessaire de traiter les données acquises par nos capteurs. Pour pouvoir mettre en place la possibilité de changement de comportement de l'objet on va créer les variables, qui vont représentés chacune une de capteur dont notre objet. Elle vont prendre une de deux valeurs possibles: ACTIVE/INACTIVE pour pouvoir caractérisé l'état de capteur afin de définir si on va s'en servir ou pas.

Les données brutes captées seront pré-traitées par l'objet avant d’être envoyées sur une API de traitement correspondant a leur nature. Une fois les analyses effectuées, le raspberry sera en mesure d'exposer ces éléments pour qu'ils soient récupérés par le propriétaire du cadre.

On va pouvoir également rajouter les données dans notre objet. Les données vont être représentées en tant que les fichiers contenant le liens vers les sites web où se trouve les fichiers audios. Dans le cas où on va utiliser notre objet pour transformer les informations via les haut-parleurs(par example les publicités, une description des peintures) on va se servir de ceux fichiers audios.


On pourrait utiliser API de type REST car elle garanti un simplicité et clarté. Les réponses du serveur pour les API REST vont être délivrées dans le format JSON. Pour définir les requêtes que le client peut effectuer on va utiliser les méthodes suivantes:

+ dans les cas de changement du comportement de l'objet on aura: 

Pour pouvoir changé les valeurs de l'état des capteurs on va utiliser:

/PATCH/state/camera - changer la valeur de l'état de la camera

/PATCH/state/microphone - changer la valeur de l'état du microphone

/PATCH/state/speakers - changer la valeur de l'état des hautes-parleurs

/PATCH/state/lightsensor - changer la valeur de l'état du capteur de luminosité

Correspondent, pour pouvoir récupérer la valeur de de l'état des capteurs:

/GET/state/camera 
/GET/state/microphone
/GET/state/speakers
/GET/state/lightsensor

+ dans les cas de récupération des données collectées on va avoir:

/GET/data - pour récupérer les données collectées

/POST/audiofiles - pour pouvoir transmettre les fichiers contenant les liens vers les fichiers audios




