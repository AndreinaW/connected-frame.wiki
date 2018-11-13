# Description de l'architecture matérielle et logicielle du projet

## Architecture matérielle

Au niveau des composants et de l'architecture matérielle, nous avons une **Raspberry PI Model B+** qui sera le coeur de notre objet connecté. Sur un des ports USB de la Raspberry viendra se brancher une **carte son externe USB** qui accueillera un **microphone**. Toujours sur la **Raspberry** viendra se brancher une **caméra Raspberry PI** pour capturer vidéo et image.

La Raspberry sera surmontée d'une carte **Grove PI+** sur laquelle viendra se brancher un capteur de luminosité.  
La caméra embarquée et le capteur de luminosité viendront se placer sur la façade de l'objet.

Enfin nous disposerons d'enceintes **Bluetooth** qui communiqueront donc en via Bluetooth avec la Raspberry. Le Bluetooth étant un protocole de communication sans-fil, nous pourrons aisément disposer nos enceintes comme bon nous semble à condition bien sûr que celles-ci soient à porter de la Raspberry.

L'accès internet se fera via **Wi-Fi** préférentiellement. Si jamais aucun réseau Wi-Fi n'est détecté, alors il y aura toujours possibilité de se brancher directement en **Ethernet** (RJ-45).

## Description logicielle

Le projet sera basé sur du traitement de son environnement, aussi bien visuel que sonore, avant de mettre à disposition les résultats au propriétaire du cadre.

Ainsi nous disposeront d'un ensemble de logiciels embarqués sur la Raspberry directement, puis nous aurons aussi une partie serveur pour traiter puis exposer les données.

Dans un premier temps sur la Raspberry sera embarqué **OpenCV** pour effectuer un de la détection de visage uniquement ainsi que **Kalliope**, un assistant vocal totalement paramétrable. La communication du son en Bluetooth vers les enceintes depuis la Raspberry seront gérées par Kalliope mais peut aussi se faire via ligne de commande (**ALSA** : Advanced Linux Sound Architecture)