### TACHES
<p> **list** => lister le contenu s'applique aux protocol, datasets, operators, analyses, results
<p> **create** => permet de créer un objet 
<p> pour les protocols, datasets, results => via l'application web
<p> pour les operators et les analyses => via l'application de workflow
<p> **modifier** => permet de modifier  un objet 
<p> pour les protocoles, datasets, results => via l'application web
<p> pour les operators, les analyses => via l'application de workflow
<p> **supprimer** => permet de supprimer un objet 
<p> pour les protocoles, les datasets, les results => via l'application web
<p> pour les operators et les analyses => via l'application de workflow



### OBJETS
<p> **Protocol** : Suite d'instructions précises et détaillées mentionnant toutes les opérations à effectuer. Sur Sakura, les protocoles concernent les opérations à effectuer pour réaliser des expérimentations afin de construire et d'évaluer les outils produits par la recherche en informatique.  
<P>
<p> **Datasets** : Jeux de données décrits avec des métadonnées. Ces jeux de données sont de trois types : 
<p> 1) ils sont stockés sur des serveurs indépendants de SAKURA (p.ex. geotweets, OSM), les metadata associées à ces jeux de données sont mis dans la config du daemon_data,
<p> 2) ils sont stockés sur le serveur de sakura. L'utilisateur définit les métadonnées sur l'interface web  et crée des tables de données à partir de fichier CSV existants,
<p> 3) ils sont stockés sur le serveur de sakura. l'utilisateur définit les métadonnées sur l'interface web, crée des tables de données en ajoutant des champs et ensuite via une API les données sont importées en temps réel sur Sakura (p.ex. A4H).
<P>
<P>**Operators** : Algorithmes qui vont permettre de traiter les données (management, jointure, stat, visu, ... ). Ils sont de deux types : 
<p> 1) Stockés sur Sakura : ils sont créés à partir de l'opérateur blank du worflow, les métadonnées pour les décrire sont saisies dans le workflow,
<p> 2) Stockés à l'extérieur : les métadonnées pour les décrire sont mises dans le daemon_operator.
<p> un operateur dit "blank operator" permet de développer un operateur en python (?) lors de la construction d'un workflow d'analyse.
<P>
<p>**Analysis** : Processus piloté par l'utilisateur qui met en lien des jeux de données et des opérateurs. Dans le workflow de Sakura l'utilisateur peut ajouter un opérateur à partir d'un "blank operator". La liste des analyses donne accès à la liste des worflow. Les analyses sont décrites par des métadonnées lors de l'enregistrement.  
<p>
<p>**Results** : Il s'agit de la sémantique apportée à l'analyse par l'utilisateur. Sur la plateforme Sakura, le  producteur d'analyse disposera d'un outil pour apporter de la sémantique à ses résultats. Il pourra documenter son processus d'analyse et l'annoter. La liste des résultats donne accès aux récits annotés. Les récits sont décrits par des métadonnées lors de l'enregistrement. 
<P>
<p>**daemon_data**: Daemon qui permet d'accéder à des jeux de données externes 
<p>**daemon_operator** : Daemon qui permet d'accéder à des opérateurs externes


