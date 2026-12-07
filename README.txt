BESANÇON AUTREFOIS — Créateur de pages, accueil et carte
=========================================================

CONTENU DU DOSSIER
------------------
besancon-autrefois/
├─ index.html       ← page d'accueil plein écran
├─ accueil.webp     ← image de fond d'accueil (1920 × 1080 px)
├─ carte.html       ← carte interactive OpenStreetMap
├─ outil.html       ← éditeur de pages (pour vous, à NE PAS mettre en ligne)
├─ page1.html       ← exemple généré par l'outil (à remplacer par vos pages)
├─ images/          ← images d'exemple puis vos photos
└─ README.txt       ← ce mode d'emploi

PAGE D'ACCUEIL ET IMAGE
-----------------------
index.html utilise accueil.webp, placé dans le même dossier. L'image
fournie fait 1920 × 1080 px (format paysage 16:9, WebP). Elle remplit
l'écran avec un recadrage automatique ; sur téléphone, les côtés de
l'image peuvent être recadrés pour garder la hauteur plein écran.
Pour changer l'image, remplacez accueil.webp par votre fichier en gardant
exactement ce nom et cet emplacement. Le bouton « Entrez » ouvre page1.html.

CRÉER UNE PAGE
--------------
1. Ouvrez outil.html dans votre navigateur (double-clic).
2. Réglez la page dans le panneau de gauche : nom du fichier, navigation,
   fond, titre et présentation des légendes.
3. Dans « Photos et légendes », ajoutez une photo ou un emplacement vide.
   - Choisissez un fichier : il est automatiquement réduit (960 px max)
     et converti en WebP.
   - Format d'affichage : Horizontal 960×540 / Vertical 540×960 /
     Carré 960×960 / Libre.
   - Placez la légende en dessous, à gauche, à droite ou sur la largeur.
   - Le champ GPS est facultatif : latitude, longitude en degrés décimaux,
     par exemple 47.23780, 6.02410. Quatre à cinq décimales donnent
     une précision d'environ 10 m ou meilleure.
4. Cliquez « Aperçu visiteur » pour vérifier la page (cliquez une photo
   pour la voir en plein écran).
5. Cliquez « Exporter la page HTML » : un seul fichier HTML contenant
   le HTML, le CSS et le JavaScript est téléchargé.
6. Téléchargez aussi les images converties et placez-les dans le dossier
   images/, à côté des pages HTML.

REPRENDRE UNE PAGE PLUS TARD
----------------------------
Deux façons sont disponibles dans l'en-tête de l'outil :

A. « Reprendre une page HTML » : sélectionnez une page exportée par cet
   outil. Les blocs, photos référencées, légendes, réglages, coordonnées
   GPS et navigation sont rechargés dans l'éditeur. Vous pouvez ajouter
   une photo dans un emplacement réservé sans perdre les précédentes.
   Gardez le dossier images/ à côté de outil.html pour que les photos
   existantes apparaissent aussi dans l'aperçu. Rangez aussi vos pages
   exportées dans votre dossier de projet.

B. « Sauvegarder le projet .json » puis « Ouvrir un projet .json » :
   c'est la sauvegarde la plus complète, car elle conserve aussi les
   images converties dans le fichier de projet. Gardez ce fichier avec
   votre travail, surtout si vous reprenez le projet sur un autre
   ordinateur ou dans un autre dossier.

Les brouillons sont également sauvegardés automatiquement dans le
navigateur utilisé.

ENCHAÎNER LES PAGES
-------------------
Avant d'exporter page1.html, renseignez page2.html dans « Page suivante »
si vous prévoyez une suite. Pour page2.html, indiquez page1.html en
« Page précédente », puis page3.html en « Page suivante », et ainsi de
suite. Chaque page aura également les boutons Accueil et Carte.

CARTE ET COORDONNÉES GPS
------------------------
La carte.html s'appuie sur Leaflet et sur le fond OpenStreetMap. Elle
recherche automatiquement page1.html, page2.html, etc., dans le même
dossier que carte.html ; la recherche s'arrête au premier numéro absent.
Gardez donc les noms de pages consécutifs, sans saut (page1, page2,
page3…). Les repères apparaissent pour les photos qui ont des coordonnées
GPS valides. Cliquez sur un repère rond pour voir une miniature, le titre,
la légende et un lien vers la page photo.

Les coordonnées sont exportées dans l'attribut data-gps du bloc
<figure class="bloc">. La carte lit les éléments .bloc[data-gps]. Elle
nécessite une connexion Internet pour charger le plan et Leaflet. Pour
lire les pages voisines, elle doit être ouverte depuis un site en http/https
ou un serveur local : le double-clic sur carte.html (file://) bloque
souvent la lecture des autres fichiers pour des raisons de sécurité.
L'attribution OpenStreetMap est affichée sur la carte.

MISE EN LIGNE
-------------
Mettez en ligne index.html, accueil.webp, carte.html, les pages exportées
(page1.html, page2.html…) et le dossier images/. Ne mettez pas outil.html
en ligne. Le HTML seul ne suffit pas : les images restent dans images/.
Les polices Google Fonts et la carte OpenStreetMap nécessitent une
connexion Internet.

page1.html et les images 001.webp, 002.webp, 003.webp sont des exemples
illustrés, pas des photographies historiques. Remplacez-les par vos
photos et textes, ou créez vos propres pages avec l'outil.
