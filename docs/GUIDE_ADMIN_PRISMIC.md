# Guide administrateur · Gérer le site avec Prismic

> Ce guide est destiné aux personnes qui mettent à jour le contenu du site. Aucune connaissance technique n’est nécessaire.

---

## 1. Se connecter

1. Ouvrez votre navigateur et allez sur : **https://prismic.io/dashboard**
2. Connectez-vous avec votre compte.
3. Cliquez sur le projet **« La Marbrerie – traiteur »**.

Vous arrivez sur la page d’accueil du tableau de bord Prismic qui recense toutes les pages, la navbar et le footer


---

## 2. Les pages du site

Il existe **deux types de pages** dans Prismic :

| Type de page | À quoi ça sert ? | Combien y en a-t-il ? |
| --- | --- | --- |
| **home** | C’est la page d’accueil (`/`). | Une seule, déjà créée. |
| **page** | Ce sont les pages intérieures (`/nom-de-la-page`). | Autant que nécessaire. |

> Pour créer une nouvelle page, vous utiliserez toujours le type **Page**.

---

## 3. Modifier une page existante

1. Cliquez sur l’icône **Documents** en haut à gauche (les deux pages superposées).
2. Vous voyez la liste des pages. Cliquez sur celle que vous voulez modifier.
3. Faites vos modifications.
4. Cliquez sur le bouton **Publish** en haut à droite pour mettre en ligne.

> **Important :** après avoir cliqué sur **Publish**, le site se mettra à jour **automatiquement**. Cela peut prendre **1 à 2 minutes** avant que les modifications apparaissent en ligne. Pensez à rafraîchir la page du site (ou vider le cache de votre navigateur) si nécessaire.

---

## 4. Créer une nouvelle page

1. Cliquez sur **Create new** puis choisissez **Page**.
2. Remplissez les informations :
   - **UID** : c’est l’adresse de la page dans le navigateur. Par exemple, si vous écrivez `traiteur-dejoux`, la page sera accessible à `https://www.votresite.fr/traiteur-dejoux`.
     - Utilisez uniquement des lettres minuscules, des chiffres et des tirets (`-`).
     - N’utilisez pas d’espaces, d’accents ni de caractères spéciaux.
   - **Meta Title** : titre qui apparaît dans l’onglet du navigateur et dans Google.
   - **Meta Description** : courte phrase qui décrit la page pour Google.
   - **Meta Image** : image affichée quand la page est partagée sur les réseaux sociaux (facultatif).
3. Ajoutez vos sections (voir ci-dessous).
4. Cliquez sur **Publish**.

---

## 5. Ajouter, modifier ou supprimer une section dans une page

Une page est constituée de **sections** que l’on ajoute les unes en dessous des autres. En langage Prismic, on appelle cela des **Slices**.

*Après chaque modification ou ajout pensez à **Publish** (en haut à droite)*

### Ajouter une section

1. Ouvrez une page.
2. Dans la colonne du milieu ou dans celle de gauche, cliquez sur le bouton **Add slice**.
3. Choisissez le type de section que vous voulez ajouter (voir la liste ci-dessous).
4. Remplissez les champs.
5. Pour changer l’ordre, glissez-déposez la section à l’endroit souhaité.

### Modifier une section

- Cliquez sur le nom de la section dans la colonne de droite puis modifiez les champs (texte, image, lien, etc.)

### Supprimer une section

- Cliquez sur les **trois petits points** à droite du nom de la section puis sur **Delete**.

### Positioner une section sur le site

- Vous pouvez, via les flèches ou via le bouton avec les 6 points déplacer les sections. Leur ordre d'affichage dans Prismic correspond à l'ordre sur le site.

---

## 6. Les sections disponibles

Voici toutes les sections que vous pouvez utiliser dans une page.

### Hero Image Grid

Présentation d’accueil avec un titre, un texte, un bouton et un collage d’images.

- **Title** : grand titre.
- **Description** : paragraphe explicatif.
- **CTA** : bouton principal (texte + lien).
- **Images** : plusieurs images affichées sous forme de collage.
- **Background color** : couleur de fond (`vert`, `jaune` ou `bleu`).

### Section Heading

Titre de section centré sur fond coloré.

- **Pre-title** : petit texte au-dessus du titre.
- **Title** : titre principal.
- **Background color** : couleur de fond.

### Highlight Content With Image

Section avec une image d’un côté et du texte + un bouton de l’autre.

- **Main image** : image principale.
- **Icon** : petite icône au-dessus du titre.
- **Title** : titre.
- **Description** : texte.
- **Primary button** : bouton.
- **Background color** : couleur de fond.

> Deux variantes existent : image à droite ou image à gauche.

### Feature Grid

Grille d’images avec un titre associé (par exemple : catégories de prestations).

- **Title** : titre de la section.
- **Description** : sous-titre.
- **Features** : liste d’éléments, chacun avec une image, un titre et un lien.
- **Background color** : couleur de fond.

### Icon Text Grid

Grille de blocs avec une icône, un titre et une description.

- **Section title** : titre.
- **Section description** : description.
- **Items** : liste des blocs (icône + titre + description).
- **Background color** : couleur de fond.

### Headline CTA Banner

Bannière avec un titre, une description et un bouton.

- **Title** : titre.
- **Description** : texte.
- **Button** : bouton d’action.

### Pricing Cards

Cartes de tarifs côte à côte.

- **Cards** : chaque carte contient :
  - **Title** : nom de la formule.
  - **Price** : prix.
  - **Per Person Note** : précision (ex. : « par personne »).
  - **Description** : courte description.
  - **Reservation Button** : bouton de réservation.
  - **Features list** : liste des avantages sous forme de puces.
- **Background color** : couleur de fond.

### Menu Items With Grouped Extras

Section de type carte de menu avec images et extraits de menu.

- **Section Title** : titre.
- **Subtitle** : sous-titre.
- **Menu Items** : images avec description.
- **Extras title** : titre de la partie extras.
- **Extras List** : liste d’extras.
- **Background Color** : couleur de fond.

### Image Gallery

Carrousel d’images.

- **Title** : titre de la galerie.
- **Images** : images du carrousel.
- **CTA Button** : bouton sous le carrousel.
- **Background color** : couleur de fond.

### Logo Grid

Grille de logos (partenaires, labels, certifications…).

- **Title** : titre.
- **Logos** : liste de logos avec un libellé optionnel.
- **Background color** : couleur de fond.

### Testimonial Carousel

Carrousel de témoignages clients.

- **Section Title** : titre.
- **Testimonials** : liste de témoignages, chacun avec :
  - **Testimonial Content** : le témoignage.
  - **Author Name** : le nom de la personne.
- **Background color** : couleur de fond.

### Contact Form

Formulaire de contact. Ajoutez simplement cette section : le formulaire est automatiquement affiché. Aucun champ supplémentaire à remplir.

---

## 7. Modifier la barre de navigation (Navbar)

La barre de navigation en haut du site est un document unique appelé **navbar**.

1. Dans le tableau principal cliquer sur **Navbar - barre de navigation**

### Ce que vous pouvez modifier

- **Logo** : image du logo affichée dans la barre de navigation.
- **Links** : liens du menu.
  - Chaque lien contient :
    - Le **texte** du lien.
    - La **page** vers laquelle il pointe.
- **Button** : bouton visible à droite de la navigation (texte + lien).

### Ajouter un lien

1. Dans le champ **Links**, cliquez sur **Add an item in links element**.
2. Cliquez sur **choose link type**.
3. Choisissez **Link to a document** pour pointer vers une page Prismic, ou **Link to the Web** pour une URL extérieure.
4. Saisissez le texte du lien.

*Après chaque modification ou ajout pensez à **Publish***

---

## 8. Modifier le pied de page (Footer)

Le pied de page est un document unique appelé **footer**.

1. Dans le tableau principal cliquez sur **Footer - pied de page** 

> À noter que le footer est composer de 3 colonnes Traiteur, le groupe, nous suivre. Il est actuellement possible de changer et d'ajouter des liens dans ces colonnes mais pas de changer les titres (il faudra demander au développeur si besoin)


### Ce que vous pouvez modifier


- **Traiteur link** : liens de la colonne « Traiteur ». 
- **Marbrerie link** : liens de la colonne « Le groupe ».
- **Social media** : icônes et liens des réseaux sociaux.
  - **Icon** : image du logo du réseau social (ex. : Instagram, Facebook).
  - **Link** : lien vers le profil.
- **Text** : petit texte affiché dans le pied de page (à droite).
- **Button** : bouton d’action (texte + lien).

> N’oubliez pas de **Publish** pour que les modifications apparaissent sur le site.

---

## 9. Ajouter ou remplacer une image

### Depuis une section

1. Ouvrez le champ image désiré.
2. Cliquez sur **Choose a media**.
3. Vous pouvez :
   - sélectionner une image déjà présente dans la bibliothèque,
   - ou cliquer sur **Upload** pour importer une nouvelle image depuis votre ordinateur.
4. Validez.

### Bonnes pratiques pour les images

- Préférez des images **légères** (moins de 200 Ko).
- Pour réduire la taille des images : passer les au format webp par exemple sur ce site https://pictowebp.com/ (mais il y en a plein)
- Pour les logos et icônes, utilisez un format **PNG** ou **SVG** avec fond transparent si nécessaire.
- respectez bien les dimensions : pas besoin de mettre une image de 3000px pour une emplacement qui ne fait que 250px

---

## 10. Créer un lien vers une page du site

Dans beaucoup de champs (bouton, lien d’une carte, lien d’un menu…), Prismic vous propose de choisir la destination du lien.

1. Cliquez sur le champ **Choose link type**.
2. Choisissez **Link to a document**.
3. Sélectionnez la page que vous voulez ouvrir.
4. Remplissez le **texte** du lien si le champ le demande.
5. Cochez **Open in new tab** uniquement si vous souhaitez ouvrir une page extérieure dans un nouvel onglet.

---

## 11. Publier ses modifications

À chaque fois que vous modifiez un contenu, vous devez cliquer sur **Publish** en haut à droite. Sinon, vos modifications restent en brouillon et ne sont pas visibles sur le site.

> À noter que Prismic sauvegarde automatiquement les changements sans les publier, donc pas de besoin de cliquer sur un bouton pour ne pas perdre les modifications que vous voulez publier ultérieurement

### Après publication

- Le site se met à jour automatiquement.
- Rafraîchissez le site dans votre navigateur pour vérifier le rendu
- la mise à jour peu parfois prendre **30 secondes à 1 minute** (grand max)
- Si la page ne change pas, essayez d’appuyer sur `Ctrl + F5` (Windows) ou `Cmd + Maj + R` (Mac) pour vider le cache.

---

## 12. Cas pratiques courants

### Je veux changer le texte de la page d’accueil

1. Ouvrez le document **Home**.
2. Localisez la section à modifier dans la liste des slices.
3. Modifiez les champs.
4. Cliquez sur **Publish**.

### Je veux ajouter une nouvelle page « Nos prestations »

1. Créez un document de type **Page**.
2. Mettez l’UID `nos-prestations`.
3. Remplissez le titre et la méta-description.
4. Ajoutez les sections souhaitées.
5. Publiez.
6. Ajoutez un lien vers cette page dans la **Navbar** et dans le **Footer**

### Je veux mettre à jour les tarifs

1. Ouvrez la page contenant la section **Pricing Cards**.
2. Modifiez les cartes existantes ou ajoutez-en de nouvelles.
3. Publiez.

### Je veux changer les icônes des réseaux sociaux

1. Ouvrez le document **Footer**.
2. Dans **Social media**, remplacez l’image de l’icône et/ou le lien.
3. Publiez.

---

## 13. Règles à respecter pour ne pas casser le site

- **Ne supprimez pas le document Home** : c’est la page d’accueil.
- **Ne supprimez pas les documents Navbar et Footer** : ils sont utilisés sur toutes les pages.
- **Ne mettez pas d’espaces dans les UID** de pages : utilisez des tirets (`-`).
- **Évitez d’uploader des images trop lourdes** : cela ralentit le site.

---

## 14. Si quelque chose ne va pas

| Problème | Cause probable | Que faire ? |
| --- | --- | --- |
| Mes modifications n’apparaissent pas | Le contenu n’est pas publié. | Vérifiez que vous avez cliqué sur **Publish**. |
| Toujours rien après 2 minutes | Cache du navigateur. | Rafraîchissez avec `Ctrl + F5` / `Cmd + Maj + R`. |
| Une nouvelle page donne une erreur 404 | Le lien n’est pas bon ou l’UID contient un espace. | Vérifiez l’UID dans Prismic et l’URL dans le navigateur. |
| Je ne trouve pas une section | Elle a peut-être été supprimée. | Vérifiez dans la liste des slices du document. |

Si le problème persiste, contactez la personne en charge du développement du site avec l’URL de la page concernée et une capture d’écran.

---

## 15. Lexique simple

| Mot | Explication |
| --- | --- |
| **Page builder** | Outil principal de Prismic pour modifier les pages. |
| **Document** | Un contenu dans Prismic (ex. : une page, le footer, la navbar). |
| **Slice / Section** | Un bloc réutilisable qui compose une page (titre, galerie, tarifs…). |
| **UID** | L’adresse web d’une page. |
| **Publish** | Action qui met le contenu en ligne sur le site. |
| **Rich text / Structured text** | Un champ où l’on peut mettre du texte avec titres, listes, liens, etc. |
| **Group** | Un champ qui permet d’ajouter plusieurs éléments identiques (plusieurs images, plusieurs liens…). |

---

*Document créé pour l’administration du site La Marbrerie – traiteur.*
