Palet’Apéro — prototype v2.2

OpenCV.js est inclus localement dans ce projet (fichier opencv.js).
Le fichier inclut également son module WebAssembly : aucun téléchargement séparé n'est requis.
Aucune application OpenCV n'est à installer sur l'iPhone.

Mise en ligne initiale :
1. Publier tous les fichiers de ce ZIP sur un hébergement HTTPS (par exemple GitHub Pages).
2. Ouvrir l'adresse dans Safari sur l'iPhone.
3. Ajouter à l'écran d'accueil.
4. Laisser la première ouverture se terminer avec Internet : le service worker met en cache
   index.html, le manifeste et opencv.js (environ 11 Mo).
5. Après activation du cache, l'application peut démarrer hors connexion.

Important : le service worker ne peut être installé qu'en HTTPS (ou localhost).
Le prototype de mesure reste expérimental et les distances ne sont pas certifiées pour arbitrage.
