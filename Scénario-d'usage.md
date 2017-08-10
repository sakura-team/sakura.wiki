
Ces scénarios se réalisent sous l'onglet datasets de Sakura. Ils partent du principe que les utilisateurs ont un compte sur sakura, qu'ils peuvent créer des données, consulter les datsets auxquels ils ont accès et consulter les datasets publics.Ces scénarios ont été rédigé selon la description textuelle d'Alistair Cockburn.

Il sont représentés de manière globale avec un [diagramme de séquence](https://github.com/sakura-team/sakura/files/1196547/diag_sequence_sakura_data.pdf). Le détail des scénarios est présenté ci-dessous. 


[Scénario : Gestion des projets](https://github.com/sakura-team/sakura/wiki/Gestion-des-donn%C3%A9es)

[Scénario : Gestion des droits d'accès](https://github.com/sakura-team/sakura/wiki/Gestion-des-acces)

[Scénario : Qualité des projets et réutilisation]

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