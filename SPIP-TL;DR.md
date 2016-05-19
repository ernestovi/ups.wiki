# Intégration

## Intégration pour la page d'accueil
* Créer dans l'interface SPIP trois rubriques Accueil (en français), Home (en anglais), ﺐﻴﺣﺮﺗ (en arabe)
* Créer les sous rubriques (A props d'UPS, Cours...) dans la rubrique Accueil en français.
* Copier coller le fichier rubrique.html de squelettes-dist dans squelettes (si ce dossier n'existe pas, le créer)
* Supprimer dans la balise <head> du fichier rubrique.html : 
`<link rel="alternate" type="application/rss+xml" title="<:syndiquer_rubrique:>" href="[(#URL_PAGE{backend}|parametre_url{id_rubrique,#ID_RUBRIQUE})]" />`
* Créer un fichier css dans lequel on ajoutera les styles des éléments de la page rubrique.html sera développés
* Inclure le fichier css dans la page rubrique.html
* Créer les différents élements HTML dans le fichier rubrique.html du répertoire squelettes

## Customiser la barre de recherche : 

* Copier coller le fichier recherche.html du répertoire squelettes-dist/formulaires dans le répertoire squelettes/formulaires (si ce dossier n'existe pas, le créer)
* Supprimer la ligne : 	`<label for="#ENV{_id_champ}"><:info_rechercher_02:></label>`
* Modifier les attributs de la balise input nécessaire du fichier recherche.html pour avoir une barre de recherche correspondant à la maquette

## Conception du menu :

* Créer une div ou une section dans laquelle on appellera la barre de recherche grâce à une balise SPIP. 
* Faire une boucle SPIP qui récupère les sous-rubriques de la rubrique Accueil en français : 
`<BOUCLE_liste_rubriques(RUBRIQUES) {id_parent=16} {tout}>
		<a><div class="menuCategory">#TITRE</div></a>
</BOUCLE_liste_rubriques>`
* Créer et inclure un fichier frontFunctions.js dans lequel on développera les fonctions qui modifieront les éléments (pour le responsive design). Pour détecter la résolution d'écran en Javascript il faut utiliser la variable screen.width



 