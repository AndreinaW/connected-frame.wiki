# Workflow

Ci-dessous est décrit le workflow des données et des différentes interactions aussi bien entre la partie embarquée (Raspberry PI) que la partie serveur. Nous allons chercher à expliquer du mieux possible toutes les étapes nécessaires à la réalisation et la validation d'un scénario.

Prenons le scénario 1 où le contexte est le musée. Nous allons nous concentrer sur l'interaction avec la caméra.
1. Tout d'abord une personne va venir se positionner devant l'objet. La [caméra](https://www.amazon.fr/Raspberry-Pi-1080p-Module-Cam%C3%A9ra/dp/B01ER2SKFS/ref=sr_1_3?ie=UTF8&qid=1539728075&sr=8-3&keywords=Raspberry+Pi+Camera) va venir capter l'image.  
Plus **précisément** nous pensons prendre des photos à intervalle régulier et traiter ces photos pour détecter la présence d'un visage. A partir du moment où un visage est détecté, on changera très certainement de mode de capture photo (fréquence de capture image augmentée etc...)
Pour prendre des images avec une caméra sur raspberry on peut dans un premier temps utiliser les commandes suivantes `raspistill -o image.jpg` ainsi que `raspivid -o video.h264 -t 10000`. C'est possible aussi d'utiliser python pour la manipuler comme est montré dans ce [tutorial](https://projects.raspberrypi.org/en/projects/getting-started-with-picamera). Egalement on pourrait se servir de node red afin des captures des images, en utilisant le plug in 'node-red-contrib-camerapi' pour récupérer les images de respberry pi. Voici le tutorial de simple utilisation : [tutorial_node-red-contrib-camerapi](https://www.youtube.com/watch?v=2FgPskh7VnU).






