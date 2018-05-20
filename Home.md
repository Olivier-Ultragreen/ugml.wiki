# UGML - UltraGreen Markup Language

## Historique

UGML pour UltraGreen Markup Language. Au départ (1998) conçu (par moi-même et par Romain Georges) comme un language à balise générique, conçu pour pouvoir être interprété par des programme dans plusiseurs languages de programmation.

Si ça intéresse quelqu'un je pourrai vous faire un historique plus complet et un point sur la philosophie qui à conduit à ce développement.

## Etat de l'art

A l'heure actuelle le projet n'est plus suivi et maintenu que par moi-même en PHP. Les projets de parseur en Ruby/C ayant été abandonné faute de temps. Et se limite dans ses applications à Web.

## Fonctionnement

Très rapidement UGML peut-être comparé aux short tags de Wordpress. Le parseur remplace une chaine par une autre. Parlons Web. UGML vous permet de placer un "tag UGML" dans votre page HTML, lorsque le parseur rencontre ce tag, il le remplace par la chaine de retournée par la fonction PHP à laquelle vous avez associé le TAG.

## Analysons ensemble un fichier UGML ?

Prenons l'exemple d'un fichier UGML fourni en standard avec l'extension bckffc (pour backoffice).

`
[HEADER ugd=|ug-bckffc.ugd| type=|root| lang=|fr| country=|FR| nav=|ok| title=|gestion des accès| position=|00| group=|root|/]
[include file=|../templates/bckffc/bckffc-start.ugml|/]
<div id="content">
[bckffcStd 
	table=|bckffc_user| 
	globalActions=|add,import,export| 
	itemActions=|edit,copy,delete| 
	groupActions=|delete|
	limit=|10|
/]
</div>
[include file=|../templates/bckffc/bckffc-stop.ugml|/]
`

On y distingue plusieurs choses, un [HEADER /], 2 tags [include /], un tag [bckffcStd /] et un peu de HTML.
Commençons par le plus simple.

### Les [include /]

De façon très intuitive les [include /] permettent (dans leur définition classique, mais nous y reviendrons) d'inclure à l'endroit ou ils se trouvent le contenu du fichier défini via le paramètre file=||. Notons que, toujours dans cette utilisation classique du tag, les fichiers bckffc-start.ugml, et bckffc-stop.ugml seront interprétés par le parseur avant de remplacer les tags correspondants. 

Le parseur fonctionne de façon récursive, il est donc possible même si cela n'est pas recommandé de faire des include dans des includes jusqu'à epuisement des ressources mémoire ou CPU et même de créer un boucle infinie, donc attention à ce que vous faites :). 

Comme le tag [bckffcStd /] n'est pas lui de compréhension intuitive il faut d'abord le [HEADER /]

### LE [HEADER /]

Le [HEADER /] est un tag particulier qui se trouve forcemment sur la première ligne du fichier UGML. Il défini un certain nombre de paires clé/valeurs qui pourrons être exploités plus tard. La seule paire clé qu'il est indispensable de définir pour tout fichier UGML est la clé ugd=||. Celle-ci permet au parseur de savoir comment interprêter les tags présents dans le fichier UGML. La valeur de cette clé indique au parseur quel fichier UGD contient le mappage des tags.


