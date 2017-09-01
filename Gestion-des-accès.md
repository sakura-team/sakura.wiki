**FOCUS SUR LES DATASETS **
- Les serveurs sakura sont des serveurs connectés à l'interface sakura<br>

contenu de la liste des datasets quand on est sur l'interface : <br>
les datasets sakura peuvent être 1) publiques : tout est visible 2) privés : rien n'est visible sauf aux personnes autorisées 3)retreints => le nom est visible avec demande d'accès au propriétaire <br>
 

- sans droit à Sakura => vision de la liste de ce qui est dispo en public 
- Avec un compte sakura => accès aux données publiques et à la liste  des restreintes <br>
- Avec un compte sakura =>  1) créer des données pour les personnes du LIG sur un serveur ouvert (pb de taille de données trop importante), pour d'autres serveur demande d'accès au propriétaire du serveur <br> 2) hors LIG  demande d'accès au propriétaire du serveur
- qd un dataset est créé par un utilisateur il devient propriétaire du dataset. Il peut donner des droits aux autres utilisateurs
- les droits : lecture et téléchargement => permet de voir toutes les informations // modifier et ajouter des données // 

Pour les données publiques pour les modifier et ajouter => demande d'accès au propriétaire ou à l'administrateur de sakura 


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
4- le mail contient un lien pour permettre au propriétaire de données d'attribuer un accès en lecture ou ajout ou modification ou téléchargement <br>
5- les droits d'accès sont modifiés pour l'utilisateur-demandeur selon le choix du propriétaire<br>
6- l'utilisateur-demandeur recoit un mail pour le notifier de ces nouveaux droits d'accès <br>
7- le propriétaire recoit un mail pour le notifier des modifications sur les accès à ces données <br>

**Exceptions** :
1_ si le propriétaire refuse les droits d'accès, l'utilisateur-demandeur reçoit un mail pour le notifier du refus du propriétaire ou de l'acceptation partielle (par exemple lecture mais pas modification)<br>

### Scenario 2.2 : gérer accès à un projet 

Description** : le propriétaire d'un projet gère les droits d'accès   <br>
**Acteurs** : tout propriétaire de projet sur sakura <br>
**Préalables** : le propriétaire s'est identifié sur la plateforme il a créé au moins un projet <br>
**Résultats attendus**  :<br> 
1- gérer les utilisateurs de ses projets   <br>
2- modifier les droits d'accès des utilisateurs <br>

**Séquence d'évènements** : <br>
1- le propriétaire demande l'affichage de ces projets <br>
2- pour un projet donné il demande la liste des utilisateurs avec les droits (genre tableau de bord : nom, mail, lecture (o/n), modification (o/n), ajout(o/n), téléchargement(o/n))<br>
3- il modifie les droits en cochant ou décochant les cases correspondantes<br>
4- il choisit d'envoyer un mail ou non à l'utilisateur auquel il a modifié les droits <br>

**Exceptions** :


