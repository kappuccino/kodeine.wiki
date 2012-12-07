# Less for Kodeine

#### L'idée de base

1. La compilation des fichiers MASTER LESS se fait en local.
2. PHP Storm appel un script NodeJS qui s'occupe de compiler chaque master

#### En détail

PhpStorm lance un script node qui compile chaque MASTER LESS, a la fin de l'execution du script, les fichiers CSS générés sont uploadés.

Un fichier <code>config-less.less</code> contient la liste des MASTER
<pre>
["/media/ui/css/_style.less"]	
</pre>

quand on lance le script depuis phpStorm, le scipt node remonte l'arborescence pour trouver le fichier de config le plus haut (dossier parent), si aucun n'est trouver, le fichier est compiler

## Image
![](img/06-tantalization-simon-bolz.jpeg)