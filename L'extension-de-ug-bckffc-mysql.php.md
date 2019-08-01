# Gestion de BDD MySql

PHPMyAdmin est un très bon outil pour gérer une base de donnée MySQL, mais chacun conviendra que ce n'est pas très confortable a utiliser pour mettre en ligne ou même mettre à jours les contenus d'un blog ou d'un site web. L'extension que je propose permet la mise à jour des contenus via une interface web plus conviviale.

## Que fait l'extension de base ?

L'extension affiche le contenu des tables de votre base de donnée MySQL. Elle vous permet en standard : 
* de présenter sous forme d'un tableau paginé les enregistrements de la table
* d'ajouter un enregistrement dans la table
* de modifier un enregistrement
* de copier un enregistrement
* de supprimer un enregistrement ou un lot d'enregistrement
* d'exporter au format CSV le contenu de la table

Et ce quelque soit la structure de la table, bref comme un PHPMyAdmin light mais ...
Pour peu que vous respectiez certaines conventions de nommage vous pourrez faire mieux sans rien coder de plus.

## Développement/construction par convention

Les conventions cités ci-après sont celles recommandées et intégrées par défaut, elles peuvent-être modifiées par codage/configuration. Nous verrons peut-être plus tard comment.

### Les conventions de bases

1. Le premier champ de la table doit être nommé id, être une clé primaire et être en auto-incrément.
2. Les clés étrangères doivent-être nommées id_{$table}
3. Si une table A contient un clé étrangères id_B (de la table B donc), B doit contenir un champ label, ou label_{$lang}