# Description de la Logique de Composition entre API

API utilisées :

+ Reconnaissance d'expression : On va utiliser un service web [Betaface](https://www.betafaceapi.com/wpa/) qui permet la détection facial et reconnaissance facial. 
+ Reconnaissance vocale: Pour la reconnaissance vocal on va utiliser [Kalliope](https://kalliope-project.github.io/) est un assistant vocal personnel. Il attends les question de côté l' utilisatuer pour ensuite les analyser puis donner une réponse. Eventuallement on pourrais utiliser également [Gladys](https://raspbian-france.fr/gladys-3-raspberry-pi/).

API proposées :

+ Changement du comportement de l'objet
+ Récupération des données collectées

Les API proposées offriront différents services sur l'objet. Bien que la première n'aura besoin d'aucune autre API, la seconde sera le résultat de traitement entre une multitude d'API. En effet, le but étant d'offrir des statistiques et des services divers relatifs a l'environnement du cadre augmenté, il est nécessaire de traiter les données acquises par nos capteurs. 

Les données brutes captées seront pré-traitées par l'objet avant d’être envoyées sur une API de traitement correspondant a leur nature. Une fois les analyses effectuées, le raspberry sera en mesure d'exposer ces éléments pour qu'ils soient récupérés par le propriétaire du cadre.


