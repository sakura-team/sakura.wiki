**Cahier des charges pour le projet de M1 - Solène, Emeric, Alexandre et Nadine**

Objectifs

La finalité de cette partie du projet sera la réalisation d'une application web, intégrée au projet SAKURA, servant à la création et au suivi de projet, ou d'étude, initié par un chercheur. L'application sera dans le même esprit que le site UnderTracks, qui n'a plus de maintenance, mais elle devra permettre l'application d'une nouvelle méthodologie : la méthode THEDRE.

Ainsi, les chercheurs, actuels et futurs, pourront utiliser cette application pour la création de projet, ou d'étude, dans le cadre de leur recherche en employant la méthode THEDRE. Cette méthode suit les pratiques du chercheur, de la formulation de l'objectif de la recherche au choix de publication ou d'approfondissement de la recherche si les résultats obtenus ne sont pas suffisants ou incohérents. 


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

=< directeur de thèse => front end 



---Fonctionnalité ?---
L'application devra, aussi, disposer d'un back-end servant à la modification de la méthodologie, d'une étude ou d'un projet, par le méthodologue en lien avec ladite étude ou ledit projet, ainsi que d'un front-end qui sera, quant à lui, pour le chercheur.

Techniques : cf Etienne

Fonctionnalités 
- gérer le Versionning guides, 
- gérer le versionning des données d'un formulaire
- gérer le versionning des données expérimentales

Tâches 
- créer la bd à partir des guides 
- créer la bd pour gérer le versionning
- organiser les droits d'accès => selon les utilisateurs 
- organiser la gestion des collaborateurs 

- gérerv le


- Stockage de différents format de données (audio, vidéo, texte,...)

- Gestion de droits (chercheur, méthodologue, administrateur)
   Chercheur : Créer des données, modifier des données, lire et/ou modifier les données accessibles, accéder à des guides
   Méthodologue : Créer des guides, modifier des guides, lire les données accessibles
   Administrateur : Accès à tout.
   Superviseur de thèse : Accès aux données, possibilité de commenter
- Application de la méthode THEDRE via un ou plusieurs guides par étape

- Sauvegarde automatique (Back-up)

Modèle conceptuel 

IHM - Maquettes

Planning 

Questions
- Gestion de l'accessibilité des données ?