# API utilisées :

### Reconnaissance facial et d'expression
Sachant la complexité qu'implique la détection faciale une API sera utilisée pour pouvoir générer les statistiques nécessaires. Nous avons trouvé l'API [Face++](https://www.faceplusplus.com/) qui est capable de détecter les visages, les émotions et de faire des analyses pour obtenir des données comme l'age, le sexe et l'ethnicité de la personne. Dans sa version gratuite il offre la possibilité d'utiliser toutes les fonctionnalités, mais avec une limite d'une requête par seconde ce qui ne sera pas un problème pour la création de notre prototype.

### Reconnaissance vocale
Pour effectuer la reconnaissance vocale nous allons utiliser [Kalliope](https://kalliope-project.github.io/) qui est un assistant vocal personnel. Il est en attente des questions d'un utilisateur pour ensuite les analyser puis donner une réponse. Éventuellement nous pourrions utiliser [Gladys](https://raspbian-france.fr/gladys-3-raspberry-pi/) qui est aussi un assistant vocal.

# API proposées :

+ Changement du comportement de l'objet
+ Récupération des données collectées

Les API proposées offriront différents services sur l'objet. Bien que la première n'aura besoin d'aucune autre API, la seconde sera le résultat de traitement entre une multitude d'API. En effet, le but étant d'offrir des statistiques et des services divers relatifs a l'environnement du cadre augmenté, il est nécessaire de traiter les données acquises par nos capteurs. 


Les données brutes captées seront pré-traitées par l'objet avant d’être envoyées sur une API de traitement correspondant a leur nature. Une fois les analyses effectuées, le raspberry sera en mesure d'exposer ces éléments pour qu'ils soient récupérés par le propriétaire du cadre.


