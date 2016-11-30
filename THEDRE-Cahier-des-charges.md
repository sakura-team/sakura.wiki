**Cahier des charges pour le projet de M1 - Solène, Emeric, Alexandre et Nadine**

Objectifs

La finalité de cette partie du projet sera la réalisation d'une application web, intégrée au projet SAKURA, servant à la création et au suivi de projet, ou d'étude, initié par un chercheur. L'application sera dans le même esprit que le site UnderTracks, qui n'a plus de maintenance, mais elle devra permettre l'application d'une nouvelle méthodologie : la méthode THEDRE.

Ainsi, les chercheurs, actuels et futurs, pourront utiliser cette application pour la création de projet, ou d'étude, dans le cadre de leur recherche en employant la méthode THEDRE, accompagné de méthodologue et encadré, pour les doctorant, par un directeur de thèse. Cette méthode suit les pratiques du chercheur, de la formulation de l'objectif de la recherche au choix de publication ou d'approfondissement de la recherche si les résultats obtenus ne sont pas suffisants ou incohérents. 

L'application sera donc prévu pour différents utilisateurs, à savoir, les chercheurs, les méthodologues, les directeurs de thèses et les administrateurs. Chaque utilisateur pourra faire différentes actions en fonction de son ou ses rôles, car faut savoir que un utilisateur peut cumuler différents rôles. Un chercheur pourrait être méthodologue sur un autre projet ou un méthodologue pourrait avoir le rôle de directeur de thèse pour un doctorant. 

Les chercheurs passeront toujours par le front-end et devront pouvoir créer, modifier, supprimer des protocoles expérimentaux, exporter le protocole en format RTF ou l'imprimer au format PDF, accéder au données générique du protocole ainsi qu'à ses autres protocoles existant. Gérer les collaborateurs participant à l'étude, ajouter ou retirer des collaborateurs, si le chercheur est doctorant, il doit obligatoirement ajouter un directeur de thèse, et leurs donner des accès en fonction des besoins. Le chercheur pourra décrire les données expérimentales, télécharger les données quelque soit leurs formats (audio, video, texte,...).

Utilisateurs
les utilisateurs peuvent cumuler les trois rôles. 

=> méthodologue=> gérer en back end
- créer les guides 
- modifier les guides
- créer les règles décisions
- modifier les règles de décisions
- documenter les préconisations liées aux méthodes
- pouvoir modifier les préconisations
- accéder aux informations rentrées par le chercheur
- annoter les informations rentrées par le chercheur
- demander l'accès aux protocoles => envoi d'un mail au propriétaire
- demander l'accès aux données => envoi d'un mail au propriétaire

=> chercheur => front end

- créer le protocole expérimental (propriétaire) 
- dans le cas des doctorants => envoi d'un mail au directeur de thèse 
- modifier le protocole expérimental
- supprimer  le protocole expérimental
- exporter le protocole expérimental => RTF
- imprimer le protocole expérimental => pdf 
- partager le protocole =:> entrer une adresse mail 
- partager les données 
- gérer les collaborateurs (ajouter, enlever, ... ) 
- décrire les données
- télécharger les données expérimentales
- télécharger des audio et des vidéos
- avoir accès aux protocoles existants / les siens => liste 
- Avoir accès aux données génériques du protocole 

=> directeur de thèse => front end 
- accéder aux informations rentrées par le chercheur
- annoter les informations rentrées par le chercheur
- demander l'accès aux protocoles => envoi d'un mail au propriétaire
- demander l'accès aux données => envoi d'un mail au propriétaire

=>   Administrateur : Accès à tout.

---Fonctionnalité ?---
L'application devra, aussi, disposer d'un back-end servant à la modification de la méthodologie, d'une étude ou d'un projet, par le méthodologue en lien avec ladite étude ou ledit projet, ainsi que d'un front-end qui sera, quant à lui, pour le chercheur.

Techniques : cf Etienne

Fonctionnalités  génériques 
- gérer le Versionning guides, 
- gérer le versionning des données d'un formulaire
- gérer le versionning des données expérimentales

Tâches 
- créer la bd à partir des guides 
- créer la bd pour gérer le versionning
    * Création de 2 bases de données par étape : une pour stocker les guides et leurs versions, et une autre pour stocker les données. La base des données évoluera au fur et à mesure des nouvelles questions des guides. Si des questions sont supprimées, les requêtes changeront, mais il n'y aura pas de données supprimées.
- organiser les droits d'accès => selon les utilisateurs méthodologue/chercheur/directeur de thèse 
- organiser la gestion des collaborateurs 

TO do list 
- contacter Etienne : OK
- organiser la gestion des utilisateurs 
- compléter le cahier des charges 
- aller voir les applications pour suivi de processus guider par des outils => ex du BPMN pour cosntruire de manière semi-automatique des applications 






Modèle conceptuel 

IHM - Maquettes

Planning 

Questions
- Gestion de l'accessibilité des données ?