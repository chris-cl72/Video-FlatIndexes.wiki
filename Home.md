Welcome to the Video-FlatIndexes wiki!
Commandes d'installation sous Ubuntu :
<pre>
sudo apt-get install nodejs git npm
git clone https://github.com/chris-cl72/Video-FlatIndexes.git
cd Video-FlatIndexes/
npm update
git config --global user.email "christophe.lambert.cl72@gmail.com"
git add --all .
git commit -m"search"
git push https://github.com/chris-cl72/Video-FlatIndexes.git master
# Déclarer des utilisateurs 
vi ./app/models/entities/acl.json
# Configurer les dossiers de travail
vi ./app/models/entities/videos.json
rm -Rf ./private/files/films
rm -Rf ./private/files/series
# Lancer l'application  
PORT=3000 nodejs ./app.js
</pre>
Se connecter avec un navigateur Web à l'adresse http://localhost:3000/Videos
