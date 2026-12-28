# Day 2 : Titre, paragrahe, mise en valeur, lien, listes

## 1. Objectif

A l'issue de cette leçon nous devons être capable :

- d'écrire un titre,
- d'écrire une paragraphe,
- de mettre en valeur un bout de texte,
- de faire un lien entre différents fichiers html,
- d'écrire une liste ordonnée et non-ordonnée en HTML.

## 2. Les titres en HTML, Comment ça s'écris?

En HTML il y a six (06) niveaux de titres:

- `<h1></h1>`
- `<h2></h2>`
- `<h3></h3>`
- `<h4></h4>`
- `<h5></h5>`
- `<h6></h6>`,
Chaque élément représente un niveau différent de contenu dans le document ; `<h1>` représente le titre principal, `<h2>` les sous-titres, `<h3>` les sous-sous-titres, et ainsi de suite.

### Syntaxe

```html
    <body>
        <h1>Présentation</h1>
        <h2>Nom, prénom, age:</h2>
        <p>Bonjour je m'appelle Freedel AVOCE, j'ai 23 ans et je suis étudiant à HECM Calavi au Bénin.</p>
        <h2>Ou je vis ?</h2>
        <p>Je vis à Calavi précisemant a zogbadjè.</p>
        .....
        ....
        ...
        ..
        .
    </body>
```

## 3. Paragraphe

Pour écrire des paragraphes en html on utilise la balise p (`<p></p>`).
*Syntaxe:*
`<p>Ceci est un paragraphe</p>`
Toute cette forme ce qu'on appelle l'élément paragraphe.

## 4. Comment mettre en valeur un bout de texte en HTML?

Eh bien nous disposons de pas mal de balise dans ce cas.

- `<strong>....</strong>`: Indique que le contenu a une certaine importance.
    Cela ce traduit par la mise en gras du contenu dans le navigateur.
    **Attention !!!**
    Cela voudrait pas dire que pour mettre un text en gras il faut faire usage de strong.
    Pour le faire on utilisera le CSS.
    **Syntaxe :**
    `Je suis <strong>beau.</strong>`. Ce bout de code met une importance particulière a beau.

- `<em>...</em>`:est utilisé pour mettre un accent sur mot.
    Cela se traduit par l'utilisation de l'italique sur le mot concerné.
    **Attention !!!**
    Cela voudrait pas dire que pour mettre un text en italique il faut faire usage de strong.
    Pour le faire on utilisera le CSS.
    **Syntaxe :**
    `Je suis <em>content</em>que tu ne sois pas venu en retard.`

## 5. lien et ancre

Pour faire un lien il suffit de faire usage de la balise `<a></a>` avec son attribut href qui prend pour valeur le nom du fichier ou site déjà existant qu'on veut pointer.
**Exemple:**
Supposons que nous voulons faire le lien pour aller sur wikipédiat par exemple.

```html
    <!-- Lien vers un site externe -->
    <p>Cliquer ici pour aller sur <a href="https://www.wikipedia.org">wikipedia</a></p>

    <!-- lien vers une autre page ici contact.html  -->
     <a href="contact.html">Contact</a>
```

**Ancre :**

On parle d'ancre lorsqu'on fait un lien vers une partie spécifique de la page.
Nous avons souvent eu a cliquer sur (aller en haut ou aller vers bas etc..) ce sont des exemple d'ancre.
Pour le fait l'on ajoute l'attribut id à l'élément qu'on veut pointer puisque ce dernier est. unique dans une page histoire de ne pas avoir des incohérence ou un résultat non voulu.

```html
    <h1 id="competence">Compétemces</h1>
    <p>je sais coder en html</p>
    <p>je sais styliser avec du css</p>
    <p>je sais ajouter de l'interaction avec javaScript</p>
    ....
    ....
    ....
    ...
    ...
    ...
    ..
    ..
    ..
    ..
    .
    .
    .
    .
    <a href="#comptence">Aller vers le haut</a>
```

Le comportement attendu est que au clic sur le 'lien aller vers le haut', que le navigateur nous ramène au niveau du titre principale si entre temps en scrollant il a disparu de l'écran.
Et vous remarquerez que l'attribut href a pour valeur cette fois #competence. # pour dire au navigateur que c'est l'id d'un l'élément que nous recherchons.

## 6. Liste ordonnée et liste non ordonnée

- Liste non ordonnée
  
  Pour écrire une liste non ordonnée en html on utilise la balise ul avec li
  ul pour unordinary list et li pour list item.

  Syntaxe:

  ```html
    <!-- Liste de fruits -->
    <ul>
        <li>Raisin</li>
        <li>Mangue</li>
        <li>Papaye</li>
        <li>Banane</li>
    </ul>
  ```

  Le resultat se présentera sur cette forme:
  . Raisin
  . Mangue
  . Papaye
  . Banane

  - Liste Ordonnée
  
  Pour écrire une liste ordonnée de chose en html on utilise la balise  ol avec la balise li.
  ol pour ordinary list et li comme vous le savez déjà list item.

  Syntaxe:

  ```html
    <!-- Liste de pieces à fournie -->
    <ol>
        <li>Carte  d'identité</li>
        <li>Relevé de notes</li>
        <li>Certificat de scolarité</li>
        <li>CV</li>
        <li>Lettre de motivation</li>
    </ol>
  ```
  
  Le resultat se présentera dans le navigateur comme suit

  1. Carte d'identité
  2. Relevé de notes
  3. Certificat de scolarité
  4. CV
  5. Lettre de motivation

Cependant il existe d'autre variante comme par exemple une liste ordonnée avec les lettres de l'aphabet ou des chiffres romain majuscule comme miniscule.
Dans ce cas on utilise l'attribut type qui peut prendre comme valeur a ou A pour l'alphabet, i ou I pour les chiffres romain.

```html
    <ol type="A">
        <li>...</li>
        <li>...</li>
        <li>...</li>
        <li>...</li>
    </ol>
```

**Auteur :**AVOCE Freedel Santa cruz Vitaly
