
# Cahier de Tests Unitaires

## Introduction

Ce document décrit les tests unitaires des scripts de CI (`ci/scripts`).
Il est un complément aux cahiers de tests exploratoires et permet de vérifier le bon fonctionnement des modules internes liés à la génération, la validation et la maintenance du site.

## Portée

* Niveaux vérifiés : parsing/formatage, navigation de chemins/URLs, découverte de fichiers, présence de `run()`.
* Langage et environnement : **Python 3.13**, **pytest**.
* Commande d’exécution :

  ```bash
  python -m pytest .\ci\scripts\UnitTests.py -q
  ```

**Fixtures utilisées :**

* `tmp_path` pour gérer le système de fichiers temporaires.

---

## Cas de Test

### 1. `CheckLinks.GetDomainOnly`

* **Objectif** : Extraire le domaine d’une URL.
* **Cas de test :**

  * Entrée : `https://github.com/gdr-sdl/gdr-sdl/blob/dev/README.md`
    Attendu : `https://github.com`
  * Cas additionnels :

    * `http://example.com:8080/path/page.html` → `http://example.com:8080`
    * `https://sub.domain.example.org` → `https://sub.domain.example.org`
    * `https://example.com/` → `https://example.com`
* **Critères d’acceptation :**

  * Extraction exacte, sans path/query/fragment en sortie.

---

### 2. `CheckLinks.GetLinks` + `CheckLinks.InternalVerification`

* **Objectif** : Détecter les liens présents dans un fichier Markdown puis valider les cibles internes.

* **Mise en place  :**

  * Création de `docs/page.md` contenant :

    * Lien MD : `[texte](./asset.pdf)`
    * Lien HTML : `<a href="/static/other.png">`
    * `<URL>` : `<https://example.com/page>`
    * Anchor : `[bas](#section)`

  * Création de la cible locale `docs/asset.pdf` pour un test positif.

* **Vérifications extraction (`GetLinks`) :**

  * Au moins deux liens détectés.
  * Présence d’un lien finissant par `asset.pdf`.
  * Présence d’une URL commençant par `https://example.com`.
  * Présence d’un chemin contenant `/static/other.png`.

* **Vérifications internes :**

  * `./asset.pdf` **existe** → `True`.
  * `nonexistent.txt` → `False`.
  * `#section` (anchor) ne doit pas lever d’exception.
* **Critères d’acceptation :**

  * Extraction multi format correcte.
  * Validation interne fiable (fichiers vs ancres).

---

### 3. `FindAllMarkdown`

* **Objectif** : Énumérer tous les fichiers `*.md` dans un arbre.

* **Arborescence temporaire :**

  * `content/a.md`, `content/sub/b.md`

* **Résultat attendu :**

  * Les deux chemins sont retournés après normalisation.
* **Critères d’acceptation :**

  * Tous les fichiers `.md` sont détectés peu importe le niveau de profondeur.

---

### 4. Existence des méthodes d’entrée `run()`

* **Objectif** : S’assurer que chaque module de script a une fonction `run()`.

* **Modules concernés :**

  * `CheckLinks`, `CheckDates`, `CheckImages`, `GenerateDocumentation`
* **Critères d’acceptation :**

  * `hasattr(Module, "run") == True` pour chacun.

