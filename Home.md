# Video-FlatIndexes
## Principe de fonctionnement
### L'indexation
  * Recherche dans un dossier défini les fichiers d'extension .avi ou .mkv
  * Pour chaque fichier Vidéo trouvé une recherche d'information (Titre du film, genre, synopsis...) est effectuée en utilisant le nom du fichier. A partir de celui-ci on extrait les mots clés de recherche sur la base du séparateur "." sans prendre en compte l'extension du fichier (il est conseillé de remplacer l'espace par un point dans les noms de fichiers)
  * Plusieurs choix d'indexation peut alors être proposé pour chaque fichier Vidéo. La confirmation d'un choix entraine la création (dans le cas d'une indexation positive) d'un fichier ".{filename}.desc" et ".{filname}.jpg" correspondant respectivement au fichier de stockage des données d'indexation et à la jaquette du film. Enfin ces 3 fichiers sont alors placer (déplacement du fichier Vidéo) physiquement dans une arborescence de dossiers triés par Genre (Action, Animation ...)

## Commandes d'installation sous Ubuntu
<pre>
sudo apt-get install nodejs git npm
git clone https://github.com/chris-cl72/Video-FlatIndexes.git
cd Video-FlatIndexes/
npm update
# Déclarer des utilisateurs
# Si config.mode='crypt' alors "password" est un hash de type sha1 (cf. : http://www.sha1-online.com) 
vi ./app/models/entities/acl.json
# Configurer les dossiers de travail
vi ./app/models/entities/videos.json
mkdir -p ./private/files

</pre>

## Importation de vos films ou séries
Cette étape permet d'effectuer une indexation de l'ensemble de vos films (fichiers .avi / .mkv) existants.
A l'issue de la phase d'indexation les vidéos sont déplacées dans le dossier "films" ou "series" défini, en respectant une arborescence physique par "genre" pour les films et par saison pour les séries.
<pre>
cd Video-FlatIndexes
./importFilms.sh /ancien_dossier_de_films /nouveau_dossier_de_films
./importSeries.sh /ancien_dossier_de_series /nouveau_dossier_de_series

# Exemple : ./importFilms.sh /media/disk1 /media/disk/Vidéos/films
</pre>

## Lancement manuel de l'application
<pre>
cd Video-FlatIndexes
PORT=3000 nodejs ./app.js
</pre>

## Lancement automatique de l'application
<pre>
cd Video-FlatIndexes
sudo cp ./up-start/Video-FlatIndexes.conf /etc/init/Video-FlatIndexes.conf
# Remplacer ligne 24 du fichier /etc/init/Video-FlatIndexes.conf : "/home/chris/Video-FlatIndexes" par l'emplacement effectif de votre application et "--chuid chris" par "--chuid nom_utilisateur_de_lancement"
sudo service Video-FlatIndexes start
</pre>

## Utilisation
Se connecter avec un navigateur Web à l'adresse http://localhost:3000/Videos

## Mettre à jour sa version
<pre>
cd Video-FlatIndexes
git pull https://github.com/chris-cl72/Video-FlatIndexes.git master
</pre>

## Monter un disque amovible au démarrage
<pre>
# Récupérer l'UUID du disque
blkid
   ...
   /dev/sdd5: LABEL="teraVideos" UUID="14ad90ea-6333-4dd8-bb3f-4cb6dd50bc2f" SEC_TYPE="ext2" TYPE="ext3" 
sudo mkdir /media/teraVideos
sudo echo "UUID=14ad90ea-6333-4dd8-bb3f-4cb6dd50bc2f /media/teraVideos ext3 rw 0 0" >> /etc/fstab
# sudo echo "UUID=6D946C097B5CC455 /media/2teraVideos ntfs permissions,locale=fr_FR.utf8 0 2" >> /etc/fstab
</pre>

## Classer des films dans une catégorie
Pour cela, ajouter le mot clé "Groups" dans le fichier d'indexation ".desc" ciblé.
Exemple pour associer le film "nausica" aux catégories (Groups) "Miazaki" et "Studio ghibli" ....
<pre>
echo "Groups|Miyazaki,Studio ghibli" >> ./films/genre/Animation/.nausica.la.vallee.du.vent.mkv.desc
</pre>

## Sécuriser son accès depuis internet (mise en place du HTTPS)
<pre>
sudo apt-get install nginx
sudo mkdir /etc/nginx/ssl

# Transférer dans /etc/nginx/ssl votre certificat SSL "monhost.fr.crt" et sa clé privée "monhost.fr.key"

# Exemple de configuration nginx
vi /etc/nginx/sites-available/default 
server {
	listen 3001;
        ssl on;
	ssl_certificate /etc/nginx/ssl/monhost.fr.crt;
	ssl_certificate_key /etc/nginx/ssl/monhost.fr.key;
	root /dev/null;
	index index.html index.htm;

	# Make site accessible from http://localhost/
	server_name monhost.fr;

	location / {
		proxy_pass http://127.0.0.1:3000;
	}
}

sudo service nginx restart
</pre>