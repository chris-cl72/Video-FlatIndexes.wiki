Welcome to the Video-FlatIndexes wiki!
Commandes d'installation sous Ubuntu :
* sudo apt-get install nodejs git npm
* git clone https://github.com/chris-cl72/Video-FlatIndexes.git
* cd Video-FlatIndexes/
* npm update
* git config --global user.email "christophe.lambert.cl72@gmail.com"
* git add --all .
* git commit -m"search"
* git push https://github.com/chris-cl72/Video-FlatIndexes.git master
*  
* vi ./app/models/entities/videos.json
* rm -Rf ./private/files/films
* rm -Rf ./private/files/series
*  
* PORT=3000 nodejs ./app.js

Se connecter avec un navigateur Web à l'adresse http://localhost:3000/Videos
