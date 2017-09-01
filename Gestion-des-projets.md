
### Scenario 1.0 : Demander d'accès à un serveur de données 

**Description** : l'utilisateur demande une accès pour stocker un jeu de données <br>
**Acteurs** : tout utilisateur ayant le droit de créer un fichier de données<br>
**Préalables** : l'utilisateur s'est identifié sur la plateforme, il a les droits de création<br>
** Résultats attendus **<br>
1) une 


### Scenario 1.1 : Créer les metadata sur le projet à déposer et renseigner ces metadata<br>

**Description** : l'utilisateur va créer sa structure pour déposer les metadata sur son projet qu'il va déposer. il va ensuite renseigner ces metadata.  <br>
**Acteurs** : tout utilisateur ayant le droit de créer un fichier de données<br>
**Préalables** : l'utilisateur s'est identifié sur la plateforme, il a les droits de création<br>
**Résultats attendus**  :<br> 
1- Une structure est créée pour stocker les metadonnées<br>
2- Les metadonnées sont renseignées  <br>
3- La structure pour accueillir au moins un fichier de données est créée <br>
**Séquence d'évènements** : <br>
1- l'utilisateur remplit les champs obligatoires : nom du projet ; description du projet; date de production des données; contact(s) pour avoir des informations sur les données : nom, institution et mail. <br>
2- des champs sont renseignés de manière automatique : nom de l'utilisateur, date de création du projet sur Sakura. <br>
3- l'utilisateur peut ajouter des champs optionnels pour compléter la description des metadata<br>
4- la structure pour déposer les metadata est crée avec les champs obligatoires, automatiques et optionnels 
4- l'utilisateur renseigne le contenu des champs optionnels  <br>
5- l'utilisateur peut ajouter des fichiers pour décrire la production des données ( P.ex. protocole expérimental, )<br>
6- l'utilisateur peut ajouter des fichiers pour présenter les résultats produits avec ses données (p.ex. rapport d'analyse, publications, ... ) <br>
7- l'utilisateur peut ajouter des images pour illustrer son projet <br>
8- Si des images sont téléchargées l'une d’entre elle est choisie ou non  par l'utilisateur pour être affichée sur la liste des projets <br>
9_ calculer les indicateurs de qualité du projet (voir scénario sur la qualité) et afficher ces indicateurs 
**Exceptions** :

***
### Scenario 1.2 : Importer un fichier de données <br>
**Description** : l'utilisateur va importer un fichier de données en format de type csv (variables délimitées par un séparateur)   <br>
**Acteurs** : tout utilisateur ayant le droit de créer un fichier de données<br>
**Préalables** : l'utilisateur a créé et saisi des metadata sur le projet dans lequel ces données seront déposées - l'utilisateur dispose d'un ou de plusieurs fichiers de données en format délimité (type csv), la première ligne du fichier contient le nom des champs (variables) <br>
**Résultats attendus**  : une structure est créée pour stocker les données. Les fichiers de données sont téléchargés<br>
**Séquence d'évènements** : <br>
1- l'utilisateur crée une instance pour déposer un fichier. il renseigne les champs "nom du fichier" (celui qu'il aura sur sakura => ongalit à coté de 'main'), description du contenu du fichier, date de création du fichier, contact(s) pour avoir des informations sur les données : nom, institution et mail (si différent de ceux du scénario 1, si non différent prendre le contact du scénario 1) <br>
2- l'utilisateur clique sur un bouton de téléchargement, il va rechercher le fichier sur son ordinateur <br>
3- le nom des champs (variables) du fichier délimité est affiché à l'utilisateur. Celui ci indique le type informatique des champs (numériques, textuelles, date).  <b><i>ce typage est obligatoire</i></b>. <br>
4- l'utilisateur indique la nature des  champs pour l'analyse statistique : qualitatif, quantitatif, textuelle  
5- au niveau de la sémantique des champs, l’utilisateur choisit les champs qui vont jouer le rôle de 1) séquence dans le temps,  2) spatialisation, 3) identifie l'individu statistique (user, robot, capteurs, ... )  (individu statistique : Élément de base constitutif de la population à laquelle il appartient. Il est indivisible ; il peut être un animal, un végétal, un humain ou un objet.) <br>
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
10- l'utilisateur valide l'image du fichier qui lui est présentée<br>
11- le fichier est téléchargé dans sakura<br>
12- l'utilisateur peut ajouter des fichiers pour décrire le fichier  <br>
13- calculer les indicateurs de qualité du projet (voir scénario sur la qualité) et afficher ces indicateurs 
***
### Scenario 1.3  : Obtenir un DOI (digital object identifier https://fr.wikipedia.org/wiki/Digital_Object_Identifier) obtenu avec le dépôt sur la plateforme perscido (https://persyval-platform.imag.fr/perscido/web/0/searchbyrecently)
 
**Description** : extraire des metadata de sakura les déposer sur perscido et avoir un indicateur de dépot DOI   <br>
**Acteurs** : tout utilisateur ayant un compte sur sakura<br>
**Préalables** : un projet a été déposé sur Sakura, les metadata sont renseignées  <br>
**Résultats attendus**  :<br> 
1- déposer les metadata sur perscido 
2- avoir un indicateur DOI  <br>


**Séquence d'évènements** : <br>
1- le propriétaire des données se connecte sur son projet <br>
2_ il sélectionne et ouvre le jeu de données déposé sur perscido <br>
3- il demande l'extraction des metadata du projet et de ce jeu de données (format perscido à voir sur la plateforme persido)<br>
4- l'utilisateur dépose ces données sur perscido<br>
5- il obtient un DOI pour le jeu de données déposé <br>
6- Sur sakura, il saisit dans le jeu de données le 'le numéro perscido" et le lien perscido <br>
7- le lien perscido est affiché sur la page du projet et du jeu de données <br>
8-calculer les indicateurs de qualité du projet en terme de DOI  (voir scénario 1.3 et sur la qualité) et afficher ces indicateurs <br>
***
### Scenario 1.4 : Modifier la structure des  des metadata et du contenu des metadata (idem pour les data).<br>
**Description** : l'utilisateur va modifier la structure des metadata et le contenu <br>
**Acteurs** : tout utilisateur ayant le droit de modifier un fichier de données<br>
**Préalables** : l'utilisateur s'est identifié sur la plateforme, il a les droits de modification sur le projet<br>
**Résultats attendus**  :<br> 
1- modification de la structure des metadata pour ce projet  : modification du nom des champs, ajouts de champs suppression de champs <br>
2- modification du contenu des metadata  <br>
3- sauvegarde de l'ancienne structure  <br>
**Séquence d'évènements** : <br>
1- l'utilisateur accède au projet auquel il veut apporter des modifications sur le contenu des metadata ou  sur la structure<br>
2- l'utilisateur accès directement à la modification de contenu des metadata<br>
3- l'utilisateur demande (mettre une icône) a pouvoir modifier la structure<br>
4.1 : il modifie le nom des champs concernés; la nouvelle structure est sauvegardée, le système affiche la nouvelle <br>structure et permet à l'utilisateur de faire des modifications de contenu des champs des metadata<br>
4.2 : il supprime des champs, le système lui demande confirmation, la nouvelle structure est affichée <br>
4.3 : il ajoute des champs, il indique un nom et un type (système identique à celui de l'importation), la nouvelle structure est sauvegardée, le système affiche la nouvelle structure et permet à l'utilisateur de faire des modifications de contenu des champs des metadata <br>
5-calculer les indicateurs de qualité du projet   (voir scénario sur la qualité) et afficher ces indicateurs <br>

***
### Scenario 1.5 :  modifier la structure (liste des champs) d'un jeu de données existant  <br>
**Description** : l'utilisateur va modifier la structure des données pour par exemple déposé un nouveau fichier qui aurait d'autres variables <br>
**Acteurs** : tout utilisateur ayant le droit de modifier un fichier de données<br>
**Préalables** : l'utilisateur s'est identifié sur la plateforme, il a les droits de modification sur le projet<br>
**Résultats attendus**  :<br> 
1- modification de la structure d'un jeu de données  : modification du nom des champs, ajouts de champs suppression de champs <br>
2- sauvegarde de l'ancienne structure  <br>
**Séquence d'évènements** : <br>
1- l'utilisateur accède au projet et au jeu de données auquel il veut apporter des modifications sur la structure <br>
2- l'utilisateur demande (mettre une icône) à pouvoir modifier la structure<br>
3.1- : il modifie le nom des champs concernés; la nouvelle structure est sauvegardée, le système affiche la nouvelle structure et permet à l'utilisateur de faire des modifications de contenu des champs <br>
3.2 : il supprime des champs, le système lui demande confirmation, la nouvelle structure est affichée <br>
3.3 : il ajoute des champs, il indique un nom et un type (système identique à celui de l'importation), la nouvelle structure est sauvegardée, le système affiche la nouvelle structure et permet à l'utilisateur de faire des modifications de contenu -<br>
5- recalculer les indicateurs de qualité des données (voir scénario sur la qualité) et afficher ces indicateurs <br>
***
### Scenario 1.6 :  Ajouter des données à un jeu de données existants <br>

**Description** : l'utilisateur va ajouter des données à un jeu de données existant<br>
**Acteurs** : tout utilisateur ayant le droit d'ajouter des données dans un jeu existant<br>
**Préalables** : l'utilisateur s'est identifié sur la plateforme, il a les droits d'ajout sur des données. le fichier à importer a le même format que le jeu déjà déposé sauf pour l'ajout de variables <br>
**Résultats attendus**  :<br> 
1- avoir plus de données sur le jeu de données <br>
2- modifier le calcul des indicateurs de qualité des données <br>

**Séquence d'évènements** : <br>
1- l'utilisateur accède au projet et au jeu de données auquel il ajouter des données <br>
2_ reprise du scénario 1.2 pour importer des données<br>
3- vérifier la conformité entre le fichier a téléchargé et le jeu de données existant sur sakura<br>
4- demander confirmation à l'utilisateur <br>
5- recalculer les indicateurs de qualité des données (voir scénario sur la qualité) et afficher ces indicateurs <br>

**exceptions** : <br>
1- si le fichier a importé n'est pas conforme au jeu de données existant : rejeter l'import et notifier l'utilisateur <br>
***
### Scenario 1.7 :  Supprimer des  données d’un jeu de données existants (suppression de tout le fichier) <br>

**Description** : l'utilisateur va supprimer un jeu de données existant<br>
**Acteurs** : tout utilisateur ayant le droit de modifier  un jeu de donées  existant<br>
**Préalables** : l'utilisateur s'est identifié sur la plateforme, il a les droits de modificationsur des données.  <br>
**Résultats attendus**  :<br> 
1- enlever un jeu de données devenu inutile ou obsolète <br>
2- modifier le calcul des indicateurs de qualité des données <br>
**Séquence d'évènements** : <br>
1- l'utilisateur accède au projet et au jeu de données auquel qu'il veut supprimer<br>
2- l'utilisateur demande (mettre une icône) à pouvoir supprimer le jeu de données<br>
3- le système demande confirmation de la suppression à l’utilisateur<br>
4.1 si ok pour la suppression alors suppression sur  sakura de la structure de ce jeu de données et des données et  recalculer les indicateurs de qualité des données (voir scénario sur la qualité) et afficher ces indicateurs <br>
4.2 sinon retour à la page du projet <br>


