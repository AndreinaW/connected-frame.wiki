# Description de l'architecture matérielle et logicielle du projet

## Architecture matérielle

Au niveau des composants et de l'architecture matérielle, nous avons une **Raspberry PI Model B+** qui sera le coeur de notre objet connecté. Sur un des ports USB de la Raspberry viendra se brancher une carte son externe USB Cette dernière est surmontée

## Description logicielle

Le projet sera basé sur du traitement de son environnement, aussi bien visuel que sonore, avant de mettre à disposition les résultats au propriétaire du cadre.

Des capteurs seront donc disposés sur notre raspberry (caméra, le capteur de luminosité et micro) afin de capter son environnement. Par la suite, une phase de pré-traitement permettant de réduire à l'essentiel les données sera appliquée. Elles seront ensuite envoyées a différents services qui offrent une analyse détaillée de nos éléments (tels que le service Cloud Face API proposé par Microsoft Azure). Enfin, un serveur mettra a disposition les résultats qui pourront être récupérés via une API.

Des enceintes connecté par le bluetooth seront également disponibles et utilisées pour délivrer certains services. Par exemple, dans le cas de l'observation d'une oeuvre d'art, un visiteur fera une requête vocale. Le raspberry catpera l'audio et la soumettra à Kalliope (pile logicielle) qui est directement embarqué sur la cette dernière et qui nous servira de passerelle vers des services externes tels que les outils de traduction _Text-To-Speech_ ainsi que _Speech-To-Text_ nous permettant d'interpréter la demande et d'en extraire une réponse. Ainsi Les informations relatives à la demande seront alors prononcées par les enceintes. Le fait que on va utiliser les haut-parleurs avec un bluetooth va permettre de les place dans l'endroit conçu pour ca.

L' integrité sera placer dans un boîtier de forme rectangulaire qui aura une découpure pour que le camera et le capteur de luminosité puissent capter son environment.
