# Day 3 : images, chemins relatifs et chemins absolus

## 1. Objectifs

A la fin de cette leçon, nous devons être capable :

- d'insérer une image dans une page web
- de manipuler une image à notre guise (agrandir ou réduire)
- déférencier un chemin relatif et un chemin absolu
  
## 2. Insection d'une image dans une page web

Pour intégrer une image dans une page web, nous utilisons la balise img avec son
attribut src qui prend comme valeur le chemin qui mène vers l'image en question.

**Syntaxe:**
`<img src="image.png" alt="Paysage">`

Comme vous l'aurez remarquer c'est un élément vide donc n'as pas de balise fermante.
Ici l'attribut universel alt est utiiliser et prend comme valeur une petite description de l'image s'affichera dans le cas le navigateur ne pourra pas afficher l'image ou dans le cas où l'affichage de celle-ci prends du temps. En d'autre thème. c'est un text alternatif.
Cet attribut est  souvent utiliser pour améliorer l'assebilité de la page web.
par dans le cas d'utilisateur d'un navigateur non-visuel ou dans le cas de navigation d'un mal  voyant etc...

**Comment manipuler une image?**
Pour cela nous faisons usage des attribut telle que width pour lageur et heigth pour hauteur.
**Syntaxe:**
`<img src="image.png" alt="Paysage width="150px" heigth="220px">`

## 3. Chemin relatif
