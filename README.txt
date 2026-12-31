PALET’APÉRO v2.5 — prototype expérimental

Fichiers à placer ensemble à la racine du dépôt GitHub Pages :
- index.html
- sw.js
- manifest.webmanifest
- opencv.js

Fonctions :
- Score LISSES / RAYÉS, annulation, nouvelle partie, victoire à 13 et animation RENCONTRE.
- Ouverture du mode mesure : demande des autorisations au premier appui et lancement de la caméra.
- Viseur à deux cercles utilisant les capteurs d’orientation, capture automatique après alignement stable.
- Arrêt de la caméra au retour au score et relance à chaque nouvelle mesure.
- Recherche expérimentale des quatre bords de la surface grise, redressement projectif, détection des palets et du maître, classement des distances bord à bord.
- Maximum attendu : 12 palets et un maître.

IMPORTANT : prototype non homologué. La détection automatique des bords et des objets peut échouer selon la lumière, les reflets, les ombres, les contrastes et le cadrage. Les distances sont indicatives et ne doivent pas servir à arbitrer un match. Le redressement suppose une surface de jeu carrée de 450 x 450 mm : cette dimension et l’échelle doivent être confirmées sur le plateau réel.

Utilisation : décompresser l’archive et téléverser les cinq fichiers à la racine du dépôt GitHub Pages, en remplaçant les fichiers existants. Ouvrir le site en HTTPS dans Safari. La première autorisation caméra/capteurs nécessite une action de l’utilisateur ; le navigateur ne permet pas de demander ces permissions silencieusement au chargement.
