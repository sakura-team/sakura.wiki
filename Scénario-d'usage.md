
Ces scénarios se réalisent sous l'onglet datasets de Sakura. Ils partent du principe que les utilisateurs ont un compte sur sakura, qu'ils peuvent créer des données, consulter les datsets auxquels ils ont accès et consulter les datasets publics.Ces scénarios ont été rédigé selon la description textuelle d'Alistair Cockburn.

Il sont représentés de manière globale avec un [diagramme de séquence](https://github.com/sakura-team/sakura/files/1196547/diag_sequence_sakura_data.pdf). Le détail des scénarios est présenté ci-dessous. 

## GESTION DES DONNEES

[Gestion des projets] (https://github.com/sakura-team/sakura/wiki/Gestion-des-donn%C3%A9es)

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