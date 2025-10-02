

![download](https://github.com/user-attachments/assets/a263bb9a-03eb-49e4-b9bb-741d25ae0709)
<img width="150" height="100" alt="download" src="https://github.com/user-attachments/assets/b4e8b130-7950-4e92-a7f6-e2af62d7111f" />

## I. Introduction
Ce document technique a été produit dans le cadre du projet de refonte du site du Groupe de Recherche (GDR) du CNRS, d’un point de vue technique mais aussi organisationnel.

### 1.1 Contexte du projet 
Le site existant, construit sur la plateforme WordPress, présente plusieurs inconvénients: il est considéré comme peu pratique, peu convivial et complexe à maintenir. Par ailleurs, son fonctionnement ne favorise pas son utilisation par les membres de la communauté de recherche. 

Il a donc été décidé de procéder à une refonte complète du site en s’appuyant sur Hugo mais aussi GitHub pour les vérifications et assurer la fiabilité et la qualité des contenus. 

Ce choix permet :

- d’automatiser la génération et la mise à jour des pages web,
- d’améliorer la fiabilité et la rapidité du site

## II. Présentation du projet
Le but du projet est de créer un site moderne et collaboratif pour le GDR. Les informations (participants, laboratoires, nouvelles, publications) seront structurées en fichiers Markdown, facilitant à Hugo la création automatique des pages HTML.

L'emploi de GitHub Actions garantira un déploiement automatisé, tout en incluant des contrôles (orthographe, validation des données) . 

Également le site respectera la charte graphique existante et toutes les contraintes imposées .

## II. Description du projet

#### Equipe : 
- Mete Yalcin : **Développeur**
- Adrien Faure : **Scrum Master et Développeur**
- Naila Bon : **Développeuse**
- Ethan Besse : **Développeur**
- Matthias Lionardo : **Product Owner et Développeur**
- Matthias Papa-Patsoumoudou : **Développeur**
 
#### 2.1 Objectifs du projet
**Problématique :** Garantir la simplicité et la fiabilité du site du GDR-GPL du CNRS pour publier des articles via GitHub. Faire un rendu statique rapide et simple. Mettre en place un site responsive en gardant la même charte graphique, sans base de données ni backend.

**Objectif :** Refondre le site avec un générateur statique en utilisant le framework Hugo, généré par GitHub Actions et les pull requests, avec un déploiement automatique via GitHub actions.

**Validation technique :**

* Valider la navigation et l’affichage sur desktop et mobile sur les navigateurs populaires comme Chrome, Firefox etc.
* Faire le setup de GitHub Actions pour le build et le déploiement.
* Mettre en place des vérifications automatiques via une ia à la fois pour l'orthographe, les liens, le contenu des fichiers Markdown.
* Faire une revue humaine des PR avant chaque publication.

**Expérience utilisateur :**

* Faire une interface claire et sobre comme c'est déjà le cas dans la version existante.
* Mettre en place une recherche et une catégorisation par groupe quand c’est utile.
* Faire une navigation fluide et comfortable pour les rendus.

**Affichage et contenu :**

* Assurer un chargement et un rendu rapide.
* Documenter les contraintes des fichiers Markdown (4 lignes minimum, images obligatoires etc.).

**Fonctionnalités clés :**

* Après chaque validation de PR, faire la génération des pages HTML.
* Pages générées par fichiers Markdown.
* Prévisualisation pour chaque Pull Requenst.
* Couplage avec myGDR.

**Robustesse et sécurité :**

* Hébergement statique pour limiter les possibilités attaque.
* Commits dans le repo permettant une versionnage de chaque action.

**Alignement avec les objectifs de l’entreprise :**

* Représenter l’identité du GDR GPL.
* Simplifier la contribution via GitHub le format MarkDown.
* Reprendre le contenu du site actuel.
* Avoir documentation claire
* Préparer un couplage futur avec le site officiel myGDR.


## III. Architecture


### scripts
- Dossier contenant les scripts de configuration.

### .github/
- Dossier dédié à la configuration GitHub, avec notamment les workflows utilisés pour l'intégration continue (CI/CD). 

### archetypes/
- Dossier contenant des archétypes utilisés pour la création de contenu du site.

### ci/
- Dossier utilisé pour gérer les processus d'intégration continue, avec des scripts et configurations nécessaires pour l'automatisation des tests et des déploiements.

### content/
- Dossier principal contenant le contenu du site ou du projet. Il inclut des sous-dossiers pour organiser le contenu par catégorie(comme des actions, des écoles,  des groupes, etc.).

### Conversion des données/
- Dossier dédié à la gestion des conversions de données, avec des sous-dossiers pour le contenu, les groupes, et les ressources statiques liées à ces conversions.

### data
- Dossier pour stocker des données, qui sont ensuite utilisées dans le projet.

### Documents/
- Dossier pour stocker des documents importants, comme les réunions et autres informations administratives ou organisationnelles.

### layouts/
- Dossier contenant les modèles de mise en page du site, avec des fichiers pour les "shortcodes" ou autres éléments réutilisables dans les pages.

### public/
- Dossier contenant tous les fichiers statiques destinés à être publiés sur le site.

### static/
- Dossier pour les fichiers statiques tels que les images, les documents et autres ressources.

### themes/
- Dossier contenant les thèmes du projet.





## IV. Présentation diagrammes

![Diagramme des cas d'utilisation du site](https://github.com/user-attachments/assets/7463ed71-2236-4462-b319-7ae7538732fb "Diagramme des cas d'utilisation du site")

*Figure 1 : Diagramme des cas d'utilisation du site*

Dans ce diagramme des cas d’utilisation du site GDR SDL, on peut voir :

* Le Visiteur et l’Administrateur peuvent consulter les actualités.

* Le Chercheur propose des actualités via pull request sur GitHub.

* L’Administrateur valide ou refuse ces propositions, ce qui inclut leur publication.



## V. Détails techniques des scripts

### CheckLinks.py
Utilise **re.findall()** pour détecter ou pour extraire des sous-chaînes correspondantes à partir de texte .
- Retourne la liste des URLs pour vérification.


### CheckEmptyFiles.py
- Parcourt tous les **.md** via **os.walk()**.
- Si taille = 0  → erreur.

### CheckDates.py
- Conversion en objet datetime pour valider.
- Vérifie si date_obj > datetime.now() → erreur.

### CheckImages.py
- Utilise os.path.getsize() pour mesurer les fichiers.

### GenerateDocumentation.py
- Parcourt /scripts, /archetypes, /content.
- Génère un fichier de documentation .md listant toutes les fonctionnalités.

### main.py
- Gère l’ordonnancement des tests.
- Agrège les erreurs.
- Fournit un code retour unique (sys.exit(1) ou sys.exit(0)).

## VI. Eléments de codes significatifs

### CheckEmptyFiles.py
<img width="600" height="800" alt="download" src="https://github.com/gdr-sdl/gdr-sdl/blob/dev/static/assets/png/EmptyFile.png" />

Ce script Python vérifie si des fichiers ajoutés ou modifiés dans une pull request sont vides. Il utilise **git diff** pour récupérer la liste des fichiers concernés, puis contrôle leur taille.
S'il en trouve de vides, il les affiche et retourne une erreur.


### main.py
<img width="500" height="500" alt="download" src="https://github.com/gdr-sdl/gdr-sdl/blob/dev/static/assets/png/main.png" />

Cette fonction main() exécute une suite de tests définis (ex. : vérification des liens, détection de fichiers vides). Chaque test retourne un indicateur d’erreur, permettant d’afficher un résumé clair et précis des tests réussis/échoués. Le script renvoie un code de sortie non nul en cas d’échec, facilitant son intégration dans la CI.


### baseOf.html
<img width="600" height="600" alt="download" src="https://github.com/gdr-sdl/gdr-sdl/blob/dev/static/assets/png/baseOf.png" />

Ce fichier définit la structure HTML principale du site Hugo. Il assemble dynamiquement les différentes parties de la page à l’aide des partials Hugo (head, header, hero, archive, etc.).

### CheckLinks.py
<img width="600" height="600" alt="download" src="https://github.com/gdr-sdl/gdr-sdl/blob/dev/static/assets/png/GetLink.png" />

La fonction GetLinks() analyse un fichier Markdown et extrait tous les liens présents, qu’ils soient en syntaxe Markdown , en balise HTML (<a href<.....>). Elle retourne une liste de tuples (url, texte_affichage).

### search.js
<img width="600" height="800" alt="download" src="https://github.com/gdr-sdl/gdr-sdl/blob/dev/static/assets/png/search.png" />

Ce script JS utilise la bibliothèque [Fuse.js](https://fusejs.io/) pour effectuer une recherche plein texte sur le site en analysant un fichier `index.json` généré au build. Il permet :
- D’indexer les titres, descriptions et contenus des pages.
- De surligner les résultats.
- D'afficher dynamiquement les résultats dans la page.
- De conserver la recherche dans l’URL via `?query=...`.

Le fichier `index.json` est nécessaire et doit être généré à partir du contenu du site



