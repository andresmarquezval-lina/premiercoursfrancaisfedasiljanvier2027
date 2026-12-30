# Bonjour, je me présente ! — FLE Fedasil 2027

Site statique, sans dépendance externe ni inscription. Onze étapes : identité, salutations, prénom/nom, âge, pays/ville, nationalité, tu/vous, questions et prononciation, présentation, mission, bilan.

## GitHub Pages
1. Décompresser l'archive.
2. Téléverser **le contenu** du dossier (index.html, style.css, data.js, app.js, assets/) à la racine d'un dépôt GitHub. Garder les noms et dossiers.
3. Settings → Pages → Deploy from a branch → main / (root) → Save.
4. Ouvrir le lien GitHub Pages en HTTPS. Les vidéos sont stockées dans assets/ et fonctionnent sans CDN.

Pour tester en local, ouvrir index.html (ou utiliser un serveur local : python -m http.server 8000, puis http://localhost:8000). Les vidéos et exercices sont autonomes ; la synthèse vocale dépend des voix françaises disponibles sur le navigateur. Le micro nécessite HTTPS ou localhost, une permission et un navigateur compatible. Les enregistrements restent en mémoire, ne sont pas envoyés et sont perdus en quittant l'étape. La progression et les réponses aux quiz sont dans localStorage, la fiche personnelle et les rencontres en mémoire seulement. Le bouton Imprimer produit la fiche mémo, pas toutes les pages du cours.

Les quatre vidéos originales sont intégrées avec leurs noms simplifiés. Le PDF source a servi à la conception des activités : les informations vérifiées à partir de la fiche ont été utilisées, les exercices de prononciation complémentaires sont explicitement distingués de la vidéo. Les pistes audio des vidéos n'ont pas fait l'objet d'une transcription vérifiée. Les images sont des photogrammes des vidéos fournies. Vérifier les droits de diffusion des vidéos avant publication publique.

Modifications : data.js contient le contenu pédagogique et les aides EN/AR ; app.js contient l'interactivité ; style.css contient la charte.
