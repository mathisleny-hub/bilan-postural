# Bilan postural

Application web pour tablette : la caméra suit le squelette du patient (MediaPipe Pose, dans le navigateur), affiche les angles articulaires en direct, compte les répétitions et produit un rapport de séance.

Aucune vidéo ni donnée patient n'est envoyée : tout le calcul se fait sur l'appareil.

Mesures estimées sur une image 2D, sans valeur diagnostique.

Bibliothèque : [@mediapipe/tasks-vision](https://www.npmjs.com/package/@mediapipe/tasks-vision) 1.3.0 (Apache 2.0), modèles Pose Landmarker de Google.
