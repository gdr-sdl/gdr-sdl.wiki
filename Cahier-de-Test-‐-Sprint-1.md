# Cahier de Test - Site GDR-SciLog - Sprint 1

## Introduction
Ce fichier contient l'ensembles des tests qui sont réalisés durant la version sprint 1 du site GDR-SciLog. Nous allons trouver dans un premier temps les tests liés à l'interface utilisateur (UI) puis dans un second temps les tests liés au build/logique du site/CI. Dans ces parties, nous listerons les tests à effectuer, les critères d'acceptation ainsi qu'un tableau de suivi des tests. Nous effectuons ces tests pour nous assurer que le site fonctionne bien et que le contenu est correctement affiché.

## Tests pour l’interface utilisateur

### Contexte
Dans le contexte de l'interface utilisateur, les tests que nous allons effectuer ont pour but de s’assurer que les pages principales du site GDR-SciLog sont correctement affichées et que la navigation entre elles fonctionne sans problème. Nous allons également vérifier que le contenu textuel est lisible et bien formaté, et que le style visuel défini dans le fichier CSS est appliqué de manière cohérente à travers le site.

### Tests à effectuer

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

---

#### 2. Navigation entre les pages principales
**Objectif :** Vérifier que l’utilisateur peut naviguer entre les différentes rubriques (groupes, journées, ressources, etc.).

**Étapes :**
1. Cliquer sur chaque lien du menu principal.  
2. Vérifier que la page correspondante s’affiche.

**Critères d’acceptation :**
- Chaque clic redirige vers la page attendue.  
- Aucun message d’erreur ou page blanche.

---

#### 3. Affichage des descriptions de groupes
**Objectif :** Vérifier que les pages de description des groupes (ex: MTV2) affichent correctement le contenu Markdown/HTML.

**Étapes :**
1. Accéder à la page d’un groupe (ex: MTV2).  
2. Vérifier la présence des sections "Description", etc.

**Critères d’acceptation :**
- Le texte est lisible et bien formaté.  
- Les citations et listes sont correctement rendues.

---

#### 4. Vérification du style CSS
**Objectif :** Vérifier que le style défini dans `main.css` est bien appliqué.

**Étapes :**
1. Parcourir plusieurs pages du site.  
2. Observer la cohérence des couleurs, polices, marges, paddings.

**Critères d’acceptation :**
- Les éléments sont alignés et espacés comme prévu.  
- Aucun débordement ou problème d’affichage sur desktop.

---

#### 5. Accessibilité et responsive
**Objectif :** Vérifier que le site reste lisible sur différents appareils.

**Étapes :**
1. Redimensionner la fenêtre du navigateur.  
2. Tester sur mobile/tablette si possible.

**Critères d’acceptation :**
- Le contenu s’adapte à la taille de l’écran.  
- Aucun élément n’est masqué ou illisible.


## Tests pour la logique et services (CI)

### Contexte
Dans le contexte de la génération statique du site avec Hugo, les tests que nous allons effectuer ont pour but de s’assurer que le processus de build se déroule correctement, que tous les fichiers nécessaires sont générés et que les liens internes fonctionnent comme prévu. Nous allons vérifier que le site peut être construit sans erreurs, que les ressources statiques (images, CSS, etc.) sont bien incluses, et que les liens internes pointent vers des pages existantes.

### Tests à effectuer

#### 1. Génération du site Hugo

- **Objectif** : Vérifier que la commande de build Hugo fonctionne sans erreur ou warning.
- **Étapes** :
  1. Lancer `hugo` ou le workflow GitHub Actions.
  2. Observer la sortie.
- **Critères d’acceptation** :
  - Le build se termine sans erreur et warning.
  - Les fichiers sont générés dans `public/`.

---

#### 2. Vérification des liens internes
**Objectif :** Vérifier que tous les liens internes pointent vers des pages existantes.

**Étapes :**
1. Parcourir les pages et cliquer sur les liens internes.

**Critères d’acceptation :**
- Aucun lien mort (404).

---

#### 3. Présence des ressources statiques
**Objectif :** Vérifier que les images, fichiers CSS et autres ressources sont bien accessibles.

**Étapes :**
1. Vérifier l’affichage des images et le chargement du CSS.

**Critères d’acceptation :**
- Toutes les ressources sont chargées sans erreur.