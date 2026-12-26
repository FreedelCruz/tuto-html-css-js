# Day 1 : Structure d'un document HTML

## 1. Objetifs

A la fin de cette leçon vous devez être capable de:

- De définir ce que s'est que HTML
- De donner son rôle
- Comprendre ce que s'est qu'une balise
- Qu'est ce qu'un élément
- D'écrire la syntaxe de base
- Comprendre le rôle de chaque élément constituant la syntaxe de base.
  
## 2. Qu'est ce que s'est HTML et quel est son rôle ?

**HTML:** HyperText Markup Language.
C'est un langage de balisage ou encore un langage informatique
qui permet de structurer ou de définir le contenu d'une page web.

## 3. Qu'est ce qu'une balise alors ?

Une **balise** est un élément syntaxique utiliser pour structurer,organiser
ou formatiquer le contenu d'un document informatique.
Elle est notamment utilisée dans les langage de balisage telle que HTML ou XML.
En HTMl elle indique au navigateur comment organiser et afficher le contenu de la page web.

## 4. Qu'est ce qu'un élement en HTML ?

Un élément en html, eh bien c'est un ensemble formé par une balise ouvrante,
une balise fermante et le contenu.

*Exemple:* `<p>Bonjour le monde </p>`
`<p>`:C'est la balise ouvrante,
`</p>`:La balise fermante,
et **Bonjour le monde** c'est le contenu.

Ensemble ils forment l'élément paragraphe.
Par ailleur on distingue également des élements vides.

*Exemple:* `<img src="image/picture1.png" alt='Un paysage'>`ou `<br>`

Syntaxiquement ce sont également des éléments on les appelent des balises
autofermantes ou orphelines. Ne vous inquiter pas de la signification ou du rôle de ces balises nous y reviendrons.

## 5. Syntaxe de base d'une page web

```html
    <!DOCTYPE html>
    <html lang="fr">
        <head></head>
        <body></body>
    </html>
```

## 6. Rôle de chaque élément de la syntaxe

- `<!DOCTYPE html>`:Indique quelle type de document le navigateur devra ouvrir.
Elle indique au navigateur d'utiliser le mode standard afin qu'il puisse utiliser les règles de mise en page moderne.
Elle n'est pas obligatoire pour afficher une page, mais il est fortement recommandé, parce que sans lui certains navigateur passe en quirks mode qui donne une rendue ancienne et incohérente.

- `<html lang='fr'>`.....`</html>`: C'est l'élément racine de la page web. Elle contient tout les autres élément de la page.
`lang='fr'` est ici cee qu'on appelle un attribu, et ici il a pour valeur fr.
Cet attribu permet d'indiquer la langue du contenu, dans notre cas le français.

- `<head>`....`</head>`:C'est l'élément qui contient les informations sur la page web, comme le titre, les métadonnées, l'encodage, les liens vers les fichiers css si éventuellement elles existent.

- `<body>`...`</body>`:C'est l'élément qui contient le contenu princial qui sera afficher  dans le navigateur à notre utilisateur, il s'agit des images , des vidéos, des audios ou bien du text.

## Auteur

Freedel Santa Cruz Vitaly AVOCE
