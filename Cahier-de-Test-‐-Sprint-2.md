# Cahier de Test – GDR-Scilog - Sprint 2

## Introduction

Ce fichier contient chaque cas de test exploratoires que nous devons effectuer pour valider le bon fonctionnement du site. Nous allons faire ces en deux parties. La première partie concernera les tests liés à l'interface utilisateur et la seconde partie concernera les tests liés au build du site et à la logique derrière. Dans ces parties, nous listerons les tests à effectuer, les critères d'acceptation ainsi qu'un tableau de suivi des tests. Nous effectuons ces tests pour nous garantir la qualité et le bon fonctionnement de l'interface, du contenu, de la navigation, et du processus de génération/déploiement du site.


## Tests Frontend

### Contexte Frontend

Dans le contexte de l'interface utilisateur, les tests que nous allons effectuer ont pour but de s’assurer que les pages principales du site GDR-SciLog sont correctement affichées et que la navigation entre elles fonctionne sans problème. Nous allons également vérifier que le contenu textuel est lisible et bien formaté, que le thème est importé correctement et que le style visuel défini dans le fichier CSS est appliqué de manière cohérente à travers le site.

### Tests à effectuer (Frontend)

#### 1. Accès à la page d’accueil
**Objectif :** Vérifier que la page d’accueil se charge correctement.  
**Préconditions :**  
- Le site est déployé localement ou en ligne.

**Étapes :**
1. Ouvrir l’URL racine du site.  
2. Observer le chargement de la page d’accueil.

**Critères d’acceptation :**
- La page d’accueil s’affiche sans erreur.  
- Le logo, le menu principal et les sections principales sont visibles.


#### 2. Navigation entre les pages principales
**Objectif :** Vérifier que l’utilisateur peut naviguer entre les différentes rubriques (groupes, journées, ressources, etc.).

**Étapes :**
1. Cliquer sur chaque lien du menu principal.  
2. Vérifier que la page correspondante s’affiche.

**Critères d’acceptation :**
- Chaque clic redirige vers la page attendue.  
- Aucun message d’erreur ou page blanche.

#### 3. Affichage des descriptions de groupes
**Objectif :** Vérifier que les pages de description des groupes (ex: MTV2) affichent correctement le contenu Markdown/HTML.

**Étapes :**
1. Accéder à la page d’un groupe (ex: MTV2).  
2. Vérifier la présence des sections "Description", etc.

**Critères d’acceptation :**
- Le texte est lisible et bien formaté.  
- Les citations et listes sont correctement rendues.

#### 4. Vérification du style et du thème

- **Objectif** : Vérifier que le style CSS du thème custom est appliqué.
- **Étapes** :
  1. Parcourir plusieurs pages.
  2. Observer la cohérence des couleurs, polices, marges.
- **Critères d’acceptation** :
  - Les éléments sont alignés et espacés comme prévu.
  - Aucun problème d’affichage sur desktop ou mobile.

#### 5. Accessibilité et responsive

- **Objectif** : Vérifier l’adaptabilité sur différents écrans.
- **Étapes** :
  1. Redimensionner la fenêtre du navigateur.
  2. Tester sur mobile/tablette.
- **Critères d’acceptation** :
  - Le contenu reste lisible et accessible.
  - Aucun élément n’est masqué ou illisible.


## Tests Backend (Build, Génération, Scripts)

### Contexte Backend


Dans le contexte de la génération statique du site avec Hugo, les tests que nous allons effectuer ont pour but de s’assurer que le processus de build se déroule correctement. Nous allons verifier que les fichiers sont bien générés, que les liens internes sont cohérents, et que les scripts de déploiement fonctionnent comme prévu.

### Tests à effectuer

#### 1. Génération du site Hugo

- **Objectif** : Vérifier que la commande de build Hugo fonctionne sans erreur.
- **Étapes** :
  1. Lancer `hugo` ou le workflow GitHub Actions.
  2. Observer la sortie.
- **Critères d’acceptation** :
  - Le build se termine sans erreur.
  - Les fichiers sont générés dans `public/`.

#### 2. Vérification des liens internes

- **Objectif** : Vérifier que tous les liens internes pointent vers des pages existantes.
- **Étapes** :
  1. Parcourir les pages et cliquer sur les liens internes.
  2. Utiliser le script `CheckLinks.py` si disponible.
- **Critères d’acceptation** :
  - Aucun lien mort (404).

#### 3. Présence et affichage des ressources statiques

- **Objectif** : Vérifier que les images, fichiers CSS, etc. sont accessibles.
- **Étapes** :
  1. Vérifier l’affichage des images (ex: `/assets/jpg/GPL25-Posters3.jpg`).
  2. Vérifier le chargement du CSS.
- **Critères d’acceptation** :
  - Toutes les ressources sont chargées sans erreur.

#### 4. Fonctionnement des scripts de conversion

- **Objectif** : Vérifier que les scripts Python de conversion (ex: `convert2copy.py`) produisent des fichiers Markdown valides.
- **Étapes** :
  1. Lancer le script sur un export WordPress.
  2. Vérifier la création des fichiers dans `content/`.
- **Critères d’acceptation** :
  - Les fichiers Markdown sont bien générés et utilisables par Hugo.

#### 5. Déploiement via GitHub Actions

- **Objectif** : Vérifier que le workflow `.github/workflows/gh-pages.yml` déploie le site sur la branche `dev`.
- **Étapes** :
  1. Pousser un commit sur `dev`.
  2. Vérifier le déploiement sur GitHub Pages.
- **Critères d’acceptation** :
  - Le site est mis à jour sans erreur.