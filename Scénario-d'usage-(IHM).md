Description des scénarios d'usages pour le développement de l'interface de gestion des données 

## Dépot de données 
**Organisation en projet et datasets associés**
1) un projet datasets : contient des metadata qui décrivent le projet et un ou plusieurs jeux de données associés (par exemple : les traces d'élèves utilisant un logiciel => auront deux jeux de données : 1) le fichier des traces et 2) le fichier qui décrit les élèves) <br>

**Droits d'accès aux projets et datasets**
1) les projets sont publics ou privés
2) l'accès public donne accès en lecture à l’ensemble des datasets associés. 
3) les projet de datasets en accès privé sont accessibles par le propriétaire des données en lecture et modification et suppression (droit par défaut à la création du projet) 
4) le propriétaire des projets en accès privé, donne accès à d'autres utilisateurs sur le projet et par conséquent à  l'ensemble des jeux de données associés au projet. 
8) l'accès est demandé par un utilisateur au propriétaire. Un mail est adressé au propriétaire pour le notifier de la demande.  Après acceptation ou non, l’utilisateur reçoit un mail l'informant des droits qu'il a reçu sur le projet. 
5) les droits possibles sont en 1)lecture ou 2) lecture et modification ou 3) lecture, modification et suppression 
6) l'affichage de l'ensemble des datasets public est affiché dès l'accès à sakura
7) les projets prives sont affichés uniquement pour le propriétaire et les autres utilisateurs ayant obtenu un accès 

**une interface évolutive en fonction des datasets**
1) première page d'accueil => liste des projets publics. Si l'utilisateur se connecte, il a accès à l’ensemble des projets auxquels il a accès (publics et privés) 
2) Sélection d'un projet => affichage de la page main => qui contient les metadata du projet 
3) l'onglet 'work' contient les api pour downloader des datasets, les modifier, les supprimer , => le modifier avec une icone +
4) Quand un dataset  est créé, un nouvel onglet est apparait de main, il porte le nom du dataset
5) l'onglet 'work+' est décalé vers la droite 

## Scénario d'usage
Ces scénarios sont sous l'onglet datasets de Sakura. Ils partent du principe que les utilisateurs ont un compte sur sakura et qu'ils peuvent créer des données et consulter les data sets publics. 

### Scenario 1 : Créer et Saisir les metadata sur les données déposées<br>

**Description** : l'utilisateur va créer sa structure pour déposer les metadata sur les données qu'il va déposer et les saisir  <br>
**Acteurs** : tout utilisateur ayant le droit de créer un fichier de données<br>
**Préalables** : l'utilisateur s'est identifié sur la plateforme, il a les droits de création<br>
**Conséquence**  :<br> 
1- Une structure est créée pour stocker les metadonnées<br>
2- Les metadonnées sont renseignées  <br>
3- La structure pour accueillir au moins un fichier de données est créée <br>
**Séquence d'évènements** : <br>
1- l'utilisateur remplit les champs obligatoires : nom du projet ; description du projet; date de production des données; contact(s) pour avoir des informations sur les données : nom, institution et mail. <br>
2- des champs sont renseignés de manière automatique : nom de l'utilisateur, date de création du projet sur Sakura. <br>
3- l'utilisateur peut ajouter des champs pour compléter la description des metada<br>
4- l'utilisateur renseigne ces nouveaux champs <br>
5- l'utilisateur peut ajouter des fichiers pour décrire la production des données ( P.ex. protocole expérimental, )<br>
6- l'utilisateur peut ajouter des fichiers pour présenter les résultats produits avec ses données (p.ex. rapport d'analyse, publications, ... ) <br>
7- l'utilisateur peut ajouter des images pour illustrer son projet <br>
8- Si des images sont téléchargées l'une d’entre elle est choisie ou non  par l'utilisateur pour être affichée sur la liste des projets <br>
**Exceptions** :

***
### Scenario 2 : Importer un fichier de données 
**Description** : l'utilisateur va importer un fichier de données en format de type csv (variables délimitées par un séparateur)   <br>
**Acteurs** : tout utilisateur ayant le droit de créer un fichier de données<br>
**Préalables** : l'utilisateur a créé et saisi des metadata sur les données à déposer - l'utilisateur dispose d'un ou de plusieurs fichiers de données en format délimité (type csv), la première ligne du fichier contient le nom des champs (variables) <br>
**Conséquence**  : une structure est créée pour stocker les données. Les fichiers de données sont téléchargés<br>
**Séquence d'évènements** : <br>
1- l'utilisateur crée une instance pour déposer un fichier. il renseigne les champs nom du fichier (celui qu'il aura sur sakura), description du contenu du fichier, date de création du fichier, contact(s) pour avoir des informations sur les données : nom, institution et mail (si différent de ceux du scénario 1, si non différent prendre le contact du scénario 1) <br>
2- l'utilisateur clique sur un bouton de téléchargement, il va rechercher le fichier sur son ordinateur <br>
3- le nom des champs (variables) du fichier délimité est affiché à l'utilisateur. Celui ci indique le type informatique des champs (numériques, textuelles, date).  <b><i>ce typage est obligatoire</i></b>. <br>
4- l'utilisateur indique la nature des  champs pour l'analyse statistique : qualitatif, quantitatif, textuelle  
5- au niveau de la sémantique des champs, l’utilisateur choisit les champs qui vont jouer le role de 1) séquence dans le temps,  2) spatialisation, 3) identifie l'individu statistique (user, robot, capteurs, ... )  (individu statistique : Élément de base constitutif de la population à laquelle il appartient. Il est indivisible et peut être un animal, un végétal, un humain ou un objet.) <br>
6- l'utilisateur valide ces choix<br>
7- le fichier est parsé, une image du fichier est présenté à l'utilisateur <br>
8- l'utilisateur valide l'image qui lui est présentée<br>
9- le fichier est téléchargé dans sakura<br>
10- l'utilisateur peut ajouter des fichiers pour décrire le fichier de données  <br>
**Exceptions** : <br>
<u>Si le fichier ne contient pas le noms des champs sur la première ligne (variables)</u>
1- l'utilisateur crée une instance pour déposer un fichier. il renseigne les champs nom du fichier (celui qu'il aura sur sakura), description du contenu du fichier, date de création du fichier, contact(s) pour avoir des informations sur les données : nom, institution et mail (si différent de ceux du scénario 1, si non différent prendre le contact du scénario 1) <br>
2- l'utilisateur clique sur un bouton de téléchargement, il va rechercher le fichier sur son ordinateur <br>
3- le fichier est parsé, une image du fichier est présenté à l'utilisateur <br>
<u>4- l'utilisateur saisit le nom des champs pour les colonnes qu'il souhaite importer </u><br> 
5- l'utilisateur  indique le type informatique des champs (numériques, textuelles, date).<b><i>ce typage est obligatoire</i></b>. <br>
6- l'utilisateur indique la nature des  champs pour l'analyse statistique : qualitatif, quantitatif, textuelle  
7- au niveau de la sémantique des champs, l’utilisateur choisit les champs qui vont jouer le role de 1) séquence dans le temps,  2) spatialisation, 3) identifie l'individu statistique (user, robot, capteurs, ... )  (individu statistique : Élément de base constitutif de la population à laquelle il appartient. Il est indivisible et peut être un animal, un végétal, un humain ou un objet.) <br>
8- l'utilisateur valide ces choix<br>
9- le fichier est parsé, une image du fichier est présenté à l'utilisateur <br>
10- l'utilisateur valide l'image qui lui est présentée<br>
11- le fichier est téléchargé dans sakura<br>
12- l'utilisateur peut ajouter des fichiers pour décrire le fichier  <br>

### Scenario 3 : Accéder à un jeu de données 

### Scenario 4,1 : Demande d'accès à un projet 
### Scenario 4,2 : Donner accès à un projet 
### Scenario 5 : Modifier la structure des  des metadata et du contenu des metadata (idem pour les data). 
### Scenario 6 :  Ajouter des données à un jeu de données existants 
### Scenario 7 :  Supprimer des  données d’un jeu de données existants (suppression de tout le fichier) 
### Scenario 8 : Calculer les indicateurs de qualité du dépôt de données 
