Pour le planning à vernir nous utiliserons un approche Agile basé sur des sprints pour un développement itérative. Voici les différents sprints:

## Sprint 1

Mise en place des capteurs, de la lecture primaire de leurs valeurs et de l'environnement de travail. Ajout des services à minima (Kalliope et OpenCV). Envoi d'une image à la détection d'un visage vers Face API puis émission vers le service de statistiques. Requête utilisateur vers Kalliope et transmission de la réponse obtenue (aussi via Kalliope) sur une enceinte Bluetooth.

## Sprint 2

Mise en place des capteurs et intégration OpenCV et Kalliope sur une seule et unique Raspberry. Fabrication de maquette de boîtier pour notre objet en utilisant le logiciel conçu pour ca.

## Sprint 3

Implémenter une détection de visage plus fine sur OpenCV pour ne pas lancer d'appel inutiles. Déclencher Kalliope uniquement à la détection d'un visage. Extraction de plusieurs données et exposition sur l'API de notre service. Modélisation de l'enveloppe basique pour le raspberry. Implementation d'un walking skeleton de API qui va permettre de rajouter des questions/réponses aux qui Kalliope va répondre.

## Sprint 4

Exposition des données de notre service sous forme statistiques basiques (moyenne, répartition, etc.). Modélisation complète de l'enveloppe. Exposition des données de notre service sous forme visuelles (graphe, charte, etc.). Impression d'enveloppe et correction de modèle s'il faut. La suite du développement de API questions/réponses pour Kalliope.  

## Sprint 5

Différenciation de 2 visages et de leurs évolutions distinctes basiques (position sur l'image). Impression d'enveloppe.  Implementation des méthodes qui vont nous permettre de retrouver parmis toutes les données, seulement ceux qui regarde les personage avec caractéristiques données, pour en ensuite récupérer des informations. Ainsi on va pouvoir avoir des statistiques concentré seulement une catégorie donnée. Example: dans le cas des sociétés d'optique on va devoir fournir seulement des statistiques sur des personnes qui portent des lunette afin de savoir dans quels endroits placer des publicités pour viser le plus grand nombre des personnes.

## Sprint 6 

Différenciation de plusieurs visages intelligente (reconnaissance de visage). Application des algorithmes plus compliqués. 

## Sprint 7

Implémentation du capteur de luminosité avec levé d'alerte a partir d'un certain seuil. La mise en place du service de message afin d' informer les propriétaires de l'objet si la valeur maximale du seuil de luminosité est dépassée depuis un certain temps.

## Sprint 8

Mise en place physique du projet, avec intégration du système dans notre enveloppe. 

## Sprint 9

Finalisation du produit, nettoyage et mise en production.