# Le module WorkflowEditor 


Participants au projet:<br>
Etudiants: Damien Dussauge, Yann Le Comte, Eddie Tschofen<br>
Encadrants: Etienne Dublé, Michael Ortega
***

## a - Description du module
L’objectif du projet SAKURA est la capitalisation et le traitement des connaissances. Le module WorkflowEditor a pour but de rendre cette tâche accessible à tous. 
Pour parcourir et traiter des données, actuellement, les utilisateurs ont besoin d’utiliser un logiciel appellé Orange. Cette partie du projet a pour but de créer un module comprenant des fonctionnalités similaires à ce logiciel.


En plus d’intégrer les fonctionnalités de bases comprises dans Orange, notre système comprendra la possibilité de créer de nouveaux opérateurs. Cela rendra l’application plus flexible, et adaptée aux besoins de l’utilisateur.

## b - Les tâches à effectuer

1. Etude de l’existant (en particulier le logiciel Orange) 

2. Conception de maquettes pour:
    * Le module entier (Vue de base)
    * L’utilisation d’opérateurs 
    * La création d’opérateurs
    * L’utilisation de bases de données


3. Etude de faisabilité et recherche des solutions techniques 


4. Implémentation du module

5. Intégration du module au projet SAKURA

## c - Les principales fonctionnalités du modules:
* Sélection des tables de base de donnée à traiter
* Utilisation d’un nombre conséquent d’opérateurs de base
* Création de nouveaux opérateurs
* Création de liens entre les bases de données et les opérateurs
	
Tout comme dans Orange, la sélection d’opérateurs, de bases de données et la création des liens se fera en drag and drop. Différents pop up apparaîtront si l’utilisateur a besoin de customiser un de ses éléments.
	
## d - La création d’opérateur

Afin de traiter et de visualiser d’information de façon adaptée, la création d’opérateur est une fonctionnalité primordiale.<br>

La création d’un nouvel  opérateur est divisé en plusieurs onglets:

* Inputs/ outputs: dans cet onglet on choisira combien de tables l'opérateur a besoin en entrée et en sortie

* GUI: création de la fenêtre qui sera affichée lors de l’utilisation de l’opérateur. On peut créer ou supprimer des champs, puis les déplacer dans la fenêtre en drag and drop. 

* Code: dans cet onglet l’utilisateur écrit le code qui sera exécuté au lancement de l’opérateur. Au dessus du code en python seront affiché les variables des champs créés dans la partie GUI.

* Doc: Dans ce dernier onglet, l’utilisateur pourra ajouter une description à l’opérateur qu’il vient de créer. La deuxième partie de l'onglet contient la documentation python importée depuis la partie Code.

Comme expliqué précédemment, dans l’onglet GUI l’utilisateur à la possibilité de créer des champs. Quand l’utilisateur clique sur “Add field”, un pop up va s’ouvrir.<br> 
Dans cette nouvelle fenêtre il pourra définir:
* Le nom du champs
* Le type (Int, String ..)
* Le nom de la variable associée (La variable sera affichée et pourra être utilisée dans la partie code).
* Le type de visuel (Check box, radio button ...)

Dans la deuxième partie de l'onglet, l’utilisateur pourra visualiser le champs, de la façon dont il sera affiché dans le GUI.

## e - Les maquettes 
Vous pouvez trouver la dernière version des maquettes sur le lien ci-dessous, sélectionner Pages/v2: 
https://app.moqups.com/yannLeComte/gJPBfmI74y/view/page/a1369f48b

Ce dossier contient:
* la vue de base du module
* Les onglets de la fenêtre de création d’opérateur
* Plusieurs exemples d’opérateurs
