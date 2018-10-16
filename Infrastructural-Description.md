# Description Infrastructurelle de l'Objet

Pour ce projet, nous aurons besoin d'une Raspberry PI 3 Model B+ surmontée d'une Grove Pi.

Pour réaliser notre projet, nous aurons besoin de différents capteurs et périphériques :
+ Caméra pour pouvoir récupérer des images ou des données vidéos
+ Microphone captant des instructions vocales
+ Hauts-parleurs pour pouvoir énoncer des informations grâce à une synthèse vocale

Aucun actionneur n'est nécessaire pour ce projet.

Nous aurons besoin de librairies permettant le traitement d'image avant de les envoyées telles que :
+ [OpenCV](https://opencv.org/) _(C++)_  
ou
+ [OpenCV-Python](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_bindings/py_table_of_contents_bindings/py_table_of_contents_bindings.html#py-table-of-content-bindings)

Pour la connectivité matérielle (réseau), la Raspberry PI 3 Model B+ est équippée d'une puce Wi-Fi et peut aussi communiquer en Bluetooth. Dans le cas où une connexion internet est nécessaire mais qu'il n'y a pas d'accès réseau à proximité, il sera toujours possible d'équiper l'objet d'une clé 4G pour lui fournir l'accès internet nécessaire.

Par ailleurs, sachant la complexité qu'implique la détection faciale un libraire ou un API est envisagé d'être utilisé pour pouvoir générer les statistiques nécessaires. De moment nous avons trouvé l'API [Betaface](https://www.betafaceapi.com/wpa/) qui semble bien complète, mais en étant payant la version gratuite présent quelques limitations au niveau de requêtes possibles par jour donc nous continuons à la recherche en essayant d'en trouver un plus adoptée à nos besoins.

Les différents environnement de développement seront les suivants :
+ C++ pour la partie de traitement logiciel des images
+ Node-Red sur Raspberry (basé sur serveur Node.js)

## Liste du matériel à acquérir et les informations pour les commandes associées
+ 1 [Caméra Raspberry Pi](https://www.amazon.fr/Raspberry-Pi-1080p-Module-Cam%C3%A9ra/dp/B01ER2SKFS/ref=sr_1_3?ie=UTF8&qid=1539728075&sr=8-3&keywords=Raspberry+Pi+Camera)
+ 1 [mini hauts-parleurs](https://www.amazon.fr/Aimant-Audio-Raspberry-Arduino-Haut-parleur/dp/B07CK8Q953/ref=sr_1_3?ie=UTF8&qid=1539728962&sr=8-3&keywords=enceintes+raspberry+pi)


