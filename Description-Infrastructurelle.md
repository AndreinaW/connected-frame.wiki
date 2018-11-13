# Description Infrastructurelle de l'Objet

Pour ce projet, nous aurons besoin d'une Raspberry PI 3 Model B+ surmontée d'une Grove Pi. Ainsi comme différents capteurs et périphériques :

+ Caméra pour pouvoir récupérer des images ou des données vidéos
+ Microphone captant des instructions vocales
+ Hauts-parleurs pour pouvoir énoncer des informations grâce à une synthèse vocale
+ Capteur de luminosité pour détecter si c'est possible utiliser la camera

Aucun actionneur n'est nécessaire pour ce projet.

Nous aurons besoin de bibliothèques permettant le traitement et la détection de visage telles que :
+ [OpenCV](https://opencv.org/) _(C++)_  
ou
+ [OpenCV-Python](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_bindings/py_table_of_contents_bindings/py_table_of_contents_bindings.html#py-table-of-content-bindings)

Pour la connectivité matérielle (réseau), la Raspberry PI 3 Model B+ est équipée d'une puce Wi-Fi et peut aussi communiquer en Bluetooth. Dans le cas où une connexion internet est nécessaire mais qu'il n'y a pas d'accès réseau à proximité (que ce soit filaire ou non filaire), il sera toujours possible d'équiper l'objet d'une clé 4G pour lui fournir l'accès internet nécessaire.

Les différents environnement de développement seront les suivants :
+ C++/Python pour la partie de traitement logiciel des images
+ Node-Red sur Raspberry (basé sur serveur Node.js)