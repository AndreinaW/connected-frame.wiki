# Description de l'architecture matérielle et logicielle du projet

## Description logicielle

Le projet sera basé sur du traitement de son environnement, aussi bien visuel que sonore, avant de mettre à disposition les résultats au propriétaire du cadre.

Des capteurs seront donc disposés sur notre raspberry (caméra, le capteur de luminosité et micro) afin de capter son environnement. Par la suite, une phase de pré-traitement permettant de réduire à l'essentiel les données sera appliquée. Par la suite, elles seront envoyées a différents services qui offrent une analyse détaillée de nos éléments. Enfin, un serveur mettra a disposition les résultats qui pourront être récupérés via une API.

Des enceintes connecté par le bluetooth seront également disponibles et utilisées pour délivrer certains services. Par exemple, dans le cas d'une oeuvre, un visiteur fera une requête vocale. Le raspberry enverra l'audio à une API nous permettant d'interpréter la demande et d'en extraire les intérêts. Les informations relatives à la demande seront alors prononcées par les enceintes. Le fait que on va utiliser les haut-parleurs avec un bluetooth va permettre de les place dans l'endroit conçu pour ca.

L' integrité sera placer dans un boîtier de forme rectangulaire qui aura une découpure pour que le camera et le capteur de luminosité puissent capter son environment.
