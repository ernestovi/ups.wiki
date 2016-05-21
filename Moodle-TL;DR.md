# Intégration
## A. Créer un nouveau thème Bootstrap
**Objectif** : créer les bases de la nouvelle apparence du site
* Aller dans moodle/theme
* Faire une copie du répertoire clean, et renommer la copie avec le nom de thème choisi (ici nomdutheme)
* Ouvrir chaque fichier .php de chaque répertoire et sous-répertoire, et remplacer (Ctrl F) toutes les occurences du terme "clean" par "nomdutheme"
* Dans le répertoire lang/en du thème, renommer theme_clean.php en theme_nomdutheme.php
* Dans le répertoire lang, copier le sous-répertoire "en" du thème et renommer la copie en "fr"
* Traduire les chaînes de caractère du fichier theme_nomdutheme.php en français
* Se connecter sur le site Moodle avec son navigateur

## B. Surcharger le css du thème Bootstrap
**Objectif** : personnaliser la base bootstrap
* Aller dans Administration Moodle > Fonctions avancées > Présentation > Thèmes > nomdutheme.
* Un champ correspondant à theme_nomduchamp | customcss permet de saisir directement des règles css supplémentaires. Remplissez le champ et enregistrez.

## C. Ajouter du HTML dans le `<head>`, tout en haut de la page (avant le `<header>`) et/ou tout en bas de la page (après la balise `<footer>`)
**Objectif** : pouvoir déclarer d'autres ressources (css, js, métadonnées...) ou ajouter du contenu tout en haut et tout en bas
* Aller dans l'administration Moodle > Fonctions avancées > Présentation > HTML additionnel
* Mettre son code :
    * dans le premier textarea ("Dans HEAD") pour ajouter des ressources dans le header
    * dans le second ("Lorsque BODY est ouvert") pour ajouter du contenu tout en haut de la page
    * dans le troisième ("Avant la fermeture de BODY") pour ajouter du contenu tout en haut de la page

## D. Ajouter un logo dans le header
**Objectif** : ajouter facilement le logo de l'association dans le header
* Aller dans Administration Moodle > Fonctions avancées > Présentation > Thèmes > nomdutheme.
* Un champ correspondant à theme_nomduchamp | logo ("Logo" pour UPStheme) permet de glisser l'image du logo.

## E. Ajouter du HTML dans le footer
**Objectif** : ajouter facilement les éléments du pied de page
* Aller dans Administration Moodle > Fonctions avancées > Présentation > Thèmes > nomdutheme.
* Un champ correspondant à theme_nomduchamp | footnote ("Contenu du pied de page" pour UPStheme) permet de saisir directement le contenu qui s'affichera dans le pied de page. Cliquer sur l'icône "Affichez plus de boutons" de l'éditeur de texte (c'est la première).
* D'autres boutons apparaissent. Cliquer sur le bouton HTML (le dernier).
* Coller dans le champ le contenu à afficher, au format HTML et enregistrer les modifications.

## F. Ajouter du HTML dans un nouveau bloc du tableau de bord
**Objectif** : créer facilement de nouvelles tuiles sur le tableau de bord
* Aller sur le tableau de bord par défaut (/moodle/my/indexsys.php) et cliquer sur le bouton "Modifier cette page"
* Un nouveau bloc "Ajouter un bloc" apparaît, généralement en bas à gauche. Choisir dans la liste déroulante de ce bloc l'option "HTML".
* Un nouveau bloc intitulé "(Nouveau bloc HTML)" apparaît. Cliquer sur l'icône "Actions" du bloc (le petit rouage) et choisir "Configurer le bloc"
* Au dessus du champ Contenu de "Réglages du bloc", cliquer sur l'icône "Affichez plus de boutons" de l'éditeur de texte (c'est la première).
* D'autres boutons apparaissent. Cliquer sur le bouton HTML (le dernier).
* Coller dans le champ le contenu à afficher, au format HTML et enregistrer les modifications.
* Le bloc peut aussi être déplacé dans une autre colonne, en maintenant appuyé l'icône "Déplacer le bloc nomdubloc" et en faisant un glisser-déposer à son nouvel emplacement.

##G. Ajouter / supprimer du HTML, du JavaScript ou du php quasiment n'importe où dans la page
**Objectif** : créer les éléments statiques ou dynamiques définis sur les maquettes qui n'existent pas par défaut, et supprimer ceux qui existent pas défaut mais ne figurent pas sur les maquettes.
* Aller dans nomdutheme/layout. Les layouts sont l'équivalent des squelettes chez SPIP.
* Repérer le bon layout .php : par exemple les pages à trois colonnes - comme le tableau de bord - utilisent le layout column3.php. Ouvrir le layout dans un éditeur de code.
* Pour vérifier que le bon layout a bien été séléctionné, changer par exemple le contenu de la balise `<title>`, enregistrer les modifications et actualiser la page Moodle. 
* Le titre (celui qui s'affiche dans l'onglet du navigateur) devrait avoir changé. Annuler la modification.
* Repérer l'élément HTML ou l'instruction PHP à remplacer / effacer, ou l'endroit où insérer les nouvelles balises / instructions, et faire la modification. Sauvegarder, actualiser la page.
* NOTE : surtout utile pour le `<header>` et le `<footer>` : par exemple la méthode E. pour ajouter du texte dans le footer ne permet pas d'effacer le contenu par défaut du footer, et il n'y a pas de champ pour ajouter du contenu directement dans le header.
* De plus, aucune des méthodes décrites précédemment ne permet d'utiliser du php contrairement à celle-ci.
* IMPORTANT : penser à réaliser vos modifications dans tous les layouts si les changements opérés doivent apparaître sur tout le site.

##H. Modifier le contenu des $OUTPUT
**Objectif** : pouvoir ajouter / supprimer du HTML des outputs, pour un niveau de personnalisation plus poussé.
Explications : certains conteneurs contenant plusieurs éléments sont affichés par l'appel d'une des méthodes de l'objet $OUTPUT. 
Exemple avec `<?php echo $OUTPUT->full_header(); ?>` qui affiche le titre de la page, le fil d'Ariane et le bouton "Modifier cette page" dans une balise `<header id="page-header">`.
Si l'on voulait par exemple supprimer uniquement le fil d'Ariane et garder le reste :
* Ouvrir les deux fichiers suivants : nomdutheme/classes/core_renderers.php et bootstrapbase/renderers/core_renderers.php
* Dans le core_renderers.php de bootstrapbase, identifier le renderer qui gère l'affichage du fil d'Ariane, ici navbar().
* Copier la fonction navbar et la coller dans le fichier core_renderers.php de nomdutheme, entre les parenthèses de la classe theme_nomdutheme_core_renderer
* Effacer les bouts de code qui correspondent au fil d'Ariane.
* Sauvegarder et actualiser la page.

##I. Afficher des textes différents selon la langue
(en cours)

##J. Changer les éléments apparaissant dans la colonne centrale de la page d'accueil
* Aller à Administration du site > Page d'accueil > Réglages page d'accueil.
* Choisir les éléments apparaissant en page d'accueil, dans les menus déroulants ("Page d'accueil" et "Éléments de la page d'accueil, une fois connecté")

##K. Changer le nombre de colonnes sur une page
**Objectif** : pour intégrer les maquettes où ne figurent qu'une seule colonne
* Ouvrir bootstrapbase/config.php, et repérer en fin de fichier l'attribut $THEME->layouts, en particulier son contenu.
Explication : layouts affecte à chaque type de page (page d'accueil du site, page d'accueil d'un cours, catégorie des cours)... un "layout", c'est à dire une structure parmi celles présentes dans le sous-dossier layout du theme.
On peut constater dans $THEME->layouts que le layout columns3.php (une structure à trois colonnes) est celui le plus fréquemment utilisé à travers le site.
Par exemple dans $THEME->layouts on trouve(sans les commentaires fr en fin de ligne): 

    ```php
    // The site home page.
    'frontpage' => array( // "frontpage" est le nom de la page d'accueil 
        'file' => 'columns3.php', // désigne le nom de fichier du layout de cette page d'accueil, à savoir columns3.php, un layout à trois colonnes.
        'regions' => array('side-pre', 'side-post'), // désigne les noms des classes de la première colonne et de la dernière colonne 
        'defaultregion' => 'side-pre', // par défaut les blocs ajoutés à la page se positionnent dans cette colonne
        'options' => array('nonavbar' => true), // la barre de navigation n'apparaît pas sur cette page
    ),
```

Il suffirait de remplacer le 3 de `'file' => 'columns3.php'` par un 2, d'enregistrer et d'actualiser la page d'accueil pour que le layout de la page d'accueil passe automatiquement sur deux colonnes au lieu de trois. 
Cependant c'est plus propre d'overrider $THEME->layouts dans nomdefichier/config.php que de le modifier directement dans bootstrapbase/config.php.
* Ouvrir nomdutheme/config.php, et ajouter en fin de fichier un attribut $THEME->attribut contenant uniquement la ou les pages dont le layout doit être changé, par exemple : 
```php
`	$THEME->layouts = array(
		// The site home page.
		'frontpage' => array(
			'file' => 'columns1.php',
			'regions' => array('side-pre', 'side-post'),
			'defaultregion' => 'side-pre',
			'options' => array('nonavbar' => true),
		`),`
	);
```

##L. Créer le rôle de Signataire

* Aller dans Administration du site > Utilisateurs > Permissions > Définitions des rôles
* Cliquer sur le bouton Ajouter un nouveau rôle
* Arrivé sur la page de création du rôle, choisir pour la liste déroulante "Utiliser rôle ou modèle de rôle" : MODELE: Utilisateur authentifié (c'est le rôle qui se rapproche le plus des besoins d'accès d'un Signataire).
* Cliquer sur le bouton Continuer
* Remplir les champs Nom abrégé et nom complet personnalisé par "Signataire"
* Remplir le champ description personnalisée par "Signataire de l'Université Populaire Syrienne"
* Pour le choix Types de contextes où ce rôle peut être attribué, cocher la case "Utilisateur"
* Pour les trois choix d'Autorisation des rôles, d'Autorisation de dérogation aux rôles et d'Autorisation des changement de rôle, ne rien choisir. 
* Choisir les accès correspondants au rôle d'un Signataire 
