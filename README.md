🖐️ Gesture Controller : Web & MediaPipe
Un projet éducatif qui permet de contrôler une page web à l'aide de gestes de la main, grâce à la bibliothèque MediaPipe Hands de Google.

Ce projet démontre comment intégrer la vision par ordinateur directement dans le navigateur en utilisant JavaScript, sans avoir besoin d'installer de backend complexe.

🚀 Fonctionnalités
Contrôle visuel : Affichez ou masquez une boîte d'information en ouvrant ou fermant la main.

Navigation gestuelle : Faites défiler la page (scroll) vers le haut ou vers le bas en utilisant le geste "pince" (pouce + index fermés).

Temps réel : Analyse fluide des 21 points de repère (landmarks) de la main via la webcam.

🛠️ Stack Technique
HTML5 : Structure sémantique de la page.

CSS3 : Mise en page (Flexbox) et design réactif.

JavaScript (Vanilla) : Logique métier et manipulation du DOM.

MediaPipe Hands : Bibliothèque de vision par ordinateur pour la détection de points clés sur la main, chargée via CDN.

📂 Structure du projet
Plaintext
├── index.html    # Structure principale de l'application
├── style.css     # Design, animations et mise en page
├── script.js     # Logique de détection et manipulation du DOM
└── README.md     # Documentation du projet
⚙️ Comment ça marche ?
Initialisation : Le script initialise l'objet Hands avec une configuration de précision (minDetectionConfidence: 0.7) et charge le modèle depuis le CDN de MediaPipe.

Flux vidéo : La bibliothèque Camera capture les frames en temps réel et les envoie au modèle pour analyse.

Analyse des Landmarks :

Le modèle renvoie 21 points (coordonnées x, y, z).

isHandOpen() : Calcule la distance entre le bout des doigts et le poignet pour déterminer si la main est ouverte.

isThumbAndIndexClosed() : Vérifie si le pouce et l'index sont repliés vers le poignet pour activer la fonction de scroll.

Réaction (DOM) : JavaScript modifie dynamiquement la propriété CSS display de la boîte d'info ou exécute window.scrollBy() selon la position verticale du poignet.

📦 Installation
Aucune installation de dépendances (npm/yarn) n'est requise. Il suffit de :

Cloner ce dépôt.

Ouvrir index.html dans un navigateur moderne (Chrome/Edge recommandés).

Autoriser l'accès à la webcam lorsqu'il est demandé.

Note importante : Pour que la caméra fonctionne, la page doit être servie via un serveur local (ex: extension Live Server sur VS Code) ou via HTTPS, car les navigateurs bloquent l'accès à la caméra sur les fichiers locaux (file://).
