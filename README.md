🖐️ Gesture Controller
Une application web interactive permettant de contrôler le comportement de la page à l'aide de gestes de la main, alimentée par MediaPipe Hands.

📖 Présentation
Ce projet démontre l'intégration de la vision par ordinateur dans le navigateur. Il permet aux utilisateurs d'interagir avec une interface web sans contact, en utilisant uniquement une webcam.

🛠️ Fonctionnalités
Contrôle d'affichage : Ouvrir la main affiche une boîte d'information ; fermer le poing la masque.

Navigation gestuelle : Utiliser le geste "pince" (pouce et index repliés) permet de faire défiler la page (scroll) vers le haut ou vers le bas en déplaçant la main verticalement.

Traitement en temps réel : Analyse des 21 points de repère de la main directement côté client.

⚙️ Stack Technique
Frontend : HTML5, CSS3 (Flexbox), JavaScript (Vanilla).

IA/Vision : MediaPipe Hands (chargé via CDN).

📂 Structure du dépôt
Plaintext
├── index.html    # Structure et balises MediaPipe
├── style.css     # Mise en page et design responsive
└── script.js     # Logique de détection et contrôle du DOM
🚀 Mise en route
Clonez ce dépôt sur votre machine.

Utilisez un serveur local (comme Live Server sur VS Code) pour ouvrir index.html.

Autorisez l'accès à votre webcam.

Note : L'accès à la caméra nécessite un serveur local ou une connexion HTTPS. Les navigateurs restreignent l'accès getUserMedia sur les fichiers locaux simples (file://).
