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
mkdir -p ./private/files/films
mkdir -p ./private/files/series
# Lancer l'application  
PORT=3000 nodejs ./app.js
</pre>
## Utilisation
Se connecter avec un navigateur Web à l'adresse http://localhost:3000/Videos
