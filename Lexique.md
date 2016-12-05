<p> **Protocol** : Suite d'instructions précises et détaillées mentionnant toutes les opérations à effectuer. Sur Sakura, les protocoles concernent les opérations à effectuer pour réaliser des expérimentations afin de construire et d'évaluer les outils produits par la recherche en informatique 
<P>
<p> **Datasets** : Jeux de données décrits avec des métadonnées. Ces jeux de données sont de trois types : 
<p> 1) ils sont stockés sur des serveurs indépendants de SAKURA (p.ex. geotweets, OSM), les metadata associées à ces jeux de données sont mis dans la config du daemon_data
<p> 2) ils sont stockés sur le serveur de sakura. L'utilisateur définit les métadonnées sur l'interface web  et crée des tables de données à partir de fichier CSV existants
<p> 3) ils sont stockés sur le serveur de sakura. l'utilisateur définit les métadonnées sur l'interface web, crée des tables de données en ajoutant des champs et ensuite via une API les données sont importées en temps réel sur Sakura (p.ex. A4H)
<P>
<P>**Operators** : Algorithmes qui vont permettre de traiter les données (management, jointure, stat, visu, ... ). Ils sont de deux types : 
<p> 1) Stockés sur Sakura : ils sont créés à partir de l'opérateur blank du worflow, les métadonnées pour les décrire sont saisies dans le workflow
<p> 2) Stockés à l'extérieur : les métadonnées pour les décrire sont mises dans le daemon_operator
<P>
<p>**Analysis**
<p>
<p>**Results**
<P>
<p>**daemon_data **: Daemon qui permet d'accéder à des jeux de données externes 
<p>**daemon_operator** : Daemon qui permet d'accéder à des opérateurs externes