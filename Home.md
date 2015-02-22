## Bienvenue sur le wiki de parchemine

Ce wiki a pour objectif de rassembler les trouvailles de ceux qui explorent la programmation sur le seveur Gnancraft.

## lancer une ligne de programme

Pour lancer une ligne de programme, ouvre le chat (touche "t"), et précède ta commande par "/js".
Par exemple : `/js box(blocks.air)`.

Dans cette page, on ne précise pas "/js" au début de chaque ligne. Mais pour essayer une trouvaille, il faut penser à ajouter ce "/js" à chaque début de ligne.

## Quelques exemples (à compléter)

Transformer un bloc (celui qui est sous la souris) en pierre :  
`box(blocks.stone)` ou `box(1)`

Créer un bloc d'or au dessus du bloc sous  la souris :  
`up(1).box(blocks.gold)`

Créer un pavé en or de 3 blocs de large, 2 de haut, et 4 de profondeur :  
`up(1).box(blocks.gold,3,2,4)`

Faire un cube de tnt qui explose (8oskar8)  
`box(blocks.redstone,2,1,2).up(1).box(blocks.tnt,2,2,2)`

Faire un triangle  (8oskar8)  
`up(1).prism(10,10)`

## De la documentation (en anglais)

Le module installé sur le serveur gnancraft est "Scriptcraft".
La documentation (en anglais) sur ce module ce trouve sur ce site : http://scriptcraftjs.org/

## Pour ajouter ses propres découvertes dans cette page

Il est nécessaire de :

* se créer un compte sur github
* envoyer son identifiant github à Raphaël
 
