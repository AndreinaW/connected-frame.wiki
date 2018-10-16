# Description de l'architecture matérielle et logicielle du projet


Description logicielle

Le projet sera basé sur du traitement de son environnement, aussi bien visuel que sonore, avant de mettre a disposition les résultats au propriétaire du cadre.

Des capteurs seront donc disposés sur notre raspberry (caméra et micro) afin de capter son environnement. Par la suite, une phase de pré-traitement permettant de réduire a l'essentielle les données sera appliquée. Par la suite, elles seront envoyées a différents services qui offrent une analyse détaillée de nos éléments. Enfin, un serveur mettra a disposition les résultats qui pourront être récupéré via une API.

Des enceintes seront également disponible et utilisée pour délivrer certains services. Par exemple, dans le cas d'une oeuvre, un visiteur fera une requete vocale. Le raspberry enverra l'audio a une API nous permettant d'interpréter la demande et d'en extraire les intérêts. Les informations relatives a la demande seront alors prononcée par les enceintes.