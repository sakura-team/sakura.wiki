
Ces scénarios se réalisent sous l'onglet datasets de Sakura. Ils partent du principe que les utilisateurs ont un compte sur sakura, qu'ils peuvent créer des données, consulter les datsets auxquels ils ont accès et consulter les datasets publics.Ces scénarios ont été rédigé selon la description textuelle d'Alistair Cockburn.

Il sont représentés de manière globale avec un [diagramme de séquence](https://github.com/sakura-team/sakura/files/1196547/diag_sequence_sakura_data.pdf). Le détail des scénarios est présenté ci-dessous. 

## GESTION DES DONNEES

### Scenario 1.1 : Créer les metadata sur les données à déposer et renseigner ces metadata<br>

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
**Exceptions** :

***
### Scenario 1.2 : Importer un fichier de données 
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

### Scenario 1.3  : Obtenir un DOI (digital object identifier https://fr.wikipedia.org/wiki/Digital_Object_Identifier) obteneu avec le dépot sur la plateforme perscido (https://persyval-platform.imag.fr/perscido/web/0/searchbyrecently)
 
**Description** : extraire des metadata de sakura les déposer sur perscido et avoir un indicateur de dépot DOI   <br>
**Acteurs** : tout utilisateur ayant un compte sur sakura<br>
**Préalables** : un projet a été déposé sur Sakura, les metadata sont renseignées  <br>
**Résultats attendus**  :<br> 
1- déposer les metadata sur perscido 
2- avoir un indicateur DOI  <br>
2- afficher l'indicateur DOI sur la page du projet<br>

**Séquence d'évènements** : <br>
1- le propriétaire des données se connecte sur son projet <br>
2_ il sélectionne et ouvre le jeu de données déposé sur perscido 
3- il demande l'extraction des metadata du projet et de ce jeu de données (format perscido à voir sur la plateforme persido)
4- l'utilisateur dépose ces données sur perscido
5- il obtient un DOI pour le jeu de données déposé 
6- Sur sakura, il saisit dans le jeu de données le 'le numéro perscido" et le lien perscido 
7- le lien perscido est affiché sur la page du projet et du jeu de données 

***
### Scenario 1.3 : Modifier la structure des  des metadata et du contenu des metadata (idem pour les data).
*** 
### Scenario 1.4 :  Ajouter des données à un jeu de données existants 
***
### Scenario 1.5 :  Supprimer des  données d’un jeu de données existants (suppression de tout le fichier) 
***


## GESTION DES DROITS D'ACCES

### Scenario 2.1 : demander l'accès à un projet  et donner l'accès à un projet 
Description** : l'utilisateur demande l'accès à un projet  existant  <br>
**Acteurs** : tout utilisateur ayant un compte sur sakura<br>
**Préalables** : l'utilisateur s'est identifié sur la plateforme, il a les droits de création<br>
**Résultats attendus**  :<br> 
1- demander l'accès au propriétaire du projet  <br>
2- donner l'accès à un projet
3- obtenir l'accès  <br>

**Séquence d'évènements** : <br>
1- l'utilisateur sélectionne un projet  auquel il n'a pas accès ou pour lequel il veut demander d'autres droits<br>
2- il recoit un message sur le site web qui l'informe qu'il n'a pas accès mais il peut le demander<br>
3- il sélectionne aussi les droits auquel il souhaite accéder lecture/modification/ajout de données/téléchargement 
4- un mail est envoyé au propriétaire données "un droit d'accès en xxxx a été demandé sur le projet yyyy par zzzzz" <br>
4- le mail contient un lien pour permettre au propriétaire de données d'attribuer un accès en lecture ou ajout ou modification ou téléchargement 
5- les droits d'accès sont modifiés pour l'utilisateur-demandeur selon le choix du propriétaire
6- l'utilisateur-demandeur recoit un mail pour le notifier de ces nouveaux droits d'accès 
7- le propriétaire recoit un mail pour le notifier des modifications sur les accès à ces données 

**Exceptions** :
1_ si le propriétaire refuse les droits d'accès, l'utilisateur-demandeur reçoit un mail pour le notifier du refus du propriétaire ou de l'acceptation partielle (par exemple lecture mais pas modification)

### Scenario 2.2 : gérer accès à un projet 

Description** : le propriétaire d'un projet gère les droits d'accès   <br>
**Acteurs** : tout propriétaire de projet sur sakura <br>
**Préalables** : le propriétaire s'est identifié sur la plateforme il a créé au moins un projet <br>
**Résultats attendus**  :<br> 
1- gérer les utilisateurs de ses projets   <br>
2- modifier les droits d'accès des utilisateurs 

**Séquence d'évènements** : <br>
1- le propriétaire demande l'affichage de ces projets 
2- pour un projet donné il demande la liste des utilisateurs avec les droits (genre tableau de bord : nom, mail, lecture (o/n), modification (o/n), ajout(o/n), téléchargement(o/n))
3- il modifie les droits en cochant ou décochant les cases correspondantes
4- il choisit d'envoyer un mail ou non à l'utilisateur auquel il a modifié les droits 

**Exceptions** :



## QUALITE DES PROJETS et REUTILISATION 
### Scenario 3.1  : Calculer les indicateurs de qualité sur le dépôt de projet 

**Description** : avoir des indicateurs de la qualité de dépôt du projet  <br>
**Acteurs** : tout utilisateur ayant un compte sur sakura<br>
**Préalables** : un projet a été déposé sur Sakura <br>
**Résultats attendus**  :<br> 
1- avoir des indicateurs quantitatifs sur le dépôt   <br>
2- afficher ces indicateurs sur la page du projet

**Séquence d'évènements** : <br>
1- A partir des metadata et des jeux de données déposés, les indicateurs de qualité sont calculés <br>
2- calculer l'indicateur 'nombre de metadata' : nombre de champs optionnels ajoutés et renseignés<br>
3- calculer l'indicateur 'nombre de fichier associés' : nombre pièces jointes ajoutées<br>
4- calculer l'indicateur 'taille total du dépôt' : nombre de fichier des données<br>
5- calculer l'indicateur 'taille par jeux de données' : nombre d'enregistrements pour cahcun des jeux de données 
3- afficher ces indicateurs sur la page du projet 


### Scenario 3.2  : Calculer les indicateurs de qualité pour la réutilisation des données 

**Description** : avoir des indicateurs de la qualité de la réutilisation des données   <br>
**Acteurs** : tout utilisateur ayant un compte sur sakura<br>
**Préalables** : un projet a été déposé sur Sakura, le projet a été utilisé, téléchargé en partie ou globalement.  <br>
**Résultats attendus**  :<br> 
1- avoir des indicateurs sur la réutilisation  <br>
2- afficher ces indicateurs sur la page du projet<br>

**Séquence d'évènements** : <br>
1- Lors de la réutilisation ou du téléchargement on demande à utilisateur de noter le projet - échelle de 5 étoiles - <br>
2- l'utilisateur peut également commenter la qualité du projet<br>
3- Lors de la réutilisation ou du téléchargement on demande à utilisateur de noter les jeux de données   - échelle de 5 étoiles -  <br>
4- l'utilisateur peut également commenter la qualité du jeu de données <br>
5- calculer l'indicateur 'qualité du projet' : moyenne du nombre d'étoiles  <br>
6- calculer l'indicateur 'qualité du jeu de données ' : moyenne du nombre d'étoiles <br>
7- afficher l'indicateur 'qualité du projet'  sur la page projet  <br>
8- afficher les commentaires éventuels sur le projet <br>
9- afficher l'indicateur 'qualité des données'  sur la page du jeu de données <br>
10- afficher les commentaires éventuels sur le jeu de données<br>

### Scenario 3.3  : Calculer les indicateurs de qualité norme DOI
*Description** : avoir un indicateur de dépot DOI   <br>
**Acteurs** : tout utilisateur ayant un compte sur sakura<br>
**Préalables** : un projet a été déposé sur Sakura, le projet a été déposé sur la plateforme Perscido et a obtenu un DOI <br>
**Résultats attendus**  :<br> 
1- avoir un indicateur DOI  <br>
2- afficher ces indicateurs sur la page du projet<br>

**Séquence d'évènements** : <br>
1- le propriétaire des données se connecte sur son projet <br>
2_ il sélectionne et ouvre  le jeu de données déposé sur perscido 
3- il saisit dans le jeu de données le 'le numéro perscido" et le lien perscido 
4- le lien perscido est affiché sur la page du projet et du jeu de données 