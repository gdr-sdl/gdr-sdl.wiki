![download](https://github.com/user-attachments/assets/a263bb9a-03eb-49e4-b9bb-741d25ae0709)
<img width="150" height="100" alt="download" src="https://github.com/user-attachments/assets/b4e8b130-7950-4e92-a7f6-e2af62d7111f" />


# Documentation Utilisateur et Contributeur - Site GDR SDL

**Version** : 2.0.0
**Date** : Octobre 2025  
**Site** : https://gdr-sdl.github.io/gdr-sdl/

---

## Sommaire

### Partie 1 : Utilisation du site
1. [Présentation](#1-présentation)
2. [Navigation](#2-navigation)
3. [Recherche](#3-recherche)
### Partie 2 : Contribution
5. [Prérequis pour contribuer](#5-prérequis-pour-contribuer)
6. [Créer du contenu](#6-créer-du-contenu)
7. [Workflow de contribution](#7-workflow-de-contribution)
8. [Mise à jour du thème](#8-mise-à-jour-du-thème)
9. [Annexes](#Annexes)

<br>

# PARTIE 1 : UTILISATION DU SITE

## 1. Présentation


Le site web du **GDR SDL** (Groupement de Recherche en Sciences du Logiciel), unité CNRS Sciences informatiques, est une plateforme moderne et collaborative dédiée à la communauté scientifique française des sciences du logiciel.

Le site est accessible à l'adresse : https://gdr-sdl.github.io/gdr-sdl/

### 1.2 Objectifs du site

- Faciliter l'accès aux informations sur les participants, laboratoires, publications
- Promouvoir les événements et actualités de la communauté
- Offrir une plateforme collaborative pour les membres du GDR

### 1.3 Fonctionnalités principales

- **Navigation intuitive** : Structure claire et organisation logique
- **Responsive design** : Compatible tous appareils (PC, tablette, mobile)
- **Recherche avancée** : Trouvez rapidement l'information
- **Performance optimale** : Site rapide et léger



## 2. Navigation

### 2.1 Structure du site

1. **Accueil** (`/`)
   - Présentation du GDR SDL
   - Dernières actualités

2. **Groupe** (`/group/`)
   - Liste des groupes de travail

3. **Journées Nationales** (`/national-day/`)
   - Présentation générale des journées
   - Dates des prochaines journées
   - Informations sur les éditions précédentes

4. **Écoles** (`/ecoles/`)
   - École de Jeunes Chercheurs en Programmation (EJCP)

5. **Actions en cours** (`/actions-en-cours/`)
   - Appels à mobilité
   - Prix de thèse SDL

6. **Archives** (`/archives/`)
   - Archives des articles par mois/année


### 2.2 Menu de navigation

- Le menu principal (header ou barre de navigation) affiche les sections clés.
- Certaines sections sont déployables / comportent des sous-menus (ex : “Groupe” → AFSEC, CLAP, …).
- Certaines sections sont des pages uniques (ex : "Journées Nationales").


## 3. Recherche

1. **Accéder** : Cliquez sur la barre de recherche située en haut à droite du site.
2. **Saisir** : Tapez vos mots-clés dans le champ.
3. **Valider** : Appuyez sur la touche **Entrée** pour lancer la recherche.
4. **Consulter** : Les résultats s'affichent en temps réel avec extraits surlignés


<br>

<br>

# PARTIE 2 : CONTRIBUTION

## 5. Prérequis pour contribuer

### 5.1 Qui peut contribuer ?

- Membres du GDR SDL
- Chercheurs des laboratoires partenaires
- Équipe technique

### 5.2 Connaissances requises

| Connaissance | Niveau |
|--------------|--------|
| **Git** | Base (clone, commit, push, PR) |
| **Markdown** | Base | 

### 5.3 Outils nécessaires

**Obligatoires** :
- **Git** : Pour cloner et contribuer au dépôt
- **Éditeur de texte** : VS Code, Sublime Text, ou tout éditeur Markdown

**Optionnels** :
- **Hugo v0.148.0** : Pour tester en local avant de soumettre

### 5.4 Installation de Hugo (optionnel)

```bash
# Vérifier la version (doit être v0.148.0)
hugo version

# Installation manuelle
# Télécharger depuis https://github.com/gohugoio/hugo/tree/v0.148.0?tab=readme-ov-file#installation
```


## 6. Créer du contenu

### 6.1 Structure des fichiers

Tous les contenus sont des fichiers **Markdown (.md)** dans `content/` :

```
content/
├── action/             # Actions en cours
├── bienvenue-site-sdl/ # Page d'accueil
├── ecole/              # Écoles
├── group/              # Groupes de travail
├── national-day/       # Journées Nationales
└── uncategorized/      # Contenus divers non catégorisés
```

### 6.2 Anatomie d'un fichier Markdown

Chaque fichier contient **deux parties** :

#### Partie 1 : Front Matter (en-tête YAML)

```yaml
---
title: "Titre de votre contenu"
type: page
date: "2025-10-01T13:39:27Z"
draft: false
---
```

#### 📝 Partie 2 : Contenu (Markdown)

```markdown
## Introduction

Votre contenu en Markdown...

### Section

- Liste à puces
- Autre élément

**Texte en gras** et *italique*.

[Lien externe](https://example.com)
```

### 6.3 Ajouter une page dans un menu
Pour ajouter une page dans un menu spécifique, utilisez le champ `menu` dans le front matter de votre fichier Markdown. Cette méthode permet de gérer dynamiquement les menus en fonction du contenu et de maintenir une structure de menu cohérente même si des pages sont ajoutées ou supprimées.

Exemple :
```yaml
---
menu:
  hero:
    weight: 0
    name: "Nom de la page"
---
```
- menu : le nom du menu auquel la page est associée (ici, hero).
- weight : détermine l'ordre d'affichage de l'élément dans le menu (les éléments avec un poids plus faible apparaissent en premier).
- name : le texte affiché dans le menu pour cette page.


### 6.4 Champs du Front Matter

| Champ | Obligatoire | Description | Exemple |
|-------|-------------|-------------|---------|
| `title` | ✅ | Titre du contenu | "Nouveau projet ANR" |
| `date` | ✅ | Date de publication (ISO) | `2025-10-01T13:39:27Z` |
| `type` | ✅ | Type de contenu | `news` ou `page` |
| `draft` | ❌ | Brouillon (true/false) | `false` |
| `archives` | ❌ | Archivage mensuel (ajout dans le menu archive) | `["2025-10"]` |
| `categories` |  ❌ | Catégorie de l'article | `- EvenementGPL` |
| `menu` |  ❌ | Définition des menus auxquels la page appartient | cf.[6.3 Ajouter une page dans un menu](#63-ajouter-une-page-dans-un-menu) |   



## 7. Workflow de contribution


```
1. Cloner le repo
   ↓
2. Créer une branche
   ↓
3. Créer/Modifier le contenu
   ↓
5. Commiter les changements
   ↓
6. Pousser et créer une Pull Request
   ↓
7. Review par l'équipe
   ↓
8. Merge et déploiement automatique
```

### 7.1 Cloner le repository

```bash
git clone https://github.com/gdr-sdl/gdr-sdl.git
cd gdr-sdl

# Initialiser le thème (sous-module)
git submodule update --init --recursive
```

### 7.2 Créer une branche

```bash
git checkout -b feature/ajout-my-first-post
```

**Convention de nommage** :
- `feature/` : Nouveau contenu
- `fix/` : Correction
- `update/` : Mise à jour

### 7.3 Créer le contenu

```bash
# Créer le fichier
hugo new content content/uncategorized/my-first-post.md

# Éditer le fichier

# Tester en local (optionnel)
hugo server -D

# Ouvrir http://localhost:1313
```

### 7.4 Commiter

```bash
git add content/uncategorized/my-first-post.md
git commit -m "feat(post): ajout mon premier post"
```

**Convention de commit** :
```
type(scope): description

Types :
- feat: nouveau contenu
- fix: correction
- docs: documentation
- style: mise en forme
- refactor: restructuration
- chore: maintenance
```

### 7.5 Pousser et créer une PR

```bash
git push origin feature/ajout-my-first-post
```

Sur GitHub :
1. Créer une Pull Request
2. Décrire les changements
3. Demander une review par [jmbruel](https://github.com/jmbruel)
4. Attendre la validation

### 7.6 Déploiement

- Après review, tests automatiques (CI) et validation  → Merge
- Déploiement automatique via GitHub Actions
- Site mis à jour sous queslques minutes

## 8. Mise à jour du thème

Le thème du site est géré en tant que **sous-module Git**.

### 8.1 Initialiser et mettre à jour vers la dernière version

```bash
git submodule update --init --recursive --remote
```

**Options** :
- `--init` : Initialise le sous-module
- `--recursive` : S'applique aux sous-modules imbriqués
- `--remote` : Récupère la dernière version (branche main)

**Quand l'utiliser** : Pour mettre le thème à jour avec la version la plus récente disponible en ligne.

### 8.2 Synchroniser les URLs des sous-modules

```bash
git submodule sync --recursive
```

**Quand l'utiliser** :
- Après un clone du projet
- Si l'URL du dépôt du thème a changé
- Pour mettre à jour les adresses locales

### 8.3 Fusion avec modifications locales

```bash
git submodule update --remote --merge
```

**Quand l'utiliser** : Si vous avez modifié le thème localement et souhaitez conserver vos ajustements.

⚠️ **Attention** : Peut créer des conflits de fusion.


## Annexes

### A. Conventions de nommage

**Fichiers Markdown** :
```
AAAA-MM-titre-en-minuscules-sans-accents.md
```

**Exemples** :
- ✅ `2025-11-journees-gdr-sdl.md`
- ❌ `nouveauté.md`

**Branches Git** :
```
type/description-courte
```

**Exemples** :
- ✅ `feature/ajout-actualite`
- ✅ `fix/correction-lien-casse`
- ✅ `update/mise-a-jour-profil-membre`

### B. Template de fichier Markdown

```yaml
---
title: "Titre explicite"
date: "2025-10-01T13:39:27Z"
type: news
draft: false
archives: ["2025-10"]
---

## Section principale

Contenu de votre article...

### Sous-section

Plus de détails...

### Informations pratiques

- **Date** : XX octobre 2025
- **Lieu** : Nom du lieu
- **Contact** : [email@example.com](mailto:email@example.com)

[Lien externe →](https://example.com)
```

