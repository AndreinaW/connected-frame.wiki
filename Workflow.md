# Workflow

## Introduction

Ci-dessous est décrit le workflow des données et des différentes interactions aussi bien entre la partie embarquée (Raspberry PI) que la partie serveur. Nous allons chercher à expliquer du mieux possible toutes les étapes nécessaires à la réalisation et la validation d'un scénario.

## Workflow scénario 1

Prenons le scénario 1 où le contexte est le musée. Nous allons nous concentrer sur l'interaction avec la caméra.
1. Tout d'abord une personne va venir se positionner devant l'objet. La [caméra](https://www.amazon.fr/Raspberry-Pi-1080p-Module-Cam%C3%A9ra/dp/B01ER2SKFS/ref=sr_1_3?ie=UTF8&qid=1539728075&sr=8-3&keywords=Raspberry+Pi+Camera) va venir capter l'image.  
Plus **précisément** nous pensons prendre des photos à intervalle régulier et traiter ces photos pour détecter la présence d'un visage. A partir du moment où un visage est détecté, on changera très certainement de mode de capture photo (fréquence de capture image augmentée etc...)
Pour prendre des images avec une caméra sur raspberry on peut dans un premier temps utiliser les commandes suivantes `raspistill -o image.jpg` ainsi que `raspivid -o video.h264 -t 10000`. C'est possible aussi d'utiliser python pour la manipuler comme est montré dans ce [tutorial](https://projects.raspberrypi.org/en/projects/getting-started-with-picamera). Egalement on pourrait se servir de node red afin des captures des images. En utilisant le plug in 'node-red-contrib-camerapi' on récupére les images de respberry pi. Voici le tutorial de simple utilisation : [tutorial_node-red-contrib-camerapi](https://www.youtube.com/watch?v=2FgPskh7VnU).
2. Une fois la photo capturée c'est à OpenCV de prendre le relais pour traiter l'image. On cherchera dans un premier à détecter la présence d'un visage comme dit précédemment.
3. Une fois la présence d'une personne détectée, alors, on prendra des images à intervalle plus rapprochés (comme décris dans le 1.). On se servira de OpenCV pour faire du traitement d'image (détourage du visage, couleur de l'image en noire et blanc) pour réduire la taille de l'image (pour optimiser la vitesse de traitement ?) et pouvoir extraire des données depuis ces images traitées
4. Nous prévoyons d'envoyer les données extraites (_soit les statistiques liées au visage des personnes s'étant présentées face à l'objet_) à intervalle régulier (1h, 2h, 24h).
5. Notre serveur sera écrit en **Python** et communiquera avec une base de données **MongoDB**.

Pour faire les étapes précédentes on prévoit d'utiliser **node-red** pour faciliter toute la communication entre le serveur sur lequel nous enverrons nos statistiques et la raspberry sur laquelle seront récoltées les données.

C'est ce même serveru qui sera donc responsable d'afficher les données lorsque les utilisateurs finaux voudront consulter les statistiques.

## Workflow scénario 2

Dans cette partie sera détaillée le workflow en prenant en compte le scénario dans lequel un utilisateur utilisera à la fois le microphone embarqué et où les enceintes elles aussi embarquées devront émettre du son (synthèse vocale). Pour effectuer la reconnaissance vocal on va utiliser [Kalliope](https://kalliope-project.github.io/) est un assistant vocal personnel. Il attends les question de côté l' utilisatuer pour ensuite les analyser puis donner une réponse. Eventuallement on pourrais utiliser [Gladys](https://raspbian-france.fr/gladys-3-raspberry-pi/).


### Questions

Questions : est-ce que l'on peut poser comme hypothèse que l'on aura toujours un accès internet à disposition (pour éviter d'introduire l'achat d'une clé 4g etc...) ?
