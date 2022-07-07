# Que contient ce dépot github ?

Ce dépôt github contient un projet de cours, constitué d'un moteur physique, couplé aux fonctionnalités de la librairie graphique SFML.

# Comment ça marche ?

## Créer une entité
Pour créer une entité quelque part dans l'espace, il suffit de placer le curseur de la souris à un endroit choisi dans la scène, et d'appuyer sur:
- **la touche R** pour faire apparaître un rectangle 
- **la touche T** pour faire apparaître un triangle 
- **la touche C** pour faire apparaître un cercle 

## Appliquer des forces aléatoires aux entités
Pour appliquer des forces aléatoires aux entités, il suffit d'appuyer sur:
- la touche **ESPACE**

## Nettoyer la scène
Pour nettoyer la scène, il suffit d'appuyer sur :
- la touche **SHIFT**

# Vue d'ensemble du fonctionnement global des classes du projet
## Les classes _Commons_
Les classes commons contiennent des fonctionnalités annexes facilitant l'utilisation du moteur physique

### classe _Random_
fonction _**Randomize(int min, int max)**_ 
- retourne un entier aléatoire entre min et max


### classe _ShapeBuilder_
Dans le moteur physique, les fonctionnalités de cette classe servent principalement à donner des formes aux entités    
  
fonction _**CreateRectShape(Vector size, Vector position, sf::Color color)**_
- retourne une forme rectangulaire :                                             
1. avec les dimensions du paramètre _**size**_, 
2. à la position spécifiée par le paramètre _**position**_,
3. ayant la couleur spécifiée au paramètre _**color**_

fonction _**CreateCircleShape(float radius, Vector position, sf::Color color)**_
- retourne une forme circulaire :                                             
1. de rayon _**radius**_, 
2. à la position spécifiée par le paramètre _**position**_,
3. ayant la couleur spécifiée au paramètre _**color**_

fonction _**CreateTriangleShape(Vector scale, Vector position, sf::Color color)**_
- retoune une forme triangulaire :                                             
1. avec l'échelle du paramètre _**scale**_, 
2. à la position spécifiée par le paramètre _**position**_,
3. ayant la couleur spécifiée au paramètre _**color**_

### classe _Vector_
Cette classe permet d'effectuer des opérations générales sur les vecteurs:
- **addition**
- **soustraction**
- **produit scalaire**
- **multiplication par un nombre**
- **division par un nombre**

Elle permet aussi d'obtenir : 
- la **magnitude** d'un vecteur -> **_vectorTest.Magnitude()_** 
- la **forme normalisée** d'un vecteur -> **_vectorTest.Normalized()_**

Et d'utiliser les vecteurs comme des **conteneurs de données**, avec des positions par exemple.

Exemples:                                                                            
_Vector entity1Position(10,15);_                                       
_Vector entity2Position(16,80);_                                 
_float distance = (entity1Position - entity2Position).Magnitude();_                          
..

## La classe _Engine_
 
Cette classe joue le rôle d'admnistrateur dans le programme du projet. 

Elle contient la boucle du programme:
1.  la fonction _**GetInputs()**_ gère les **interactions** entre l'**utilisateur et** le **programme**
2.  la fonction _**Update()**_  **met à jour** les informations du programme
3.  la fonction _**Render()**_  **affiche** le programme    
  
La classe **_Engine_** assure la gestion des paramètres de la fenêtre d'affichage du projet par l'intermédiaire de son membre **__engineWindow_**.                                          
Elle possède un membre de type **_World_**, qui dans la boucle du programme (_voir ci-dessus_), permet de mettre à jour les relations entre toutes les entités, et de les afficher.                                              
Elle fournit le _**deltaTime**_. (temps écoulé entre chaque frame)      

## La classe _World_

### Gestion de l'espace avec la classe _Grid_

La classe _**World**_ possède un membre _**_grid**_, qui est une instance de la classe _**Grid**_.           
Cette dernière permet une gestion optimale des entités en mettant en place une **partition de l'espace simple** (ou spatial partitioning en anglais).   
En effet, l'espace est divisée en arrière plan en petites cellules. Cette méthode permet d'éviter de faire des tests de collisions inutiles entre les entités.    

### Gestion des entités dans le monde 

C'est la classe _**World**_ qui stocke les entités.     
* Elle simule la totalité de leur comportement physique dans la fonction _**Update()**_ via les deux fonctions principales:
1. _**ManageCollisions()**_ 
2. _**UpdateEntities(float dt)**_ (dt pour deltaTime)    


* Les fonctions suivantes de la classe **_World_** sont utilisées dans la boucle du programme, dans la classe _**Engine**_,      
et plus précisémment dans la fonction _**GetInputs()**_, pour faire apparaître des entités selon la forme souhaitée.    
1. _**SpawnRectangle(Vector size, Vector position, Vector velocity, BodyType bodyType, sf::Color color)**_
2. _**SpawnTriangle(Vector scale, Vector position, Vector velocity, BodyType bodyType, sf::Color color)**_            
3. _**SpawnCircle(float radius, Vector position, Vector velocity, BodyType bodyType, sf::Color color)**_


## La classe _**Entity**_

Dans le programme du projet, une entité physique est composé de trois éléments :
* Une **forme**, représentée par le membre **__shape_** de la classe _**Entity**_.
* Un  **collisionneur rectangulaire** représenté par le membre _**_collider**_, utilisé dans la **détection de collisions**
* Un **corps rigide** représenté par le membre _**_rigidbody**_. Ce dernier possède : 
1. Une **vélocité**          
2. Une **masse**
3. Un **type** (_statique ou dynamique_)    
Dans la fonction _**Update(World& world, float deltaTime)**_ de la classe Entity, c'est l'application des forces(ex: _gravité_) à la vélocité du  
 _**_rigidbody**_(_uniquement lorsqu'il est dynamique_), qui crée un mouvement.

# Limites du programme
Durant le développement de ce projet de cours, certaines problématiques, notamment liées aux collisions, ont été résolues en _"supprimant"_ des entités qui présentent des comportement qui n'ont pas pu être complètement résolus à temps. Bien que ce ne soit pas l'objectif désiré au départ, cela assure néanmoins une certaine cohérence visuelle dans l'utilisation de l'engine, en attendant une résolution définitive (_sans suppressions d'entités_), plus proche de l'objectif de départ dans de prochaines mises à jour.


















