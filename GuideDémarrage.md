# Programmer dans Minecraft !
Lisez ce petit document pour bien démarrer.
## Règle n°1 : respecter les autres joueurs
Vous allez vous connecter à un serveur où d'autres gens, certains qui sont à côté de vous, d'autres connectés par internet, sont aussi en train de jouer. Faites attention à ne pas les empêcher d'apprendre eux aussi… Le mieux pour expérimenter, c'est de se trouver un coin tranquille.
## Comment se connecter au serveur
Lancez Minecraft (dernière version : 1.8.3), allez dans « Multijoueur ». Connectez-vous au serveur `gnancraft.ut7.fr`.
## Pour commencer : créer et détruire des blocs
Vous remarquerez tout de suite une différence par rapport au Minecraft « normal » : impossible de casser ou de poser des blocs. Même pour ça, il va falloir programmer !
Mettez-vous face à un bloc, appuyez sur « t » puis tapez la commande suivante, en terminant par « Entrée » :
```
/js box(blocks.wood)
````

Normalement, le bloc que vous regardiez s'est transformé en bois.
Essayez maintenant celle-ci :
```
/js up(2).box(blocks.wood)
```

Cette commande fait « monter » le « créateur de blocs » de deux cases vers le haut avant de lui faire poser un bloc de bois. D'autres commandes de déplacement :
```
/js down(1)...
/js left(1)...
/js right(1)...
/js fwd(1)...
/js back(1)...
```

Pour découvrir le nom d'autres types de blocs, tapez le début d'une commande, sans appuyer sur « Entrée » :
```
/js box(blocks.
```

Puis appuyez sur la touche « Tab ». Le jeu vous proposera une liste de types de bloc à mettre à la place de « blocks.wood ». Essayez la touche « Tab » à chaque fois que vous voulez savoir quelles commandes sont possibles (mais ça ne marche pas à tous les coups).
Certains blocs peuvent avoir une couleur, par exemple avec la laine :
```
/js box(blocks.wool.red)
```

On peut créer plus d'un bloc à la fois :
```
/js up(1).box(blocks.obsidian,4,5,1)
```

Cette command « monte » d'un bloc puis crée une « boîte » d'obsidienne de 4 blocs de large, 5 blocs de haut et 1 bloc de profondeur.
On peut aussi enchaîner les commandes avec un « . », essayez par exemple :
```
/js up(1).box(blocks.gold,3,1,3).up(1).fwd(1).right(1).box(blocks.beacon)
```

Quelques autres commandes à essayer, en vrac

```
/js box(blocks.air,5,5,5)
```
```
/js sphere0(blocks.ice, 8)
```
```
/js self.teleportTo(up(1).getLocation())
```
```
/js self.motionY = 2
```
```
/js self.maxHealth = 100
```
```
/js up(2).box(blocks.wool.blue).times(10)
```