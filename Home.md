# Video-FlatIndexes
## Commandes d'installation sous Ubuntu
<pre>
sudo apt-get install nodejs git npm
git clone https://github.com/chris-cl72/Video-FlatIndexes.git
cd Video-FlatIndexes/
npm update
# Déclarer des utilisateurs 
vi ./app/models/entities/acl.json
# Configurer les dossiers de travail
vi ./app/models/entities/videos.json
mkdir -p ./private/files
# Lancer l'application  
PORT=3000 nodejs ./app.js
</pre>

## Importation de vos films
Cette étape permet d'effectuer une indexation de l'ensemble de vos films (fichiers .avi / .mkv) existants.
A l'issue de la phase d'indexation les vidéos sont déplacées dans le "films" défini, en respectant une arborescence physique par "genre".
<pre>
cd Video-FlatIndexes
nodejs ./importFilms.js /ancien_dossier_de_films /nouveau_dossiers_de_films
</pre>

## Utilisation
Se connecter avec un navigateur Web à l'adresse http://localhost:3000/Videos
